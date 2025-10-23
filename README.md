# TP Ghatrif - Full Stack Docker Application

## 📋 Description du Projet

Application Full Stack avec Spring Boot, React, MariaDB, Prometheus et Grafana, entièrement containerisée avec Docker.

## 🏗️ Architecture

### Backend
- **Spring Boot** : API REST avec Spring Data JPA
- **MariaDB** : Base de données relationnelle
- **Spring Security** : Authentification HTTP Basic
- **Spring Actuator** : Monitoring et métriques
- **Swagger/OpenAPI** : Documentation API

### Frontend
- **React** : Interface utilisateur moderne
- **React Bootstrap** : Composants UI
- **Axios** : Client HTTP
- **React Router** : Navigation

### Monitoring
- **Prometheus** : Collecte de métriques
- **Grafana** : Visualisation des données
- **Node Exporter** : Métriques système

## 🚀 Technologies Utilisées

| Technologie | Version | Description |
|-------------|---------|-------------|
| Java | 17 | Langage de programmation |
| Spring Boot | 3.2.0 | Framework backend |
| React | 18 | Framework frontend |
| MariaDB | 10.11 | Base de données |
| Docker | Latest | Containerisation |
| Prometheus | Latest | Monitoring |
| Grafana | Latest | Visualisation |

## 📦 Structure du Projet

```
tp-ghatrif-fullstack-docker/
├── src/
│   ├── main/
│   │   ├── java/org/cours/
│   │   │   ├── modele/          # Entités JPA
│   │   │   ├── service/          # Services métier
│   │   │   ├── web/              # Controllers REST
│   │   │   └── config/           # Configuration
│   │   └── resources/
│   │       └── application.properties
│   └── test/                     # Tests unitaires
├── frontend/
│   ├── src/
│   │   ├── Components/           # Composants React
│   │   └── App.js               # Application principale
│   └── package.json
├── monitoring/
│   ├── prometheus.yml           # Configuration Prometheus
│   └── grafana/
│       ├── dashboards/          # Dashboards Grafana
│       └── datasources/          # Sources de données
├── docker-compose.yml           # Orchestration Docker
├── Dockerfile                   # Image Spring Boot
└── init.sql                     # Données initiales
```

## 🛠️ Installation et Démarrage

### Prérequis
- Docker et Docker Compose
- Git

### 1. Cloner le Repository
```bash
git clone https://github.com/ghatrif/tp-ghatrif-fullstack-docker.git
cd tp-ghatrif-fullstack-docker
```

### 2. Démarrer l'Application
```bash
# Démarrer tous les services
docker-compose up -d

# Voir les logs
docker-compose logs -f

# Arrêter les services
docker-compose down
```

### 3. Accès aux Services

| Service | URL | Description |
|---------|-----|-------------|
| **Application React** | http://localhost:3000 | Interface utilisateur |
| **API Spring Boot** | http://localhost:8081 | API REST |
| **Swagger UI** | http://localhost:8081/swagger-ui.html | Documentation API |
| **Prometheus** | http://localhost:9090 | Métriques |
| **Grafana** | http://localhost:3001 | Dashboards (admin/admin) |
| **MariaDB** | localhost:3306 | Base de données |

## 📊 Fonctionnalités

### Backend
- ✅ **CRUD Voitures** : Création, lecture, mise à jour, suppression
- ✅ **CRUD Propriétaires** : Gestion des propriétaires
- ✅ **Relations JPA** : OneToMany/ManyToOne
- ✅ **Authentification** : HTTP Basic (user/password, admin/admin)
- ✅ **API REST** : Endpoints Spring Data REST
- ✅ **Monitoring** : Actuator + Prometheus
- ✅ **Documentation** : Swagger/OpenAPI

### Frontend
- ✅ **Interface Moderne** : React Bootstrap
- ✅ **Navigation** : React Router
- ✅ **Gestion des Voitures** : Liste, ajout, modification, suppression
- ✅ **Édition en Lot** : Modification multiple
- ✅ **Authentification** : Intégration avec l'API
- ✅ **Responsive** : Design adaptatif

### Monitoring
- ✅ **Métriques Système** : CPU, Mémoire, Disque, Réseau
- ✅ **Métriques Application** : HTTP, JVM, Base de données
- ✅ **Dashboards** : Visualisation en temps réel
- ✅ **Alertes** : Surveillance des performances

## 🔧 Configuration

### Variables d'Environnement
```bash
# Base de données
MYSQL_ROOT_PASSWORD=root
MYSQL_DATABASE=springboot

# Grafana
GF_SECURITY_ADMIN_PASSWORD=admin
```

### Ports Utilisés
- **3000** : React App
- **3001** : Grafana
- **3306** : MariaDB
- **8081** : Spring Boot
- **9090** : Prometheus
- **9100** : Node Exporter

## 📈 Monitoring et Métriques

### Dashboards Grafana
1. **Main Application Dashboard** : Vue d'ensemble
2. **System Metrics Dashboard** : CPU, Mémoire, Disque
3. **Spring Boot Comprehensive** : Monitoring application
4. **Database Dashboard** : Base de données

### Métriques Disponibles
- **HTTP Requests** : Taux de requêtes, temps de réponse
- **JVM Memory** : Utilisation mémoire Java
- **Database Connections** : Pool de connexions
- **System Resources** : CPU, RAM, Disque
- **Application Health** : Santé de l'application

## 🧪 Tests

### Tests Backend
```bash
# Exécuter tous les tests
mvn test

# Tests spécifiques
mvn test -Dtest=VoitureControllerTest
```

### Tests Frontend
```bash
cd frontend
npm test
```

## 📝 API Documentation

### Endpoints Principaux
- `GET /api/voitures` : Liste des voitures
- `POST /api/voitures` : Créer une voiture
- `PUT /api/voitures/{id}` : Modifier une voiture
- `DELETE /api/voitures/{id}` : Supprimer une voiture
- `GET /actuator/health` : Santé de l'application
- `GET /actuator/prometheus` : Métriques Prometheus

### Authentification
```bash
# Exemple avec curl
curl -u user:password http://localhost:8081/api/voitures
```

## 🚀 Déploiement

### Production
```bash
# Build des images
docker-compose build

# Démarrage en production
docker-compose -f docker-compose.yml up -d
```

### Développement
```bash
# Mode développement avec logs
docker-compose up

# Reconstruction des images
docker-compose up --build
```

## 📚 Documentation Supplémentaire

- [Spring Boot Documentation](https://spring.io/projects/spring-boot)
- [React Documentation](https://reactjs.org/docs)
- [Docker Documentation](https://docs.docker.com/)
- [Prometheus Documentation](https://prometheus.io/docs/)
- [Grafana Documentation](https://grafana.com/docs/)

## 👥 Auteur

**Ghatrif** - Projet Full Stack Docker

## 📄 Licence

Ce projet est sous licence MIT. Voir le fichier `LICENSE` pour plus de détails.

## 🤝 Contribution

1. Fork le projet
2. Créer une branche feature (`git checkout -b feature/AmazingFeature`)
3. Commit les changements (`git commit -m 'Add some AmazingFeature'`)
4. Push vers la branche (`git push origin feature/AmazingFeature`)
5. Ouvrir une Pull Request

## 📞 Support

Pour toute question ou problème, ouvrir une issue sur GitHub.

---

**🎉 Merci d'utiliser cette application Full Stack Docker !**