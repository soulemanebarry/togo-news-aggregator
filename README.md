# 🇹🇬 Togo News Aggregator

Plateforme d'agrégation automatique d'actualités togolaises. Synchronisation multi-sources RSS vers WordPress avec catégorisation intelligente.

## 📋 Description

TNA centralise les actualités du Togo depuis plusieurs sources (TogoFirst, République Togolaise, IciLomé) en un seul point d'accès. Le système parse automatiquement les flux RSS, catégorise les articles et les publie sur WordPress.

**Stack technique :**
- Frontend : WordPress 6.5+ (Thème Astra)
- Backend : Python 3.10+ (feedparser, mysql-connector)
- Database : MySQL 8.0
- Infrastructure : Docker Compose

## 🚀 Installation locale

### Prérequis
- Docker & Docker Compose
- Python 3.10+
- Git

### Démarrage rapide
```bash
# Cloner le projet
git clone https://github.com/votre-username/togo-news-aggregator.git
cd togo-news-aggregator

# Lancer l'infrastructure
docker-compose up -d

# Attendre 30s, puis accéder à :
# WordPress : http://localhost:8082
# Adminer : http://localhost:8083
```

### Configuration WordPress

1. Installer WordPress (langue française)
2. Activer le thème Astra
3. Activer le plugin TNA Core
4. Configurer les permaliens : **Titre de la publication**

### Configuration Python
```bash
cd python
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
# Éditer .env avec vos paramètres
```

## 📦 Architecture
```
togo-news-aggregator/
├── docker/                    # Volumes Docker (git-ignored)
│   ├── mysql/                # Base de données
│   └── wordpress/            # Installation WP
├── docker-compose.yml        # Config infrastructure
├── python/                   # Scripts synchronisation
│   ├── config.py            # Configuration
│   ├── rss_connector.py     # Parser RSS
│   ├── db_wordpress.py      # Connecteur MySQL
│   ├── categorizer.py       # Catégorisation auto
│   └── main.py              # Point d'entrée
├── scripts/                  # Scripts utilitaires
│   └── sync.sh              # Wrapper CRON
└── docs/                     # Documentation
```

## 🎯 Statut

**Version actuelle :** 0.0.1-init  
**Phase :** Développement MVP (Jour 1/3)

### Checklist MVP
- [x] Infrastructure Docker
- [ ] Plugin WordPress TNA Core
- [ ] Connecteur Python RSS
- [ ] Catégorisation automatique
- [ ] Interface admin monitoring
- [ ] Frontend Astra customisé
- [ ] CRON synchronisation
- [ ] Tests & optimisation

## 📝 License

MIT License - Voir [LICENSE](LICENSE)

## 👤 Auteur

**Soulemane Barry** - DevOps & Chief Digital Officer
