# Guide néophyte de cette base de code (noyau Linux 3.0 orienté sun4i)

## 1) Ce que tu regardes exactement

Ce dépôt est une **arborescence complète du noyau Linux 3.x**, avec des scripts et modules orientés **plateformes ARM sun4i** (Allwinner / Lichee).

- La base reste un noyau Linux classique (organisation standard des sous-systèmes).
- Des scripts locaux (`build.sh`, `scripts/build_sun4i*.sh`) ajoutent un flux de build embarqué.

## 2) Carte mentale rapide (dossiers à connaître)

- `arch/` : code dépendant de l’architecture CPU (ARM, x86, etc.).
- `drivers/` : pilotes matériels (USB, réseau, stockage, écran...).
- `fs/` : systèmes de fichiers (VFS + implémentations ext4, vfat, ...).
- `net/` : pile réseau (IPv4/IPv6, sockets, protocoles).
- `mm/` : gestion mémoire (allocateurs, pagination, VM).
- `kernel/` : cœur de l’ordonnanceur, interruptions, synchro, timers.
- `include/` : headers partagés dans tout le noyau.
- `Documentation/` : docs fonctionnelles et guides dev.
- `scripts/` : outillage de build/maintenance.
- `modules/` : modules externes/spécifiques à cette variante.
- `rootfs/` : images initramfs utilisées par les scripts de build.

## 3) Ce qui est spécifique à CE dépôt

### Entrée build simplifiée

Le script `build.sh` est l’entrée utilisateur :

- `-p <platform>` obligatoire (ex: `sun4i`, `sun4i-lite`, `sun4i_crane`)
- `-m <module>` optionnel (`all` par défaut)
- il délègue ensuite à `scripts/build_<platform>.sh`

### Exemple sun4i

Dans `scripts/build_sun4i.sh` :

- toolchain croisée ARM (`arm-none-linux-gnueabi-`)
- config par défaut `arch/arm/configs/sun4i_defconfig` si `.config` absent
- build `uImage` + modules
- génération `output/boot.img` via `mkbootimg`
- copie des modules `.ko` et de firmwares Wi-Fi dans `output/lib/modules/<version>`

=> Donc ce repo n’est pas juste « un kernel générique » : il contient un pipeline prêt pour une cible matérielle embarquée sun4i.

## 4) Ordre recommandé pour apprendre sans se noyer

1. **Lire la racine** : `README`, puis `Documentation/00-INDEX`.
2. **Comprendre la configuration** : `Kconfig` (racine), puis un `Kconfig` de sous-système (ex. `drivers/Kconfig`).
3. **Comprendre la build** : `Makefile` racine, puis `build.sh`, puis `scripts/build_sun4i.sh`.
4. **Choisir un petit sous-système** (ex. `sound/` ou un driver simple) et suivre son trajet :
   - déclaration Kconfig
   - compilation Makefile
   - init/exit module
   - interactions avec le core kernel
5. **Faire des modifications minimales** (log, option Kconfig, petit driver test) avant d’attaquer `mm/` ou le scheduler.

## 5) Repères techniques indispensables

- **Kconfig** définit ce qui est activable (`y/m/n`) ; **Makefile/Kbuild** décide quoi compiler.
- Le noyau n’utilise pas la libc user-space : APIs spécifiques kernel (`printk`, `kmalloc`, spinlocks, etc.).
- Différence clé : code **architecture-dépendant** (`arch/`) vs **générique** (ex. `kernel/`, `mm/`, `lib/`).
- Les modules (`.ko`) permettent d’ajouter des drivers sans rebuilder un noyau monolithique complet.

## 6) Itinéraire d’apprentissage (concret)

### Semaine 1
- Lire `README`, `Documentation/00-INDEX`, `Documentation/Changes`.
- Lancer une config (`make menuconfig`) et observer les symboles.

### Semaine 2
- Étudier un sous-système simple (`sound/` ou un petit driver dans `drivers/`).
- Tracer un module du Kconfig jusqu’au binaire `.ko`.

### Semaine 3
- Comprendre le flux de build embarqué `build.sh -p sun4i`.
- Identifier les artefacts finaux (`uImage`, `boot.img`, `output/lib/modules/...`).

### Semaine 4+
- Approfondir synchronisation, mémoire, scheduler (`kernel/`, `mm/`).
- Lire du code avec `git log -- <fichier>` pour comprendre l’historique.

## 7) Conseils pratiques pour continuer

- Toujours partir d’un objectif concret (« faire fonctionner tel driver ») plutôt que lire tout le noyau linéairement.
- Se faire une carte de dépendances par sous-système (Kconfig ↔ Makefile ↔ code C).
- Tester souvent sur une cible ou émulation, avec changements incrémentaux.
- Prendre des notes de concepts (interruptions, workqueues, DMA, VFS, locking), puis relier chaque concept à des fichiers précis.
