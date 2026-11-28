# AutoLoc

> Plateforme de location de voitures : un site client pour réserver et un back-office pour gérer l'agence

![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.2-6DB33F?style=flat&logo=springboot&logoColor=white)
![Java](https://img.shields.io/badge/Java-17-007396?style=flat&logo=openjdk&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?style=flat&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-7-646CFF?style=flat&logo=vite&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.4-4479A1?style=flat&logo=mysql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/CI%2FCD-GitHub%20Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Render](https://img.shields.io/badge/Deploy-Render-46E3B7?style=flat&logo=render&logoColor=black)
![TiDB](https://img.shields.io/badge/DB%20cloud-TiDB-DC150B?style=flat&logo=tidb&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-monitoring-E6522C?style=flat&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-dashboards-F46800?style=flat&logo=grafana&logoColor=white)
![Tests](https://img.shields.io/badge/Tests-31%20passed%20%E2%9C%93-brightgreen?style=flat)

---

## Présentation

**AutoLoc** est une application web de location de voitures (projet ECE Msc IA). Une seule application
Spring Boot sert deux interfaces séparées :

| Interface | URL | Public |
|---|---|---|
| **Site client** | `/client/` | Les clients : choisir des dates, réserver, gérer leurs réservations |
| **Back-office** | `/admin/` | L'agence : tableau de bord, réservations, contrats, véhicules, clients |
| **API REST** | `/api/**` | Les deux interfaces (HTTP Basic) |

### Site en ligne

| Interface | Lien |
|---|---|
| Site client | https://autoloc-latest.onrender.com/client/ |
| Back-office | https://autoloc-latest.onrender.com/admin/ |

> Hébergé sur Render (offre gratuite) : le premier chargement après une pause peut prendre environ une minute.
> Les identifiants sont ceux de la section [Comptes de démonstration](#comptes-de-démonstration-local) ; les mots de passe en ligne sont définis côté hébergeur et ne figurent pas dans le dépôt.

### Fonctionnalités

**Site client**
- Inscription et connexion (compte par email)
- Calendrier à deux mois : chaque jour est coloré selon le nombre de voitures libres (large choix, peu de véhicules, complet)
- Catalogue filtrable par catégorie, avec disponibilité et prix total pour la période choisie
- Réservation en ligne, modification des dates et annulation tant que la location n'a pas commencé
- Chaque client ne voit que ses propres réservations

**Back-office**
- Tableau de bord : parc, réservations en attente et confirmées, revenus encaissés
- Confirmer ou refuser les réservations en attente
- Contrats et paiements (acomptes, solde)
- Gestion des véhicules et des clients

**Technique**
- Sécurité HTTP Basic sans état, rôles `ADMIN` / `USER` (personnel) et `CLIENT`
- Données de démonstration réalistes chargées au premier démarrage
- Monitoring Prometheus + Grafana, CI/CD GitHub Actions, déploiement Render + TiDB Cloud

---

## Stack technique

| Couche | Technologie |
|--------|-------------|
| Backend | Spring Boot 4.2, Java 17, Spring Security, Spring Data JPA |
| Base de données | MySQL 8.4 (local), TiDB Cloud (en ligne), H2 (tests) |
| Frontend | React 19 + Vite 7 (deux applications : `client` et `admin`) |
| Conteneurs | Docker multi-étapes + Docker Compose |
| Monitoring | Actuator, Prometheus, Grafana |
| CI/CD | GitHub Actions, image publiée sur GHCR |
| Hébergement | Render (service web) + TiDB Cloud (base) |

---

## Structure du projet

```
AutoLoc/
├── src/main/java/autoloc/
│   ├── config/          ← SecurityConfig, DemoDataRunner (jeu de données)
│   ├── domain/          ← entités JPA (Vehicule, Client, Reservation, Contrat…)
│   ├── repository/      ← Spring Data
│   └── web/             ← contrôleurs REST et DTO
├── frontend/
│   ├── client/          ← site client (React + Vite)
│   └── admin/           ← back-office (React + Vite)
├── monitoring/          ← Prometheus et Grafana
├── docs/                ← notes de sécurité, captures d'écran
├── .github/workflows/   ← CI client, CI admin, CI backend, CD
├── Dockerfile           ← build des deux frontends + API
└── docker-compose.yml   ← MySQL, API, Prometheus, Grafana
```

---

## Captures d'écran

### Site client

#### Page d'accueil
![Accueil](docs/screenshots/01_client_accueil.png)

#### Calendrier de disponibilité
![Calendrier](docs/screenshots/02_client_calendrier.png)

#### Catalogue pour la période choisie
![Catalogue](docs/screenshots/03_client_catalogue.png)

#### Connexion
![Connexion client](docs/screenshots/04_client_connexion.png)

#### Mes réservations
![Mes réservations](docs/screenshots/05_client_mes_reservations.png)

### Back-office

#### Connexion
![Connexion admin](docs/screenshots/06_admin_connexion.png)

#### Tableau de bord
![Tableau de bord](docs/screenshots/07_admin_dashboard.png)

#### Réservations
![Réservations](docs/screenshots/08_admin_reservations.png)

#### Contrats et paiements
![Contrats](docs/screenshots/09_admin_contrats.png)

#### Véhicules
![Véhicules](docs/screenshots/10_admin_vehicules.png)

#### Clients
![Clients](docs/screenshots/11_admin_clients.png)

---

## Installation en local

### Prérequis

- **JDK 17+** (le Maven Wrapper `mvnw` est fourni, Maven n'est pas à installer)
- **Node.js 22+** et npm
- **Docker Desktop** (pour MySQL, ou pour tout lancer d'un coup)

Cloner le dépôt :

```bash
git clone https://github.com/medhajita/AutoLoc.git
cd AutoLoc
```

### Option A : tout lancer avec Docker Compose (le plus simple)

Démarre MySQL, l'API avec les deux sites, Prometheus et Grafana. Les mots de passe sont fournis
par variables d'environnement et ne sont jamais stockés dans le dépôt.

```powershell
$env:MYSQL_ROOT_PASSWORD = '<mot-de-passe-local>'
$env:GRAFANA_ADMIN_PASSWORD = '<mot-de-passe-local>'
docker compose up --build -d
```

Sous Linux / macOS :

```bash
export MYSQL_ROOT_PASSWORD='<mot-de-passe-local>'
export GRAFANA_ADMIN_PASSWORD='<mot-de-passe-local>'
docker compose up --build -d
```

| Service | Adresse |
|---|---|
| Site client | http://localhost:8080/client/ |
| Back-office | http://localhost:8080/admin/ |
| Santé de l'API | http://localhost:8080/actuator/health |
| Métriques | http://localhost:8080/actuator/prometheus |
| Prometheus | http://localhost:9090/targets |
| Grafana | http://localhost:3001 |
| MySQL (hôte) | `127.0.0.1:3307` |

Les ports se changent avec `API_PORT`, `PROMETHEUS_PORT`, `GRAFANA_PORT` et `MYSQL_PORT`.
Arrêt : `docker compose down` (ajouter `-v` pour supprimer aussi les données).

### Option B : mode développement (rechargement à chaud)

1. **Base de données** : démarrer uniquement MySQL.

```powershell
$env:MYSQL_ROOT_PASSWORD = '<mot-de-passe-local>'
docker compose up -d mysql
```

2. **API** (port 8080) : au premier démarrage, la base vide est remplie automatiquement.

```powershell
$env:SPRING_DATASOURCE_URL = 'jdbc:mysql://localhost:3307/autoloc_db?createDatabaseIfNotExist=true'
$env:SPRING_DATASOURCE_PASSWORD = '<mot-de-passe-local>'
./mvnw spring-boot:run
```

3. **Site client** (port 5173) et **back-office** (port 5174), dans deux terminaux :

```bash
cd frontend/client && npm install && npm run dev
```

```bash
cd frontend/admin && npm install && npm run dev
```

Les deux applications redirigent `/api` vers `http://localhost:8080`.

### Tests

```bash
./mvnw test
```

> 31 tests, exécutés sur une base H2 en mémoire : aucune base MySQL n'est nécessaire.

### Réinitialiser les données de démonstration

Le jeu de données n'est chargé que si la base est vide. Pour repartir de zéro en local :

```bash
docker compose down -v
docker compose up --build -d
```

---

## Comptes de démonstration (local)

| Rôle | Identifiant | Mot de passe | Accès |
|------|-------------|--------------|-------|
| Administrateur | `admin` | `admin123` | `/admin/` et toute l'API (seul à pouvoir supprimer) |
| Client | `marie.dupont@autoloc.com` | `client123` | `/client/` |
| Client | `lucas.martin@autoloc.com` | `client123` | `/client/` |
| Client | `camille.bernard@autoloc.com` | `client123` | `/client/` |
| Client | `thomas.petit@autoloc.com` | `client123` | `/client/` |
| Client | `sarah.moreau@autoloc.com` | `client123` | `/client/` |
| Client | `karim.benali@autoloc.com` | `client123` | `/client/` |
| Client | `julie.lambert@autoloc.com` | `client123` | `/client/` |
| Client | `antoine.roux@autoloc.com` | `client123` | `/client/` |
| Client | `lea.garnier@autoloc.com` | `client123` | `/client/` |

Ces mots de passe sont les valeurs par défaut du développement local. En ligne, ils sont remplacés par
des variables d'environnement et ne sont pas dans le dépôt. Les clients peuvent aussi créer leur compte
depuis le site (« Créer un compte »).

### Données chargées au premier démarrage

- 1 agence, **10 véhicules** (citadines, berlines, SUV, utilitaire), dont 1 en maintenance
- **9 clients** avec leur compte
- **16 réservations** de tous statuts (confirmées, en attente, annulées, terminée), 3 contrats et leurs paiements
- Une période où toute la flotte est réservée, pour voir des jours « complet » dans le calendrier

---

## API

| Endpoint | Accès |
|---|---|
| `GET /api/public/ping` | Public |
| `GET /api/espace/vehicules`, `GET /api/espace/disponibilites` | Public (catalogue et calendrier) |
| `POST /api/espace/inscription` | Public |
| `/api/espace/**` (mes réservations) | Rôle `CLIENT` |
| `/api/vehicules`, `/api/clients`, `/api/reservations`, `/api/contrats`, `/api/dashboard` | Personnel (`USER` / `ADMIN`) |
| `DELETE /api/**`, `/api/admin/**` | `ADMIN` uniquement |

Détails et exemples `curl` : [docs/security-notes.md](docs/security-notes.md).

---

## CI/CD et déploiement en ligne

### GitHub Actions

- `ci-client.yml` / `ci-admin.yml` : build Vite de chaque interface (pull requests et pushs).
- `ci-backend.yml` : tests Maven et build de l'image Docker complète.
- `cd.yml` (à chaque push sur `main`) : tests, publication de l'image `ghcr.io/medhajita/autoloc`, puis appel du Deploy Hook Render.

### Hébergement : Render + TiDB Cloud

1. **TiDB Cloud** : une instance Starter (gratuite) fournit la base MySQL.
2. **Render** : un service web « Existing Image » avec `ghcr.io/medhajita/autoloc:latest` (l'image doit être publique).
3. **GitHub** : le secret `RENDER_DEPLOY_HOOK_URL` (Render > Settings > Deploy Hook) déclenche le redéploiement après chaque merge sur `main`.

Variables d'environnement du service Render :

| Variable | Rôle |
|---|---|
| `SPRING_DATASOURCE_URL` | `jdbc:mysql://<hôte>:4000/autoloc_db?sslMode=VERIFY_IDENTITY&createDatabaseIfNotExist=true` |
| `SPRING_DATASOURCE_USERNAME` / `SPRING_DATASOURCE_PASSWORD` | Identifiants de la base TiDB |
| `AUTOLOC_ADMIN_PASSWORD` | Mot de passe du compte `admin` |
| `AUTOLOC_DEMO_CLIENT_PASSWORD` | Mot de passe des 9 clients de démonstration |
| `JAVA_TOOL_OPTIONS` | `-Xmx350m` (l'offre gratuite a 512 Mo de mémoire) |

---

## Monitoring

Le profil Docker Compose démarre aussi Prometheus et Grafana. L'API expose ses métriques sur
`/actuator/prometheus` ; Prometheus les collecte (http://localhost:9090/targets) et Grafana les affiche
(http://localhost:3001, identifiant `admin` et mot de passe `GRAFANA_ADMIN_PASSWORD`).
