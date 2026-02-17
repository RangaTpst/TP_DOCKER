# Projet Docker - Architecture Multi-Services

Architecture conteneurisée complète avec reverse proxy Traefik et services web variés.

## 🚀 Démarrage rapide

```powershell
# Créer le réseau Docker
docker network create traefik

# Démarrer tous les services
docker compose up -d

# Arrêter tous les services
docker compose down

# Voir les logs
docker compose logs -f

# Redémarrer un service spécifique
docker compose restart [nom-service]
```

## 🌐 URLs des services

### Services principaux (TP requis)

- **Traefik Dashboard** : http://traefik.localhost
- **Site 1 (Next.js)** : http://site1.localhost
- **Home Assistant** : http://ha.localhost

### Stack Jellyfin - Clone Netflix (BONUS +5 pts)

- **Jellyfin** : http://jellyfin.localhost - Serveur média principal (interface type Netflix)
- **Bazarr** : http://bazarr.localhost - Gestion automatique des sous-titres
- **Radarr** : http://radarr.localhost - Gestion et téléchargement automatique de films
- **Sonarr** : http://sonarr.localhost - Gestion et téléchargement automatique de séries TV
- **Lidarr** : http://lidarr.localhost - Gestion et téléchargement automatique de musique
- **Readarr** : http://readarr.localhost - Gestion et téléchargement automatique de livres/ebooks
- **Prowlarr** : http://prowlarr.localhost - Gestionnaire centralisé d'indexeurs torrent
- **qBittorrent** : http://qbittorrent.localhost - Client torrent (user: admin)

## 📋 Architecture

### Reverse Proxy - Traefik

- **Rôle** : Point d'entrée unique pour tous les services
- **Port exposé** : 80 (seul port exposé du projet)
- **Fonctionnement** : Route les requêtes HTTP selon le header `Host`
- **Configuration** :
  - Détection automatique des conteneurs Docker
  - Routing par labels Docker
  - Dashboard accessible pour monitoring

### Site 1 - Next.js

- **Type** : Application Next.js minimale "Hello World"
- **Build** : Dockerfile custom dans `site1/`
- **Persistance** : Aucune (application stateless)
- **Accès** : http://site1.localhost via Traefik

### Site 2 - Home Assistant

- **Type** : Plateforme domotique open-source
- **Image** : `ghcr.io/home-assistant/home-assistant:stable`
- **Persistance** : Volume `./config:/config` pour sauvegarder la configuration
- **Accès** : http://ha.localhost via Traefik
- **Configuration** : 
  - Créer un utilisateur lors du premier accès
  - Configuration persistante même après redémarrage

### Site 3 - Stack Jellyfin (Bonus exceptionnel)

#### 🎬 Qu'est-ce que c'est ?

Une stack complète de gestion de médias personnels, équivalent d'un "Netflix maison". Permet de :
- Gérer une bibliothèque multimédia (films, séries, musique, livres)
- Automatiser le téléchargement de contenu
- Diffuser le contenu sur n'importe quel appareil via une interface web

#### 🔧 Comment ça fonctionne ?

1. **Jellyfin** : Interface principale de streaming (comme Netflix)
2. **Radarr/Sonarr/Lidarr/Readarr** : Cherchent et planifient les téléchargements selon vos besoins
3. **Prowlarr** : Centralise la gestion des sites de torrents
4. **qBittorrent** : Télécharge les fichiers
5. **Bazarr** : Télécharge automatiquement les sous-titres

#### 💾 Ce qu'il stocke

```
jellyfin-data/
├── config/           # Configuration Jellyfin
├── cache/            # Cache de Jellyfin
├── media/            # Bibliothèque multimédia
│   ├── movies/       # Films (partagé avec Radarr)
│   ├── tv/           # Séries TV (partagé avec Sonarr)
│   ├── music/        # Musique (partagé avec Lidarr)
│   └── books/        # Livres (partagé avec Readarr)
├── downloads/        # Téléchargements qBittorrent (partagé avec tous les *arr)
├── sonarr/           # Configuration Sonarr
├── radarr/           # Configuration Radarr
├── lidarr/           # Configuration Lidarr
├── readarr/          # Configuration Readarr
├── bazarr/           # Configuration Bazarr
├── prowlarr/         # Configuration Prowlarr
└── qbittorrent/      # Configuration qBittorrent
```

**Tous les volumes sont persistants** : si vous supprimez les conteneurs et relancez `docker compose up`, toutes les configurations et médias sont conservés.

## 🏗️ Structure du projet

```
projet-docker/
├── README.md                    # Ce fichier
├── docker-compose.yml           # Orchestration complète de tous les services
├── site1/                       # Application Next.js
│   ├── Dockerfile
│   ├── package.json
│   ├── next.config.js
│   └── pages/
│       └── index.js
├── config/                      # Configuration Home Assistant
│   ├── configuration.yaml
│   └── (autres fichiers HA)
└── jellyfin-data/               # Données de la stack Jellyfin
    ├── config/
    ├── cache/
    ├── media/
    ├── downloads/
    └── (configs des services)
```

## 🔌 Réseaux Docker

### Réseau `traefik` (bridge)

- **Usage** : Réseau unique pour tous les services
- **Avantages** :
  - Communication inter-conteneurs par nom (`http://jellyfin:8096`)
  - Isolation du réseau hôte
  - Découverte automatique par Traefik

```yaml
networks:
  traefik:
    driver: bridge
```

Tous les services sont connectés à ce réseau unique, ce qui permet :
- La communication entre services (ex: Radarr → qBittorrent)
- L'accès de Traefik à tous les services
- L'isolation de la stack

## 💾 Volumes

### Volumes persistants utilisés

| Service | Volume | Usage |
|---------|--------|-------|
| Home Assistant | `./config:/config` | Configuration complète HA |
| Jellyfin | `./jellyfin-data/config:/config` | Configuration Jellyfin |
| Jellyfin | `./jellyfin-data/cache:/cache` | Cache Jellyfin |
| Jellyfin | `./jellyfin-data/media:/media` | Bibliothèque multimédia |
| Sonarr | `./jellyfin-data/sonarr:/config` | Configuration Sonarr |
| Sonarr | `./jellyfin-data/media/tv:/tv` | Séries TV |
| Sonarr | `./jellyfin-data/downloads:/downloads` | Téléchargements |
| Radarr | `./jellyfin-data/radarr:/config` | Configuration Radarr |
| Radarr | `./jellyfin-data/media/movies:/movies` | Films |
| Radarr | `./jellyfin-data/downloads:/downloads` | Téléchargements |
| Lidarr | `./jellyfin-data/lidarr:/config` | Configuration Lidarr |
| Lidarr | `./jellyfin-data/media/music:/music` | Musique |
| Lidarr | `./jellyfin-data/downloads:/downloads` | Téléchargements |
| Readarr | `./jellyfin-data/readarr:/config` | Configuration Readarr |
| Readarr | `./jellyfin-data/media/books:/books` | Livres |
| Readarr | `./jellyfin-data/downloads:/downloads` | Téléchargements |
| Bazarr | `./jellyfin-data/bazarr:/config` | Configuration Bazarr |
| Bazarr | `./jellyfin-data/media/movies:/movies` | Films (sous-titres) |
| Bazarr | `./jellyfin-data/media/tv:/tv` | Séries (sous-titres) |
| Prowlarr | `./jellyfin-data/prowlarr:/config` | Configuration Prowlarr |
| qBittorrent | `./jellyfin-data/qbittorrent:/config` | Configuration qBittorrent |
| qBittorrent | `./jellyfin-data/downloads:/downloads` | Téléchargements |

### Partage de volumes

Le dossier `./jellyfin-data/downloads` est partagé entre qBittorrent et tous les services *arr, permettant :
1. qBittorrent télécharge les fichiers
2. Radarr/Sonarr/Lidarr/Readarr déplacent les fichiers vers les dossiers médias appropriés
3. Jellyfin accède aux médias pour le streaming

## 🔒 Sécurité & Bonnes pratiques

### Aucun port exposé (sauf Traefik)

Tous les services sont accessibles uniquement via Traefik sur le port 80. Aucun service n'expose de port directement :

```yaml
# ❌ MAUVAIS
ports:
  - "8096:8096"

# ✅ BON
labels:
  - "traefik.enable=true"
  - "traefik.http.routers.jellyfin.rule=Host(`jellyfin.localhost`)"
  - "traefik.http.services.jellyfin.loadbalancer.server.port=8096"
```

### Isolation réseau

- Pas de `network_mode: host`
- Tous les services sur un réseau bridge dédié
- Communication inter-conteneurs par nom de service

### Persistance des données

- Tous les services critiques ont des volumes persistants
- Redémarrage sans perte de données
- Configuration survit à `docker compose down`

## 🎯 Validation du projet

### Checklist technique

- ✅ `docker compose up` démarre tous les services sans erreur
- ✅ Traefik route correctement tous les services
- ✅ Aucun service (sauf Traefik) n'expose de port directement
- ✅ Home Assistant conserve sa config après redémarrage
- ✅ Site1 Next.js accessible et fonctionnel
- ✅ Stack Jellyfin complète (8 services) interconnectés
- ✅ Volumes correctement configurés et partagés
- ✅ Réseau Docker unique et cohérent

### Test de persistance

```powershell
# Arrêter tous les services
docker compose down

# Les données sont conservées dans les volumes

# Redémarrer
docker compose up -d

# Tout revient exactement à l'état précédent
```

## 🛠️ Configuration initiale

### 1. Home Assistant

1. Accéder à http://ha.localhost
2. Créer un compte utilisateur
3. Configuration persistante dans `./config/`

### 2. qBittorrent

1. Accéder à http://qbittorrent.localhost
2. Username : `admin`
3. Password : Voir les logs au premier démarrage
```powershell
docker logs qbittorrent | Select-String "password"
```
4. Changer le mot de passe dans Settings
5. Configurer les catégories de téléchargement

### 3. Prowlarr

1. Accéder à http://prowlarr.localhost
2. Ajouter les applications :
   - Sonarr : `http://sonarr:8989`
   - Radarr : `http://radarr:7878`
   - Lidarr : `http://lidarr:8686`
   - Readarr : `http://readarr:8787`
3. Ajouter des indexeurs
4. Les indexeurs seront synchronisés automatiquement

### 4. Jellyfin

1. Accéder à http://jellyfin.localhost
2. Configuration initiale
3. Ajouter les bibliothèques :
   - Films : `/media/movies`
   - Séries : `/media/tv`
   - Musique : `/media/music`
   - Livres : `/media/books`

## 📊 Services & Ports internes

| Service | Port interne | URL Traefik |
|---------|--------------|-------------|
| Traefik | - | http://traefik.localhost |
| Site1 | 3000 | http://site1.localhost |
| Home Assistant | 8123 | http://ha.localhost |
| Jellyfin | 8096 | http://jellyfin.localhost |
| Sonarr | 8989 | http://sonarr.localhost |
| Radarr | 7878 | http://radarr.localhost |
| Lidarr | 8686 | http://lidarr.localhost |
| Readarr | 8787 | http://readarr.localhost |
| Bazarr | 6767 | http://bazarr.localhost |
| Prowlarr | 9696 | http://prowlarr.localhost |
| qBittorrent | 8080 | http://qbittorrent.localhost |

## 📝 Notes techniques

### Communication inter-conteneurs

Les services communiquent entre eux par leur nom de conteneur :
```
radarr → http://qbittorrent:8080
sonarr → http://qbittorrent:8080
prowlarr → http://radarr:7878
```

### Détection automatique Traefik

Traefik détecte automatiquement les conteneurs via les labels :
```yaml
labels:
  - "traefik.enable=true"
  - "traefik.http.routers.[nom].rule=Host(`[nom].localhost`)"
  - "traefik.http.services.[nom].loadbalancer.server.port=[port]"
```

## 🔧 Dépannage

### Les services ne démarrent pas
```powershell
# Vérifier les logs
docker compose logs -f

# Vérifier l'état
docker compose ps
```

### Traefik ne route pas correctement
```powershell
# Vérifier le réseau
docker network inspect traefik

# Vérifier les labels
docker inspect [nom-conteneur]
```

### Port 80 déjà utilisé
```powershell
# Identifier le processus
netstat -ano | findstr :80

# Arrêter le service conflictuel
docker stop [conteneur-en-conflit]
```

## 🚀 Auteur

Projet réalisé dans le cadre du TP Docker & Architecture de services - MyDigitalSchool

---

**"Si je supprime tout et que je fais docker compose up, tout doit revenir."** ✅
