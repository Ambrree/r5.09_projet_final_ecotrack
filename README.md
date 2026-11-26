# EcoTrack Analytics

Une organisation souhaite analyser des séries de mesures et conserver les résultats. Depuis une page React, l’utilisateur lance un calcul. L’API Node.js demande au service Python de calculer la moyenne et le maximum, puis enregistre le résultat dans PostgreSQL. La page affiche le résultat et l’historique.

```mermaid
flowchart TD
    F["Frontend React"] -->|"Requête depuis le navigateur"| A["API Node.js"]
    A -->|"Nombres"| W["Worker Python"]
    W -->|"Moyenne et maximum"| A
    A -->|"Sauvegarde et historique"| D["PostgreSQL"]
    A -->|"Résultat et historique"| F
```

Le JavaScript React s’exécute dans le navigateur. Le conteneur frontend sert les fichiers de la page. Le navigateur appelle localhost:5000 ; dans Docker, l’API contacte worker et db par leur nom de service.

## Votre mission

### 1. Identifier les services

| Dossier ou service | Technologie | Commande de lancement | Port |
|---|---|---|---|
| frontend | React et serveur Node.js | npm run build puis npm start | 3000 |
| api | Node.js Express | npm start | 5000 |
| worker | Python Flask | python app.py | 8000 |
| db | Image postgres:15-alpine | À configurer dans Compose | 5432 interne |


### 2. Tester Python avec un venv

Windows PowerShell :

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Linux ou macOS :

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Puis :

```bash
python -m pip install -r requirements.txt
python -c "import sys; print(sys.executable)"
python app.py
```

Le chemin Python doit contenir .venv. Ouvrir http://localhost:8000/health : résultat attendu {"status":"ok"}.


### 3. Créer les images

### 4. Configurer Compose

### 5. Ajouter le secret

### 6. Lancer et vérifier

À la racine, après création des fichiers Docker :

```bash
docker compose config -q
docker compose up -d --build
docker compose ps -a
```

Ouvrir http://localhost:3000 pour l’interface et http://localhost:5000/status pour vérifier les trois services backend.


Si nécessaire :

```bash
docker compose logs api
docker compose logs worker
docker compose logs db
docker compose logs frontend
```

### 7. Compléter le dépôt et remettre

Inclure le code fourni, les trois Dockerfiles, les .dockerignore, compose.yaml, requirements.txt, .gitignore et ce README complété.

Ajouter ici :

- Les noms du binôme et le groupe.
PAULHAC Ambre B2

- Vos commandes de lancement et d’arrêt.
```bash
Démarrage: docker compose up -d --build
Etat: docker compose ps -a
Logs: docker compose logs <nom_service>
Arrêt: docker compose down -v
```

- Vos preuves : commande ou action, résultat observé et explication.
```bash
http://localhost:8000/health renvoie {"status":"ok"}
Explication : Le microservice Python Flask s'exécute correctement dans son conteneur isolé et répond sur le port 8000
```
```bash
http://localhost:5000/status renvoie {"api":"ok","db":"ok","worker":"ok"}
Explication : L'API Node.js parvient à s'authentifier auprès de la base de données PostgreSQL via le réseau privé et à exécuter une requête SQL SELECT NOW()
```
```bash
http://localhost:3000 : nombre 10, 20, 30 dans le formualire renvoie moyenne 20 et le maximum 30 et la mesure est ajoutée à la liste d'historique en dessous
Explication : le Frontend React envoie la requête à l'API Node.js, l'API délègue le calcul au Worker Python, enregistre le résultat dans PostgreSQL, puis retourne la synthèse au navigateur
```
```bash
docker compose up -d --build renvoie  ✔ Image r509_projet_final_ecotrack-api            Built                                                                2.2s
 ✔ Image r509_projet_final_ecotrack-frontend       Built                                                                2.2s
 ✔ Image r509_projet_final_ecotrack-worker         Built                                                                2.2s
 ✔ Container r509_projet_final_ecotrack-worker-1   Running                                                              0.0s
 ✔ Container r509_projet_final_ecotrack-api-1      Running                                                              0.0s
 ✔ Container r509_projet_final_ecotrack-frontend-1 Running                                                              0.0s
 ✔ Container r509_projet_final_ecotrack-db-1       Healthy  

docker compose ps renvoie trypoint.s…"   frontend   28 minutes ago   Up 28 minutes             0.0.0.0:3000->3000/tcp, [::]:3000->3000/tcp
r509_projet_final_ecotrack-worker-1     sha256:295bd7032c1195e51d7eca3943dccfd3aecef912d65d60782b7472ea97be9e1d   "python app.py"          worker     28 minutes ago   Up 28 minutes             0.0.0.0:8000->8000/tcp, [::]:8000->8000/tcp
Explication : Docker Compose a construit les images, créé les deux réseaux virtuels et le volume, et démarré l'ensemble des conteneurs en respectant les dépendances de démarrage (depends_on et healthcheck)
```
- Les vérifications du calcul, de la persistance, des réseaux et du secret.
```bash
Santé du Worker Python : L'accès à http://localhost:8000/health renvoie immédiatement {"status":"ok"}, ce qui confirme que l'API Flask répond normalement.
```
```bash
Connexion API & Base de données : L'URL http://localhost:5000/status retourne un JSON validant la communication entre Node.js, le worker et PostgreSQL.
```
```bash
Interface Frontend React : La page http://localhost:3000 s'affiche correctement et permet d'envoyer une liste de nombres pour obtenir le calcul et l'historique.
```
```bash
Exclure db_password.txt, .env, .venv et node_modules. Après un nouveau clonage, un lecteur doit pouvoir recréer le secret et démarrer l’application.
```
```bash
Déposer le lien du dépôt GitLab dans le devoir Moodle avant l’échéance annoncée. Donner accès à l’enseignante.
```

### Endpoints fournis

| Service | Méthode et chemin | Rôle |
|---|---|---|
| worker | GET /health | Vérifier Python |
| worker | POST /analyze | Recevoir {"numbers":[10,20,30]} et calculer |
| api | GET /health | Vérifier le processus Node.js |
| api | GET /status | Vérifier PostgreSQL et worker |
| api | POST /analyze | Calculer via Python et enregistrer |
| api | GET /history | Lire les 50 derniers résultats |
