# G.Foisy_Web-Interface (Experimental -- Need to be updated have add New EXT2 File system not complete but habe been able to export as .img n mount in Real ubuntu filesystem as drive :D)

**Guil-OS Web v0.1** | Experimental browser-based operating environment | *Un noyau minuscule. Un état vivant. Aucune sauvegarde imposée.*

> **One HTML file. A modular runtime. A filesystem that lives only as long as the page.**
>
> **Un fichier HTML. Un environnement modulaire. Un système de fichiers qui disparaît à la fermeture.**
>
> **Unum documentum HTML. Nucleus modularis. Systema fasciculorum temporarium.**

**Languages / Langues / Linguae:** [Français](#français) · [English](#english) · [Latina moderna](#latina-moderna)

---

## Français

### Et si un simple onglet pouvait héberger tout un environnement informatique ?

**Guil-OS Web** est une expérience de conception de système : un environnement modulaire exécuté dans un onglet, à partir d'un seul fichier HTML contenant du JavaScript et du CSS. Le document livré est statique, mais son état, ses commandes et son système de fichiers sont dynamiques.

Ce projet explore une question simple : **de combien de matériel, de cycles et de persistance un environnement informatique a-t-il réellement besoin ?**

### Ce qui fonctionne dans la version présentée

- **Micro-noyau `K`** : registre de modules et répartition des commandes.
- **Modules** : `fs`, `screen`, `keyboard`, `shell` et `timer`.
- **FS virtuel modifiable** : création, lecture et écriture de fichiers en mémoire JavaScript.
- **Table dynamique nom | secteur** : secteurs *logiques* de 512 unités; ce n'est pas un disque réel.
- **Terminal** : affichage de 80 colonnes avec historique, défilement et invite de commande.
- **Entrées** : tampon circulaire de 128 positions, analogue conceptuel d'une file d'interruptions clavier.
- **Horloge logique** : temporisateur demandé toutes les 10 ms, soit **100 Hz nominaux**, sans changer la fréquence du processeur.

### Commandes

| Commande | Fonction |
| --- | --- |
| `-help` | Afficher l'aide |
| `-mods` | Afficher les modules |
| `-ls` | Afficher la table des fichiers |
| `-cat nom` | Lire un fichier |
| `-crt nom` | Créer un fichier |
| `-wrt nom texte` | Écrire le contenu d'un fichier |
| `-clear` | Effacer l'écran |

### Vie privée : un principe, pas une promesse d'invisibilité

Les modifications du FS restent dans la mémoire JavaScript de la page : un rechargement repart des fichiers initiaux. Cette version **n'utilise pas de stockage persistant pour les changements du FS**.

Cela **ne garantit ni l'anonymat ni l'absence totale de traces** : navigateur, système hôte, réseau et hébergeur restent des couches distinctes.

### Pistes futures (non implémentées dans cette version)

- Module de communication **WebSocket**.
- Adaptateurs vers un **stockage distant facultatif**.
- **Chargement de modules externes** avec validation et limites de confiance.
- Mesures comparatives de latence, mémoire et activité à différentes fréquences logiques.

### Exécution

Ouvrir le fichier HTML dans un navigateur compatible JavaScript, puis cliquer dans le terminal et taper `-help`. Aucun service serveur n'est nécessaire pour les fonctionnalités montrées dans ce prototype autonome.

---

## English

### What if one browser tab could host an entire computing environment?

**Guil-OS Web** is an operating-environment experiment: a modular runtime inside a browser tab, delivered as one HTML file with embedded JavaScript and CSS. The delivered document is static; its runtime state, commands, and virtual filesystem are not.

The guiding question is: **How much hardware, scheduling, and persistence does a useful computing environment actually require?**

### Implemented in the shown version

- **Tiny `K` kernel** for registering modules and dispatching commands.
- **Modules:** `fs`, `screen`, `keyboard`, `shell`, `timer`.
- **Mutable virtual FS:** create, read and write in JavaScript memory.
- **Dynamic name | sector table:** logical sectors of 512 units, not physical disk blocks.
- **Terminal:** 80-column display, command history and scrolling.
- **Keyboard queue:** 128-slot circular buffer.
- **Logical timer:** requested every 10 ms (**nominal 100 Hz**); this is not the host CPU's clock speed.

### Commands

| Command | Action |
| --- | --- |
| `-help` | Show help |
| `-mods` | List modules |
| `-ls` | List the file table |
| `-cat name` | Read file |
| `-crt name` | Create file |
| `-wrt name text` | Write file contents |
| `-clear` | Clear the terminal |

### Privacy by design, without impossible guarantees

Filesystem edits reside in the page's JavaScript memory and reset on page reload. This version does **not persist those edits**.

Ephemeral application state is **not** a promise of anonymity or zero traces: browser, operating system, network and hosting infrastructure have their own visibility.

### Roadmap ideas (not implemented here)

- **WebSocket** communication module.
- Optional **remote storage** adapters.
- Verified **external module loading** with clear trust boundaries.
- Benchmarks of latency, memory and activity across logical timer frequencies.

### Run

Open the HTML file in a JavaScript-capable browser, focus the terminal and enter `-help`. The demonstrated standalone prototype requires no server for its core features.

---

## Latina moderna

*Latinitas nova experimentalis: vocabula technica moderna ad usum hodiernum accommodata; non est versio Latina classica stricte philologica.*

### Num una tabula navigatoris systema computatorium gerere potest?

**Guil-OS Web** est experimentum systematis operationalis intra **navigatorem interretialem**. Unum documentum HTML codicem JavaScript et stilum CSS continet. Documentum initio fixum est; **status executionis et systema fasciculorum mutantur**.

Quaestio princeps: **quantam memoriam, quantos circuitus computationis, et quantam conservationem permanentem revera requirimus?**

### Facultates iam effectae

- **Nucleus minimus `K`**: modulos registrat et mandata distribuit.
- **Moduli**: `fs`, `screen`, `keyboard`, `shell`, `timer`.
- **Systema fasciculorum virtuale**: fasciculos creare, legere et mutare in memoria JavaScript.
- **Tabula nominis et sectoris**: sectores logici, non discus physicus.
- **Terminale**: octoginta columnae, historia mandatorum et volutatio textus.
- **Copia circularis clavium**: 128 loca.
- **Temporis pulsus logicus**: intervallum petitum 10 ms, sive **100 Hz nominales**; non est frequentia CPU.

### Mandata (nomina originalia servantur)

| Mandatum | Significatio |
| --- | --- |
| `-help` | Auxilium ostendere |
| `-mods` | Modulos enumerare |
| `-ls` | Tabulam fasciculorum ostendere |
| `-cat nomen` | Fasciculum legere |
| `-crt nomen` | Fasciculum creare |
| `-wrt nomen textus` | Textum scribere |
| `-clear` | Terminale purgare |

### Memoria temporaria et secretum

Mutationes fasciculorum in memoria paginae manent. Pagina renovata, status initialis redit. **Nulla conservatio permanens mutationum** hoc exemplari addita est.

Hoc tamen **non efficit invisibilitatem aut anonymitatem absolutam**: navigator, systema hospes, rete et servitor suas observationes habere possunt.

### Proposita futura (nondum effecta)

- Modulus **WebSocket** ad communicationem bidirectionalem.
- **Repositoria remota** libera electione adhibenda.
- **Moduli externi** cum verificatione et finibus fiduciae.
- Experimenta de tempore responsionis, memoria et frequentia logica.

### Initium

Documentum HTML in navigatore JavaScript apto aperi; terminale elige; mandatum `-help` inscribe.

---

## Project notes / Notes du projet / Notae

- **Status:** experimental proof of concept / prototype expérimental / experimentum.
- **Not a hardware OS:** it executes inside the browser's JavaScript environment.
- **No claim of complete security or forensic invisibility.**
- **Author / Auteur / Auctor:** G. Foisy.

> Build less. Understand more. Question the layers.
>
> Construire moins. Comprendre davantage. Questionner les couches.
>
> Minus construe. Plus intellege. Strata interroga.
