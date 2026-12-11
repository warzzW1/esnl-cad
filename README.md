# ESNL-CAD
ESNL-CAD (Container Administration & Deployment) est une application web qui aide à écrire, comprendre et vérifier des commandes et des fichiers Docker.

Application web pédagogique qui aide à écrire, comprendre et vérifier des commandes et des fichiers Docker. Elle ne lance rien sur la machine de l'utilisateur : elle produit un texte (une commande, un diagnostic) que l'on copie ensuite pour l'utiliser avec Docker sur son poste.

L'application contient trois outils.

| Outil | Page | Rôle |
|---|---|---|
| Générateur de commande `docker run` | `docker-run.html` | Construit la commande en direct à partir des options choisies (image, ports, volumes, variables, redémarrage, réseau) et explique chaque élément. |
| Décodeur de nom d'image | `nom-image.html` | Décompose un nom d'image en registre, espace de noms, dépôt, étiquette et empreinte, en montrant les valeurs que Docker ajoute implicitement. |
| Vérificateur de Dockerfile | `dockerfile.html` | Signale les erreurs et les mauvaises pratiques courantes d'un Dockerfile, ligne par ligne. |

Les couleurs du bandeau et du pied de page (bleu `#254061`, orange `#eb6a07`) reprennent celles des modèles de présentation de l'ESNL. Elles sont définies au début de `src/css/style.css`.

C'est un site statique : du HTML, du CSS et du JavaScript, sans framework ni étape de compilation. En production, il est servi par un serveur Nginx dans un conteneur.

---
# Prérequis
---

| Outil | Version | Utilité |
|---|---|---|
| Docker (Docker Desktop sous Windows 11, ou Docker Engine sous WSL2/Ubuntu/Debian) | avec Docker Compose v2 (commande `docker compose`) | Construire l'image et lancer l'application. |
| Node.js | 22.13 ou plus récente (24 recommandée) | Lancer le lint et les tests automatisés. Facultatif : les tests peuvent aussi être lancés dans un conteneur (voir plus bas). |
| Un navigateur web | version récente | Utiliser l'application. |

---
# Structure du projet
---

```
esnl-cad/
├── .github/
│   └── workflows/
│       └── ci-cd.yml             pipeline CI/CD (GitHub Actions) : intégration, image, déploiement
├── src/                          code de l'application (seul dossier copié dans l'image finale)
│   ├── index.html                page d'accueil
│   ├── docker-run.html           page de l'outil 1
│   ├── nom-image.html            page de l'outil 2
│   ├── dockerfile.html           page de l'outil 3
│   ├── favicon.svg               icône de l'onglet
│   ├── img/
│   │   ├── logo-esnl.png         logo de l'école (bandeau)
│   │   └── logo-trentindev.png   logo trentinDev (pied de page)
│   ├── css/
│   │   └── style.css             mise en page commune
│   └── js/
│       ├── outils/               logique de chaque outil, sans affichage (testée automatiquement)
│       │   ├── docker-run.js
│       │   ├── nom-image.js
│       │   └── dockerfile.js
│       └── pages/                lien entre la logique et la page HTML (lecture des champs, affichage)
│           ├── docker-run-page.js
│           ├── nom-image-page.js
│           └── dockerfile-page.js
├── tests/                        tests automatisés, un fichier par outil
│   ├── docker-run.test.js
│   ├── nom-image.test.js
│   └── dockerfile.test.js
├── Dockerfile                    recette de l'image de production (multistage : tests puis Nginx)
├── compose.yaml                  lancement de l'application, paramétré par des variables
├── .env.example                  modèle documenté du fichier .env (versionné)
├── deploy.sh                     déploiement de l'image publiée dans un conteneur, avec vérifications
├── eslint.config.js              configuration de l'outil de lint ESLint
├── .dockerignore                 fichiers exclus de la construction de l'image
├── .gitignore                    fichiers exclus du dépôt Git (dont .env)
├── package.json                  nom, version, commandes de test et de lint, dépendances de développement
├── package-lock.json             versions exactes des dépendances (utilisé par npm ci)
└── README.md
```

La séparation entre `js/outils/` et `js/pages/` est volontaire. Les fichiers de `js/outils/` ne contiennent que des calculs : ils reçoivent des données et renvoient un résultat, sans toucher à la page. C'est ce qui permet de les tester automatiquement, sans navigateur.

---
# Lancer l'application
---

## Avec Docker (méthode de production)

▶️ Se placer dans le dossier du projet, puis créer le fichier de configuration (une seule fois) :

```bash
cp .env.example .env
```

Le fichier `.env` contient les valeurs propres à la machine. Il n'est jamais versionné ni copié dans l'image. Les variables disponibles :

| Variable | Valeur par défaut | Rôle |
|---|---|---|
| `ESNL_CAD_PORT` | `8080` | Port de la machine sur lequel l'application est publiée. |
| `ESNL_CAD_IMAGE` | `esnl-cad` | Nom de l'image Docker. |
| `ESNL_CAD_TAG` | `local` | Étiquette (version) de l'image. |

Si une variable n'est pas définie, `compose.yaml` utilise la valeur par défaut. Une variable définie dans le terminal l'emporte sur le fichier `.env`.

▶️ Vérifier la configuration obtenue, une fois les variables remplacées :

```bash
docker compose config
```

▶️ Construire l'image et démarrer le conteneur :

```bash
docker compose up -d --build
```

▶️ Vérifier l'état du conteneur :

```bash
docker compose ps
```

La colonne `STATUS` doit afficher `healthy` au bout de quelques secondes : cela signifie que le contrôle de santé défini dans le `Dockerfile` a vérifié que la page répond.

▶️ Ouvrir http://localhost:8080 dans un navigateur (ou le port choisi dans `.env`).

▶️ Arrêter et supprimer le conteneur :

```bash
docker compose down
```

## Sans Docker (pour un essai rapide)

▶️ Ouvrir le fichier `src/index.html` directement dans un navigateur, par un double-clic.

Toutes les fonctions sont disponibles, mais le bouton de copie utilise une méthode de repli, car les navigateurs limitent l'accès au presse-papiers pour les pages ouvertes depuis un fichier.

---
# Lancer le lint et les tests
---

Les tests vérifient la logique des trois outils (35 tests au total). Le lint (ESLint) analyse le code sans l'exécuter et signale les erreurs probables. Les deux doivent réussir avant toute mise en production.

▶️ Avec Node.js installé sur la machine :

```bash
npm ci
npm run lint
npm test
```

▶️ Sans Node.js, les tests seuls, dans un conteneur temporaire (ils n'ont besoin d'aucune dépendance) :

```bash
docker run --rm -v "$PWD":/app -w /app node:24-alpine npm test
```

Le lint ne doit afficher aucune erreur. Le résumé final des tests contient notamment les lignes suivantes ; les tests ont réussi quand la ligne `fail` vaut 0 :

```
ℹ tests 35
ℹ pass 35
ℹ fail 0
```

Les tests sont aussi exécutés à chaque construction de l'image Docker (voir « Image de production ») et à chaque exécution du pipeline.

Le fichier `tests/dockerfile.test.js` contient un test particulier : il applique le vérificateur au `Dockerfile` du projet lui-même. Si une modification du `Dockerfile` introduit une mauvaise pratique, ce test échoue.

---
# Image de production
---

Le `Dockerfile` est multistage : il contient deux étapes, et seule la dernière forme l'image finale.

| Étape | Image de départ | Rôle | Va en production |
|---|---|---|---|
| `tests` | `node:24-alpine` | Installe les dépendances (`npm ci`) et exécute les tests (`npm test`). | non |
| finale | `nginxinc/nginx-unprivileged:1.30-alpine` | Reçoit le dossier `src/` depuis l'étape `tests` (`COPY --from=tests`) et le sert avec Nginx. | oui |

L'instruction `COPY --from=tests` relie les deux étapes : l'image finale ne peut exister que si les tests ont réussi. L'image finale ne contient ni Node.js, ni les dépendances de développement, ni les tests : elle est environ trois fois plus légère que l'étape de tests, et sa surface d'attaque est réduite.

Les points à retenir de l'image finale :

| Élément | Valeur | Raison |
|---|---|---|
| Image de base | `nginxinc/nginx-unprivileged:1.30-alpine` | Version précise de Nginx, variante légère (Alpine). |
| Contenu copié | dossier `src/` uniquement, depuis l'étape `tests` | Les tests et la documentation ne vont pas en production. |
| Utilisateur | `101` (utilisateur `nginx`) | Le conteneur ne tourne pas en root. |
| Port exposé | `8080` | Port d'écoute configuré par l'image de base, à la place du port 80 habituel de Nginx. |
| Contrôle de santé | requête sur `http://127.0.0.1:8080/` toutes les 30 secondes | Docker sait si l'application répond, et pas seulement si le conteneur tourne. |

## Pourquoi un utilisateur non root (`USER 101`)

Le conteneur s'exécute avec l'utilisateur `nginx` (uid 101) : `docker exec esnl-cad id` affiche `uid=101(nginx)`, et tous les processus du conteneur lui appartiennent. Une tentative de création de fichier dans `/usr/share/nginx/html` est refusée (`Permission denied`), car les fichiers du site appartiennent à root et ne sont accessibles qu'en lecture. Le même essai lancé en root (`docker run --user 0 …`) réussit. Un attaquant qui prendrait la main sur Nginx ne pourrait donc pas modifier le site, et une faille d'isolement ne lui donnerait pas les droits d'administrateur sur la machine hôte.

## Rôle du fichier `.dockerignore`

Le fichier `.dockerignore` exclut du contexte de construction `.git`, `node_modules`, `*.md` et `.env`. Ces fichiers ne peuvent donc jamais se retrouver dans l'image, même avec l'instruction `COPY . .` de l'étape `tests` : l'image n'est pas alourdie, et ni l'historique Git ni des valeurs sensibles n'y sont copiés. Le dossier `tests` n'y figure volontairement pas : s'il était exclu, l'étape `tests` n'exécuterait aucun test (`tests 0`) et la construction réussirait sans rien vérifier.

▶️ Construire l'image seule, sans la lancer (les tests sont exécutés pendant la construction, qui échoue si l'un d'eux échoue) :

```bash
docker build -t esnl-cad:1.0.0 .
```

▶️ Afficher la sortie des tests pendant la construction :

```bash
docker compose build --progress=plain
```

▶️ Lancer l'image sans Docker Compose :

```bash
docker run -d --name esnl-cad -p 8080:8080 esnl-cad:1.0.0
```

---
# Ajouter un outil
---

Chaque outil suit la même organisation en quatre fichiers. Pour ajouter un outil nommé par exemple `mon-outil` :

| Fichier | Rôle |
|---|---|
| `src/js/outils/mon-outil.js` | La logique, sur le modèle de `nom-image.js` : une fonction qui reçoit la saisie et renvoie un résultat. |
| `tests/mon-outil.test.js` | Les tests de cette logique, sur le modèle de `nom-image.test.js`. |
| `src/mon-outil.html` | La page, sur le modèle de `nom-image.html`, qui charge les deux scripts ci-dessous. |
| `src/js/pages/mon-outil-page.js` | La lecture des champs de la page et l'affichage du résultat. |

Il faut ensuite ajouter le lien vers la nouvelle page dans le menu de chaque fichier HTML, et une carte sur la page d'accueil `src/index.html`.

---
# Pipeline CI/CD
---

Le pipeline est décrit dans `.github/workflows/ci-cd.yml` et s'exécute avec GitHub Actions.

## Déclenchement

| Événement | Jobs exécutés |
|---|---|
| Push sur `main` | Intégration, Image (avec publication), Déploiement |
| Pull request vers `main` | Intégration, Image (sans publication) |

## Jobs

| Job | Étapes | Condition |
|---|---|---|
| Intégration | installation des dépendances (`npm ci`), lint (`npm run lint`), tests (`npm test`) | toujours |
| Image | construction de l'image multistage, analyse des vulnérabilités avec Trivy (rapport non bloquant sur les niveaux CRITICAL et HIGH), publication sur GitHub Container Registry | après la réussite d'Intégration ; publication sur push uniquement |
| Déploiement | exécution de `deploy.sh` : connexion au registre, téléchargement de l'image, lancement du conteneur, attente de l'état `healthy`, vérification de la page d'accueil | après la réussite d'Image, sur push uniquement |

Chaque job ne démarre que si le précédent a réussi : une erreur de lint, un test en échec ou une image qui ne se construit pas empêchent la publication et le déploiement. Le pipeline a été vérifié sur trois erreurs volontaires : un test en échec (arrêt à l'étape « Tests »), une analyse Trivy rendue bloquante (arrêt à l'étape « Analyser les vulnérabilités »), et un contrôle de santé sur un mauvais port (arrêt à l'étape « Déployer »).

Chaque action est épinglée par l'empreinte (SHA) complète du commit de sa version, indiquée en commentaire, pour qu'une étiquette déplacée ne puisse pas introduire du code malveillant dans le pipeline. Chaque job ne reçoit que les droits nécessaires : seul le job Image a `packages: write`.

## Image publiée

L'image est publiée sous le nom `ghcr.io/warzzw1/esnl-cad`, avec l'étiquette `sha-` suivie des 7 premiers caractères du commit qui l'a produite (par exemple `sha-1dcae10`). Les versions publiées sont visibles dans la rubrique « Packages » du dépôt, et chacune peut être redéployée à tout moment.

## Secrets nécessaires

| Secret | Contenu | Utilisé par |
|---|---|---|
| `GHCR_TOKEN` | jeton personnel GitHub (classic) avec la seule portée `read:packages` et une date d'expiration | `deploy.sh`, pour télécharger l'image |

Le job Image publie avec le jeton automatique `GITHUB_TOKEN`, qui ne demande aucune configuration. Aucun jeton n'est écrit dans un fichier du dépôt.

## Déployer à la main

▶️ Depuis le dossier du projet, avec Docker et le jeton (`read -rs` lit le jeton sans l'afficher ni l'enregistrer dans l'historique) :

```bash
export GHCR_USER=warzzw1
read -rs GHCR_TOKEN
export GHCR_TOKEN
bash deploy.sh ghcr.io/warzzw1/esnl-cad sha-1dcae10
```

Le script s'arrête avec un code d'erreur si le conteneur n'atteint pas l'état `healthy` ou si la page d'accueil ne répond pas.

▶️ Après usage, arrêter l'application, fermer la connexion au registre et effacer le jeton du terminal :

```bash
docker compose down
docker logout ghcr.io
unset GHCR_TOKEN
```
