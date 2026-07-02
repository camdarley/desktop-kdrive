# Intégration Finder native macOS — File Provider (design doc)

> Statut : **évaluation / proposition** — aucune décision d'implémentation actée.
> Périmètre : macOS uniquement. **Hypothèse de travail : l'app iOS `Infomaniak/ios-kDrive`
> est abandonnée dans le cadre de ce projet** (on peut hard-forker son code sans contrainte
> de compatibilité ni de double maintenance).

## 1. Contexte et objectif

Offrir une intégration Finder **native** sur macOS en s'appuyant sur l'API système dédiée
aux systèmes de fichiers distants : **`NSFileProviderReplicatedExtension`** (File Provider,
macOS 11+). C'est le mécanisme qu'utilisent iCloud Drive, Dropbox, OneDrive, Google Drive,
et **Nextcloud desktop** (dont kDrive est un descendant de code).

## 2. État actuel (point de départ)

Le VFS macOS de kDrive est **entièrement custom**, en deux extensions :

| Composant | Techno | Rôle |
|---|---|---|
| `kDriveLiteSync` | **System Extension Endpoint Security** (`com.apple.developer.endpoint-security.client`) | Intercepte les accès fichier (`ES_EVENT_TYPE_AUTH_OPEN`) pour déclencher l'hydratation |
| `kDriveFinderSync` | `FIFinderSync` | Badges/overlays + menus contextuels |
| Placeholders | **xattr custom** (`…litesync.status` = O/F/H, `…litesync.pinstate` = U/P/E) + fichiers creux | État online/offline/hydrating et pinned/unpinned |

Références : `src/server/vfs/mac/vfs_mac.cpp` (714 LOC), `src/libcommonserver/vfs/vfs.h`
(interface `Vfs` abstraite, héritée d'ownCloud/Nextcloud), `src/libcommonserver/io/iohelper.h`
(namespace `litesync_attrs`), `extensions/MacOSX/kDriveLiteSync/`, `extensions/MacOSX/kDriveFinderSync/`.

**Limites** : (1) l'entitlement Endpoint Security est difficile à obtenir/pérenniser côté Apple ;
(2) les fichiers vivent dans un dossier arbitraire, Finder ne connaît pas nativement l'état de sync
(tout est simulé via xattr + overlays). L'approche File Provider inverse le modèle : l'extension
devient la source de vérité, `fileproviderd` dialogue directement avec Finder, l'OS gère
matérialisation/badges, et l'emplacement passe sous `~/Library/CloudStorage/`.

Le pendant **Windows utilise déjà l'API native** (Cloud Filter / CfAPI) : `src/server/vfs/win/vfs_win.cpp`
(~780 LOC) + `extensions/windows/cfapi/` (~3600 LOC) — soit ~4400 LOC / ~30 fichiers. C'est le calibre
d'une intégration « cloud files » native complète, utile pour dimensionner l'équivalent macOS.

## 3. Stratégies évaluées

| | Source du fork | Couche serveur | Moteur de sync | Risque |
|---|---|---|---|---|
| **S1 — Fork Nextcloud** | `NextcloudFileProviderKit` (LGPLv3, déprécié) | ❌ Réécrire WebDAV/OCS → API REST kDrive | 2ᵉ moteur Swift, macOS-only | Élevé (impédance protocole) |
| **S2 — Extension fine → `libsyncengine` C++ via XPC** (modèle Windows CfAPI) | from scratch | ✅ Réutilise le C++ | 1 seul moteur | **Élevé** — le modèle *replicated* veut une extension autonome ; c'est **pourquoi Nextcloud a abandonné cette voie** |
| **S3 — Fork des assets `ios-kDrive`** ⭐ | `kDriveCore` + `kDriveFileProvider` (GPLv3) | ✅ **Déjà l'API REST kDrive** | Moteur Swift autonome (comme Nextcloud) | **Le plus faible** |

**Décision proposée : S3.** On ne forke pas Nextcloud (son code réutilisable est précisément la
partie couplée à WebDAV) mais **le client API `kDriveCore` de l'app iOS**, qui parle déjà l'API REST kDrive.

## 4. Constats issus du code réel (`Infomaniak/ios-kDrive`, vérifiés)

- **`kDriveFileProvider`** (`FileProviderExtension.swift`, ~700–750 LOC) hérite de
  **`NSFileProviderExtension`** (API **classique**, pas *replicated*). Méthodes surchargées =
  jeu classique (`startProvidingItem`, `urlForItem`, `providePlaceholder`…) qui **n'existe pas**
  dans le modèle *replicated*. iOS-only. Utilise `DriveFileManager`, `UploadService`,
  `DownloadQueue`, `AccountManager`, `RealmSwift`.
- **`kDriveCore`** : dossiers `Services` (client API), `Data` (modèles + Realm), `FileProvider`
  (helpers/mapping d'items) réutilisables ; `AudioPlayer`/`VideoPlayer`/`UI` (UIKit) non réutilisables.
  Dépendances : **Realm, Alamofire, InfomaniakCore/DI/Login/CoreDB**. Aucune destination macOS déclarée.

### Taux de réutilisation (corrigé)

| Brique iOS | Réutilisation | Note |
|---|---|---|
| `kDriveCore/Services` (client API REST kDrive) | **Élevée (~60–80 %)** | Le vrai gain : **pas de réécriture WebDAV**. À extraire + porter macOS. |
| `kDriveCore/Data` (modèles) + `FileProvider` (mapping item) | **Élevée** | Couplé Realm. |
| Upload/Download | **Moyenne** | Transfert HTTP transférable ; ordonnancement à réadapter au modèle replicated. |
| Coquille `kDriveFileProvider` | **Faible (~15–25 %)** | Changement de paradigme classique → replicated : **à réécrire**, l'iOS servant de référence comportementale (seuls `Enumerators/` et le mapping d'item se recyclent partiellement). |

**Conclusion clé** : le gain est la **couche réseau/modèle**, pas la coquille d'extension.

## 5. Conséquence de l'abandon d'iOS

- Réutilisation en mode **hard-fork / vendoring** : on absorbe `Services`+`Data`+`FileProvider`
  dans le repo desktop et on **supprime** l'iOS-only (pas de `#if os()` défensif, pas de double
  maintenance). Poste extraction/refactor **simplifié**.
- **Question ouverte** : le client API Swift devient propriété desktop et **duplique** le client
  API C++ de `libsyncengine`. Options : (i) forker `kDriveCore` en Swift (**recommandé** — natif,
  sandbox-friendly, chemin le plus court) ; (ii) bridger le client C++ vers Swift (un seul client,
  mais lourd/fragile en extension sandboxée). → **(i)**.

## 6. Architecture cible (S3)

```
Serveur C++ (src/server, libsyncengine)
  • comptes/drives/auth (existant)
  • VfsFileProvider : enregistre/retire le domaine, handoff token/config ──XPC──┐
                                                                                ▼
App macOS Swift (src/gui4/macOS)
  ├─ kDriveFileProviderMac  (NEW)  : NSFileProviderReplicatedExtension
  │     Enumerators/ · Item · Actions · Thumbnail
  ├─ kDriveNet (NEW, fork kDriveCore/Services+Data+FileProvider) ──HTTPS──► API REST kDrive
  ├─ FinderSyncExt (existant, allégé : menus ; badges = OS)
  └─ FileProviderUIExt (NEW, optionnel : partage/verrou depuis Finder)

Fichiers dans ~/Library/CloudStorage/kDrive-<domain>/
```

Le serveur C++ **ne synchronise pas** le domaine FP : il ne fait que le **provisioning**
(compte, token OAuth, driveId, dossier → `NSFileProviderManager.add(domain:)`) via XPC.

## 7. Extension : méthodes `NSFileProviderReplicatedExtension` à écrire

| Méthode | Rôle | Réutilisation iOS |
|---|---|---|
| `init(domain:)` / `invalidate()` | cycle de vie, DB locale, session réseau | partielle |
| `item(for:request:completionHandler:)` | métadonnées d'un item | ✅ mapping API→item |
| `fetchContents(for:version:request:)` | **hydratation** (download) | ✅ (kDriveCore) |
| `createItem(basedOn:fields:contents:options:)` | création/upload | ✅ (`+Actions`) |
| `modifyItem(_:baseVersion:changedFields:contents:)` | rename/move/edit/upload | ✅ (`+Actions`) |
| `deleteItem(identifier:baseVersion:options:)` | suppression | ✅ (`+Actions`) |
| `enumerator(for:request:)` | fabrique d'énumérateur | ✅ `Enumerators/` |
| `fetchThumbnails(for:requestedSize:)` | vignettes | ✅ `+Thumbnail` |
| `performAction` / `NSFileProviderCustomAction` | menus (partage, dispo hors-ligne) | à adapter |

`NSFileProviderEnumerator` : `enumerateItems(for:startingAt:)` (pagination),
`enumerateChanges(for:from:)` + `currentSyncAnchor` (sync incrémentale → endpoint listing/activities
de l'API kDrive). `NSFileProviderItem` : identifiants, version (content+metadata), taille, dates,
`capabilities`, et **`contentPolicy`** (macOS 13+) pour pin/éviction.

## 8. Pont XPC serveur C++ ↔ extension (réf. Nextcloud `FileProviderXPC`)

Rôle minimal (pas de sync) : transmettre compte, **token OAuth**, `driveId`, dossier racine,
réglages ; signaler login/logout/refresh token/arrêt. Côté C++ : nouveau `VfsFileProvider`
(impl. fine de l'interface `Vfs`) qui, sur `startImpl`, appelle `add(domain:)` et pousse la config ;
sur `stopImpl`, `removeDomain`. Bien plus léger que `vfs_mac.cpp` actuel.

## 9. Intégration dans kDrive

1. `enum class VirtualFileMode` (`src/libcommon/utility/cstypes.h`) : ajouter **`FileProvider`**.
2. `createVfsFromPlugin` / `isVfsPluginAvailable` : router `FileProvider` → `VfsFileProvider`.
3. **Coexistence** : garder `Mac` (LiteSync) actif ; `FileProvider` en opt-in (flag + gate version). Pas de big-bang.
4. Badges = OS ⇒ `FinderSyncExt` allégé ; menus via `NSFileProviderCustomAction` + `FileProviderUIExt`.
5. Pin : « toujours local » = `contentPolicy .downloadEagerlyAndKeepDownloaded` ; « en ligne uniquement » = éviction.
   ⚠️ **pas d'équivalent natif à `Excluded`** → à remodéliser côté produit.

## 10. Migration (risque produit principal)

Les fichiers passent du dossier arbitraire → `~/Library/CloudStorage/`. Plan : détecter les syncs
LiteSync existantes ; enregistrer le domaine FP ; **importer l'état de pin** (`xattr litesync.pinstate`
→ `contentPolicy`) et réutiliser les fichiers déjà hydratés pour éviter un re-téléchargement massif ;
cohabitation le temps de la bascule ; puis désenregistrement LiteSync et **retrait de l'entitlement
Endpoint Security**. Cas limites : alias/liens vers l'ancien dossier, apps tierces pointant l'ancien chemin.

## 11. Phasage

| Jalon | Contenu | Sortie |
|---|---|---|
| **M0 — Spike (2–3 sem.)** | Domaine replicated mono-drive **read-only** : `enumerator` + `item(for:)` + `fetchContents` sur `kDriveNet` ; handoff token XPC | Valide : build macOS du graphe SPM ; `kDriveNet` en extension sandboxée ; portage classique→replicated ; auth handoff |
| **M1** | Écriture : create/modify/delete, rename/move | CRUD complet |
| **M2** | Sync incrémentale (`enumerateChanges`, sync anchor, `signalEnumerator`), vignettes | Sync bidirectionnelle |
| **M3** | `contentPolicy` (pin/éviction), `NSFileProviderCustomAction`, `FileProviderUIExt` | Parité UX |
| **M4** | `VfsFileProvider` C++ + `VirtualFileMode::FileProvider` + gating + GUI | Intégration produit |
| **M5** | Migration LiteSync→FP, retrait Endpoint Security, signature/notarisation/CI | GA |

## 12. Effort et risques

**Volume ~4000–5500 LOC** (calibre Windows CfAPI), dont ~1/3 en portage/refactor de `kDriveCore`
(dé-risque la couche serveur). **MVP ~2 mois post-spike ; GA ~4–5 mois**, conditionné aux validations M0.

| # | Poste | LOC nets | Réutilisation |
|---|---|---|---|
| 1 | Extension replicated (coquille + enumerator + item + fetch/CRUD) | ~2000–2500 | faible (référence) |
| 2 | Fork/port macOS `kDriveNet` (Services/Data/FileProvider) | ~800–1500 | **élevée** |
| 3 | Pont XPC + `VfsFileProvider` + `VirtualFileMode::FileProvider` | ~500–800 | n/a |
| 4 | `contentPolicy` + menus + `FileProviderUIExt` | ~400–700 | faible |
| 5 | Migration LiteSync→FP | — | n/a |

**Risques (ordonnés)** : (1) migration des installations existantes ; (2) build macOS du graphe SPM
Infomaniak (Realm/Alamofire/InfomaniakCore/DI/Login/CoreDB) ; (3) Realm + `kDriveNet` dans une extension
sandboxée (mémoire/lifecycle) ; (4) conversion paradigme classique → replicated ; (5) absence d'`Excluded`
natif ; (6) provisioning/notarisation du nouveau target.

## 13. Décisions ouvertes

1. **Moteur du domaine FP** : Swift autonome (S3) vs proxy C++ (S2). → S3, à **confirmer par M0**.
2. **Client API** : forker `kDriveCore` en Swift (i, recommandé) vs bridger le client C++ (ii).
3. **Modélisation de `Excluded`** (pas d'équivalent File Provider natif).
4. **Cible macOS minimale** du chemin FP (13+ recommandé pour `contentPolicy`).

## 14. Definition of Done (rappel `AGENTS.md`)

- Compile sur les 3 plateformes (chemin FP macOS-only, ne casse pas Win/Linux).
- `clang-format` propre (C++), SwiftLint propre (Swift).
- Tests unitaires côté `kDriveNet` + parsing/XPC côté `gui4/macOS` ; domaine FP testé sur **vraie machine**.
- Licences des assets réutilisés documentées dans `THIRD_PARTY_NOTICES.md`.

## Références

- Nextcloud desktop — macOS integration : https://deepwiki.com/nextcloud/desktop/4.1-macos-integration
- NextcloudFileProviderKit (LGPLv3, déprécié) : https://github.com/nextcloud/NextcloudFileProviderKit
- C. Cambra — Build your own cloud sync with Apple FileProvider : https://claudiocambra.com/posts/build-file-provider-sync/
- Infomaniak/ios-kDrive (kDriveCore + kDriveFileProvider, GPLv3) : https://github.com/Infomaniak/ios-kDrive
