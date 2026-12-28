# Journal des versions / Changelog

### 0.1.4

**Français**
- Mises à jour bloquées sur certains Windows : un vieux certificat périmé du magasin de Windows faisait échouer la recherche, et l'application se disait « à jour ». Les certificats périmés sont écartés, des racines de secours sont livrées avec l'application (la vérification reste toujours active), et un échec s'affiche « Impossible de vérifier », avec un bouton vers la page de téléchargement. Si ton ancienne version ne propose rien, installe celle-ci une fois à la main.
- Rapports d'incident plus justes : un vrai plantage n'est plus passé sous silence, la mise en veille de l'ordinateur n'est plus prise pour un gel, et les rapports restés en attente sont envoyés au lieu d'être effacés.

**English**
- Updates blocked on some Windows PCs: an old expired certificate in the Windows store made the check fail, and the application reported it was “up to date”. Expired certificates are now set aside, backup roots ship with the application (verification always stays on), and a failure says “Could not check”, with a button to the download page. If your old version offers nothing, install this one once by hand.
- More accurate incident reports: a real crash is no longer left out, the computer going to sleep is no longer taken for a freeze, and reports left waiting are sent instead of being erased.

### 0.1.3

**Français**
- Sécurité : Python embarqué 3.14.10 (la 3.12.10 ne recevait plus de correctifs de sécurité sous Windows) ; l'interpréteur téléchargé à la construction est vérifié par son empreinte SHA-256. Rapports d'incident : plus de faux avertissement « vigie sans battement » au démarrage.

**English**
- Security: bundled Python 3.14.10 (3.12.10 no longer received security fixes on Windows); the interpreter downloaded at build time is checked against its SHA-256. Incident reports: no more false “watchdog without heartbeat” warning at start-up.

### 0.1.2

**Français**
- Mises à jour signées : Calque n'installe plus une mise à jour que si son archive figure dans un manifeste
  signé par la clé de l'éditeur (Ed25519, hors de GitHub) ; un accès GitHub volé ne peut plus pousser de
  code sur les postes. L'adresse atteinte après les redirections est vérifiée elle aussi.

**English**
- Signed updates: Calque installs an update only if its archive is listed in a manifest signed by the
  publisher's key (Ed25519, kept off GitHub); a stolen GitHub access can no longer push code to installed
  copies. The address reached after redirects is checked as well.

### 0.1.1

**Français**
- Avertissement de place pour le cliché proportionné à la taille du volume (plus de fausse alerte sur un
  petit volume presque vide).
- La partition réservée de Microsoft (MSR) n'est plus affichée « inconnu ».

**English**
- Snapshot free-space warning scaled to the volume size (no more false alarm on a small, nearly empty volume).
- The Microsoft reserved partition (MSR) is no longer shown as "unknown".

### 0.1.0

**Français**
- Première version. Clonage d'un disque GPT ou MBR sur un disque au moins aussi grand, identifiants
  conservés (le clone démarre sans réparation).
- Windows : copie à chaud du disque système par cliché instantané (VSS) ; Linux : copie depuis une clé live.
- Seuls les blocs occupés des volumes NTFS sont copiés ; relecture et comparaison de chaque bloc.
- Partition de récupération reportée en fin de disque ; onglet « Après le clonage » : agrandir C:,
  réparer l'environnement de récupération.
- Refus expliqués : secteurs de 4096 octets présentés par un boîtier USB, BitLocker, disque dynamique,
  cible trop petite, source montée (Linux).
- Boîtier USB qui décroche : attente et reconnexion automatiques (même sous un autre numéro) ; sinon arrêt
  propre et bouton « Reprendre », qui repart du même cliché là où la copie s'était arrêtée.
- Copie bridée pour ménager un boîtier USB qui chauffe ; mise en veille de Windows bloquée pendant la copie.
- Secteurs illisibles sur la source : avertissement, puis « Continuer malgré tout » (remplis de zéros, comptés).
- Plan avec quantité à copier et durée estimée ; état de santé du disque source signalé.

**English**
- First version. Clones a GPT or MBR disk to a disk at least as large, identifiers kept (the clone boots
  with no repair).
- Windows: hot copy of the system disk through a snapshot (VSS); Linux: copy from a live stick.
- Only the used blocks of NTFS volumes are copied; every block is read back and compared.
- Recovery partition moved to the end of the disk; “After cloning” tab: extend C:, repair the recovery
  environment.
- Explained refusals: 4096-byte sectors presented by a USB enclosure, BitLocker, dynamic disk, target too
  small, mounted source (Linux).
- USB enclosure dropping out: automatic wait and reconnection (even under a new number); otherwise a clean
  stop and a “Resume” button that restarts from the same snapshot where the copy stopped.
- Capped copy speed to spare a USB enclosure that heats up; Windows sleep blocked during the copy.
- Unreadable sectors on the source: warning, then “Continue anyway” (filled with zeros, counted).
- Plan with the amount to copy and an estimated time; source disk health reported.
