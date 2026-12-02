# MyBestSim - Catalogue eSIM et recommandations de voyage

**MyBestSim** est une application web permettant de consulter un catalogue d'offres eSIM, de rechercher des forfaits selon une destination et d'obtenir des recommandations adaptées aux besoins du voyageur.

Le projet intègre l'API **eSIM Go** afin de récupérer les offres disponibles et leurs caractéristiques, notamment les destinations couvertes, le volume de données, la durée de validité, les prix fournisseurs et les réseaux partenaires lorsqu'ils sont renseignés.

## Démonstration

- **Application en ligne :** https://mybestsim-seo.onrender.com
- **Dépôt GitHub :** https://github.com/911-hex/mybestsim-SEO
- **Documentation API :** https://mybestsim-seo.onrender.com/docs

L'application est hébergée sur Render et accessible directement depuis un navigateur, sans installation locale.

## Fonctionnalités

### 1. Consultation du catalogue eSIM

- Récupération des offres depuis l'API eSIM Go.
- Recherche des forfaits selon le pays ou la destination.
- Affichage des caractéristiques disponibles :
  - Nom et description de l'offre.
  - Pays et territoires couverts.
  - Volume de données.
  - Durée de validité.
  - Prix fournisseur.
  - Réseaux mobiles partenaires, lorsque renseignés.
- Actualisation du catalogue.
- Mise en cache des données pour limiter les appels au fournisseur.

### 2. Recommandations eSIM

Une API de recommandation permet de sélectionner des offres selon plusieurs critères :

- Destination du voyage.
- Durée du séjour.
- Profil de consommation : faible, moyen ou élevé.
- Besoin éventuel de connexion en mer.
- Nombre de recommandations souhaitées.

Les offres sont classées selon les critères définis dans le backend, notamment le volume de données, le prix et la durée de validité.

Les recommandations restent indicatives et reposent sur les informations disponibles dans le catalogue fournisseur.

### 3. Simulateur de préparation d'une croisière

L'application intègre également un simulateur permettant de préparer ses besoins de connectivité pendant une croisière.

Il prend en compte :
- La région de destination.
- La durée du voyage.
- Le niveau de consommation Internet.
- Le type de connexion envisagé en mer.

Il génère une checklist personnalisée pour aider le voyageur à vérifier les destinations couvertes, les conditions des forfaits, les solutions Wi-Fi et les éventuels frais de roaming maritime.

Ce simulateur fournit des conseils indicatifs et ne garantit pas la disponibilité d'un réseau en mer.

## Architecture technique

Le projet repose sur une architecture composée de trois éléments principaux :

| Composant | Technologies | Rôle |
|---|---|---|
| Frontend | HTML5, CSS3, JavaScript | Interface utilisateur et interactions |
| Backend | Python, FastAPI | Gestion des requêtes, traitement des données et recommandations |
| Fournisseur | API eSIM Go v2.5 | Récupération du catalogue eSIM |

Le backend FastAPI sert également les fichiers statiques du frontend. Cette organisation permet de centraliser l'application et son API sur un même domaine.

### Architecture générale

```text
                    UTILISATEUR
                         |
                         v
              APPLICATION MYBESTSIM
                 HTML / CSS / JS
                         |
                         v
                  BACKEND FASTAPI
                         |
             +-----------+-----------+
             |                       |
             v                       v
       API Catalogue          API Recommandations
             |                       |
             +-----------+-----------+
                         |
                         v
                   API eSIM GO
                         |
                         v
                  CATALOGUE eSIM
```

## Technologies utilisées

**Frontend**
- HTML5
- CSS3
- JavaScript
- Lucide Icons

**Backend**
- Python
- FastAPI
- Uvicorn
- HTTPX
- Python-dotenv

**API et hébergement**
- eSIM Go API v2.5
- Render

## Endpoints API

Le backend expose plusieurs endpoints REST.

### Vérification de l'état du backend

```http
GET /health
```

Permet de vérifier que le serveur fonctionne et que la variable d'environnement contenant la clé API est configurée.

Exemple de réponse :

```json
{
  "status": "ok",
  "api_key_configured": true
}
```

### Consultation du catalogue

```http
GET /api/catalogue?destination=France
```

Permet de récupérer les offres correspondant à une destination.

Paramètres :
- `destination` : pays ou destination recherchée (facultatif).
- `refresh` : force l'actualisation du catalogue lorsqu'il est défini à `true`.

La réponse contient notamment :
- Le fournisseur.
- La date de vérification.
- Le nombre d'offres retournées.
- La liste des offres et leurs caractéristiques.

### Recommandations personnalisées

```http
GET /api/recommendations?destination=France&duration=7&usage=medium&at_sea=false&limit=5
```

Paramètres :

| Paramètre | Description |
|---|---|
| destination | Destination recherchée |
| duration | Durée du voyage en jours |
| usage | Profil : low, medium ou high |
| at_sea | Besoin de connexion en mer |
| limit | Nombre maximal de recommandations (1 à 20) |

Les recommandations sont indicatives. La compatibilité avec les réseaux maritimes n'est pas garantie par les données du catalogue.

### Documentation interactive

FastAPI fournit une documentation interactive accessible à l'adresse :

https://mybestsim-seo.onrender.com/docs

## Installation et exécution en local

### Prérequis

- Python 3.10 ou supérieur.
- pip.
- Une clé API eSIM Go valide.

### 1. Cloner le dépôt

```bash
git clone https://github.com/911-hex/mybestsim-SEO.git

cd mybestsim-SEO
```

### 2. Installer les dépendances

```bash
python3 -m pip install -r backend/requirements.txt
```

### 3. Configurer les variables d'environnement

Créer un fichier `.env` dans le dossier `backend` à partir du fichier `.env.example` :

macOS / Linux :

```bash
cp backend/.env.example backend/.env
```

Windows PowerShell :

```powershell
Copy-Item backend/.env.example backend/.env
```

Configurer ensuite les variables nécessaires :

```env
ESIM_GO_API_KEY=VOTRE_CLE_API
CATALOGUE_CACHE_TTL_SECONDS=1800
```

La variable `ESIM_GO_API_KEY` doit contenir une clé API valide fournie par eSIM Go.

Ne jamais publier cette clé dans le dépôt GitHub.

### 4. Démarrer le backend

Depuis la racine du projet :

```bash
python3 -m uvicorn backend.main:app --reload --host 127.0.0.1 --port 8000
```

### 5. Accéder à l'application

Ouvrir dans le navigateur :

http://127.0.0.1:8000

Le frontend et le backend sont servis par la même application FastAPI.

## Déploiement sur Render

L'application est déployée sur Render sous la forme d'un Web Service Python.

Configuration utilisée :

| Paramètre | Valeur |
|---|---|
| Service Type | Web Service |
| Runtime | Python 3 |
| Root Directory | Racine du dépôt |
| Build Command | `pip install -r backend/requirements.txt` |
| Start Command | `uvicorn backend.main:app --host 0.0.0.0 --port $PORT` |

### Variables d'environnement Render

Les variables suivantes peuvent être configurées dans les paramètres du service :

| Variable | Description |
|---|---|
| `ESIM_GO_API_KEY` | Clé API eSIM Go |
| `CATALOGUE_CACHE_TTL_SECONDS` | Durée du cache en secondes |
| `ESIM_GO_CURRENCY` | Devise facultative si elle doit être définie par configuration |
| `FRONTEND_ORIGINS` | Liste facultative des origines autorisées pour CORS |

La clé API est configurée côté serveur dans les variables d'environnement Render. Elle n'est pas exposée dans le frontend.

## Gestion du cache

Le backend utilise un cache en mémoire pour limiter les appels répétés à l'API eSIM Go.

La durée par défaut est de 1 800 secondes, soit 30 minutes.

Le cache est actualisé automatiquement à son expiration. Une actualisation peut également être demandée avec le paramètre `refresh=true` sur l'endpoint catalogue.

## Sécurité

Quelques principes sont appliqués dans le projet :

- La clé API eSIM Go est stockée côté backend.
- Les informations sensibles ne sont pas intégrées dans le JavaScript frontend.
- Le fichier `.env` ne doit jamais être publié sur GitHub.
- Les échanges avec l'application hébergée utilisent HTTPS.
- Le backend utilise une configuration CORS pour contrôler les origines autorisées.

## Limites fonctionnelles

Le projet permet de consulter et de comparer les informations disponibles dans le catalogue eSIM Go.

Cependant :
- Les prix affichés correspondent aux données fournisseur et ne constituent pas nécessairement un prix de vente final.
- Les informations absentes du catalogue ne sont pas inventées.
- La couverture réelle dépend des pays, des réseaux partenaires et des conditions du forfait.
- Une offre eSIM classique ne garantit pas une connexion Internet en pleine mer.
- Le projet ne confirme pas à lui seul la compatibilité d'un appareil ni l'activation d'un profil eSIM.

## Structure du projet

```text
mybestsim-SEO/
│
├── backend/
│   ├── main.py
│   ├── requirements.txt
│   └── .env.example
│
├── frontend/
│   ├── index.html
│   ├── script.js
│   └── style.css
│
├── .gitignore
└── README.md
```

## Auteur

**Oussama Berhili**

Projet de développement web et d'intégration d'API autour du catalogue eSIM et de la recommandation de forfaits de voyage.

- GitHub : https://github.com/911-hex
- Application : https://mybestsim-seo.onrender.com
