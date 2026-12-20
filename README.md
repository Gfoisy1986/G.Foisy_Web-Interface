# Guil-OS Web

**Guil-OS Web v0.2** | Evented browser-based operating environment | *Un noyau minuscule. Un état vivant. Une sauvegarde locale maîtrisée.*

One HTML file. A modular runtime. An evented virtual filesystem persisted in **IndexedDB**, with single-file and `.zip` exports[cite: 1, 2].  
Un fichier HTML. Un environnement modulaire. Un système de fichiers persistant via **IndexedDB** et exportable.  


**Languages / Langues / Linguae:** [Français](#français) · [English](#english)

---

## Français

### Et si un simple onglet pouvait héberger tout un environnement informatique ?

**Guil-OS Web** est une expérience de conception de système exécutée dans un onglet à partir d'un seul fichier HTML (JS + CSS)[cite: 1, 2]. 

La **v0.2** remplace l'ancienne mémoire volatile pure par un **VFS événementiel** (`create`, `write`, `delete`, `rename`) branché sur **IndexedDB** pour survivre aux rechargements[cite: 1, 2].

### Note sur EXT2 et `.img`

La couche expérimentale **EXT2** (export `.img` montable sous Ubuntu) n'est **pas** embarquée dans le noyau VFS `v0.2` : ce prototype utilise une table logique (`Map`) + `IndexedDB`[cite: 1, 2]. 

Pour l'échange quotidien, `-export` privilégie le téléchargement direct d'un fichier ou d'une archive `.zip` (dossier ou disque complet), plus simple qu'une image brute à monter.

### Commandes (v0.2)

| Commande | Fonction |
| :--- | :--- |
| `-help` | Afficher l'aide |
| `-mods` | Afficher les modules enregistrés |
| `-ls` | Afficher la table des fichiers |
| `-cat <nom>` | Lire un fichier |
| `-crt <nom>` | Créer un fichier |
| `-wrt <nom> <texte>` | Écrire dans un fichier |
| `-mv <source> <cible>` | Renommer ou déplacer un fichier |
| `-rm <nom>` | Supprimer un fichier |
| `-export <fichier \| dossier \| all>` | Télécharger un fichier tel quel ou un dossier/VFS en `.zip` |
| `-reset` | Effacer IndexedDB et restaurer les fichiers par défaut |
| `-clear` | Effacer le terminal |

### Persistance et vie privée

Les modifications sont persistées localement dans **IndexedDB** (`guil_os_vfs`) après un court debounce, avec garde-fou `source` (`idb`, `shell`, `system`),

pour éviter les boucles d'écho. Cela ne garantit ni l'anonymat ni l'absence de traces côté navigateur, OS hôte ou réseau[cite: 1, 2].

### Pistes futures

* Éditeur collaboratif `/app/edit` multi-curseurs (WebSocket + CRDT/Yjs) au-dessus du VFS.
* Adaptateur optionnel d'export `.img` / EXT2 séparé de la boucle principale[cite: 1, 2].
* Portail membres, isolation `/home` & `/app`, et chargement modulaire vérifié.

### Exécution

Ouvrir `guil-os-web.html` dans un navigateur moderne, cliquer dans le terminal et saisir `-help`[cite: 1, 2]. Aucun backend n'est requis.

---

## English

### What if one browser tab could host an entire computing environment?

**Guil-OS Web v0.2** is a single-file browser runtime with a tiny `K` kernel, **evented VFS mutations** (`create`, `write`, `delete`, `rename`), 

and **IndexedDB** persistence so UI panes (file table, event bus log) react without polling[cite: 1, 2].

### EXT2 & `.img` status

The experimental **EXT2** `.img` work (mountable in Ubuntu) is separate from the `v0.2` browser VFS, which uses a `Map` + `IndexedDB` backing store rather than raw disk blocks[cite: 1, 2]. 

Because mounting unknown raw images is friction-heavy, `-export` focuses on direct single-file downloads and zero-dependency `.zip` archives for folders or the full VFS[cite: 1, 2].

### Commands (v0.2)

| Command | Action |
| :--- | :--- |
| `-help` | Show help |
| `-mods` | List registered modules |
| `-ls` | List the file table |
| `-cat <name>` | Read a file |
| `-crt <name>` | Create an empty file |
| `-wrt <name> <text>` | Write content to a file |
| `-mv <from> <to>` | Rename or move a file |
| `-rm <name>` | Delete a file |
| `-export <file \| folder \| all>` | Download a file as-is or export a folder/VFS as `.zip` |
| `-reset` | Wipe IndexedDB and restore seed files |
| `-clear` | Clear the terminal |

### Persistence & privacy

Changes are debounced into **IndexedDB** (`guil_os_vfs`), and events carry a `source` tag (`idb`, `shell`, `system`) to prevent echo loops. 

Local persistence is not anonymity or tracker immunity[cite: 1, 2].

### Roadmap

* Multi-cursor `/app/edit` (WebSockets + CRDT/Yjs) layered over committed VFS snapshots[cite: 1, 2, 4].
* Optional EXT2/`.img` serializer adapter[cite: 1, 2].
* Member portal, path/permission isolation, and validated external modules[cite: 1, 2, 4].

### Run

Open `guil-os-web.html` in a JavaScript-enabled browser, focus the terminal, and run `-help`[cite: 1, 2].



---

## Project notes / Notes du projet / Notae

- **Status:** prototype expérimental.

- **Auteur**  Guillaume Foisy


> Construire moins. Comprendre davantage. Questionner les couches.

