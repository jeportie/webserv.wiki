![ChatGPT Image Apr 23, 2025, 11_06_55 PM](https://github.com/user-attachments/assets/c6dc8397-3249-4fe6-b951-dca0fb7bd26f)

Parfait, décomposons et connectons chaque composant de l'écosystème des conteneurs Linux, du plus bas niveau jusqu'à l’orchestration avec Kubernetes :

---

## 1. **Primitives du noyau Linux**

Ces sont les **briques de base** utilisées pour isoler et limiter les processus dans un conteneur.

### a. **Namespaces**
> Permettent d’isoler des ressources par processus. Chaque conteneur a l’illusion d’être seul sur le système.

- `pid`: chaque conteneur a sa propre numérotation de processus
- `net`: interfaces réseau indépendantes
- `mnt`: système de fichiers propre
- `uts`: nom d’hôte isolé
- `ipc`: canaux IPC isolés
- `user`: permet d’avoir un root dans le conteneur qui n’est pas root sur l’hôte

### b. **cgroups (Control Groups)**
> Contrôlent les **ressources** allouées à chaque conteneur (CPU, RAM, IO, etc.).

### c. **OverlayFS**
> Système de fichiers empilés qui permet aux conteneurs de partager une image de base, tout en conservant des modifications locales dans une couche "au-dessus".

---

## 2. **LXC (Linux Containers)**
> LXC est une **abstraction directe** sur les primitives du noyau. Avant Docker, on utilisait LXC avec des fichiers de conf pour créer des conteneurs à la main.

- Combine `namespaces` + `cgroups` + un système de fichiers pour faire tourner un conteneur.
- Peu convivial, mais très proche du système.

---

## 3. **runc**
> `runc` est le **runtime standard** de conteneur conforme à la **spécification OCI**.

- Il **exécute** réellement un conteneur : crée les namespaces, applique les cgroups, monte le filesystem.
- Il est **utilisé par Docker, Podman, containerd**, etc.
- Ne fait qu’un travail : **lancer un conteneur à partir d’une spec**.

---

## 4. **containerd**
> C’est un **daemon** (démon) de gestion des conteneurs.

- Utilisé par **Docker** pour gérer le cycle de vie des conteneurs.
- Il **orchestrationne runc** : il prépare les images, les mounts, le réseau, puis appelle `runc`.
- Il peut aussi être utilisé seul (par Kubernetes par ex.)

---

## 5. **Docker**
> C’est une **surcouche de confort** pour les développeurs.

- Docker fait appel à **containerd** → qui appelle **runc**.
- Il gère aussi : images, volumes, registres, réseau, logs, etc.
- Très pratique en local, moins utilisé en prod directement (remplacé par containerd ou Podman dans Kubernetes).

---

## 6. **Podman**
> Alternative à Docker, **sans daemon**, plus sécurisé (rootless), mais aussi basé sur `runc`.

---

## 7. **Kubernetes**
> C’est un **orchestrateur** de conteneurs.

- Il gère **des clusters** de machines (nodes).
- Il ne crée pas directement les conteneurs, il utilise un **container runtime** (comme `containerd`) pour le faire.
- Kubernetes manipule **des Pods** (ensemble d’un ou plusieurs conteneurs) et confie leur exécution au runtime.
- Il gère aussi :
  - Le placement des conteneurs (scheduling)
  - La résilience (restarts, redéploiements)
  - Le réseau (via CNI)
  - Le stockage (via CSI)
  - L'autoscaling, les mises à jour, etc.

---