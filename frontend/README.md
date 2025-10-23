# Frontend React - Voiture Shop

## Vue d'ensemble

Application React frontend pour la gestion de voitures, intégrée avec le backend Spring Boot.

## Structure du projet

```
frontend/
├── public/
│   └── index.html          # Page HTML principale avec Bootstrap
├── src/
│   ├── Components/
│   │   ├── NavigationBar.js    # Barre de navigation
│   │   ├── Bienvenue.js       # Page d'accueil
│   │   ├── Footer.js          # Pied de page
│   │   ├── Voiture.js         # Formulaire d'ajout de voiture
│   │   └── VoitureListe.js    # Liste des voitures
│   ├── App.js              # Composant principal avec routage
│   ├── App.css             # Styles de l'application
│   ├── index.js            # Point d'entrée de l'application
│   └── index.css           # Styles globaux
├── package.json            # Dépendances et scripts
└── README.md              # Documentation
```

## Dépendances

### Principales
- **React 18.2.0** - Framework JavaScript
- **React Bootstrap 2.7.2** - Composants UI Bootstrap
- **React Router DOM 6.8.1** - Routage côté client
- **FontAwesome** - Icônes

### Installation
```bash
npm install
```

## Composants

### 1. NavigationBar
- Barre de navigation sombre avec logo
- Liens vers "Ajouter une voiture" et "Liste des Voitures"
- Utilise React Router pour la navigation

### 2. Bienvenue
- Page d'accueil avec message de bienvenue
- Jumbotron sombre avec citation
- Affichage du nom "Master MIOLA"

### 3. Voiture
- Formulaire d'ajout de voiture
- Champs : Marque, Modèle, Couleur, Immatricule, Année, Prix
- Validation des champs requis
- Icônes FontAwesome (ajout et sauvegarde)

### 4. VoitureListe
- Tableau pour afficher les voitures
- Style sombre avec bordures
- Message "Aucune Voiture n'est disponible" par défaut
- Icône FontAwesome (liste)

### 5. Footer
- Pied de page fixe en bas
- Copyright dynamique avec années
- Style sombre cohérent

## Routage

L'application utilise React Router pour la navigation :

- **`/`** - Page d'accueil (Bienvenue)
- **`/add`** - Formulaire d'ajout de voiture
- **`/list`** - Liste des voitures

## Styles

### Thème sombre
- **Couleur de fond** : `#272B30`
- **Composants** : Fond sombre avec texte blanc
- **Bootstrap** : Variante sombre pour les tableaux

### Responsive
- Utilisation de la grille Bootstrap
- Colonnes adaptatives
- Design mobile-friendly

## Fonctionnalités

### Navigation
- ✅ Barre de navigation avec logo
- ✅ Liens de navigation fonctionnels
- ✅ Routage entre les pages

### Formulaire
- ✅ Champs de saisie pour toutes les propriétés
- ✅ Validation des champs requis
- ✅ Gestion d'état avec React
- ✅ Soumission du formulaire

### Interface
- ✅ Design sombre moderne
- ✅ Icônes FontAwesome
- ✅ Composants Bootstrap
- ✅ Responsive design

## Démarrage

### Prérequis
- Node.js (version 14 ou supérieure)
- npm ou yarn

### Installation
```bash
# Installer les dépendances
npm install

# Démarrer l'application
npm start
```

L'application sera accessible sur http://localhost:3000

### Scripts disponibles
```bash
npm start          # Démarrer en mode développement
npm run build      # Construire pour la production
npm test           # Exécuter les tests
npm run eject      # Éjecter la configuration (irréversible)
```

## Intégration avec le Backend

### Configuration API
Pour connecter avec le backend Spring Boot :

1. **URL de base** : `http://localhost:8080`
2. **Endpoints** :
   - `GET /api/voitures` - Récupérer toutes les voitures
   - `POST /api/voitures` - Créer une nouvelle voiture
   - `PUT /api/voitures/{id}` - Mettre à jour une voiture
   - `DELETE /api/voitures/{id}` - Supprimer une voiture

### Authentification
- Utilisation de l'authentification HTTP Basic
- Headers d'autorisation requis
- Gestion des erreurs 401/403

## Développement

### Structure des composants
Chaque composant suit la structure :
```javascript
import React, { Component } from 'react';
import { /* Bootstrap components */ } from 'react-bootstrap';

class MonComposant extends Component {
  constructor(props) {
    super(props);
    this.state = {
      // État du composant
    };
  }

  render() {
    return (
      // JSX du composant
    );
  }
}

export default MonComposant;
```

### Bonnes pratiques
- Utilisation de composants de classe
- Gestion d'état avec `this.state`
- Binding des méthodes dans le constructeur
- Validation des props et état

## Déploiement

### Build de production
```bash
npm run build
```

### Serveur de production
```bash
# Installer un serveur statique
npm install -g serve

# Servir les fichiers build
serve -s build
```

## Personnalisation

### Couleurs
Modifier les couleurs dans :
- `public/index.html` - Couleur de fond globale
- Composants - Classes Bootstrap et styles inline

### Icônes
Ajouter de nouvelles icônes FontAwesome :
```javascript
import { faNouvelleIcone } from '@fortawesome/free-solid-svg-icons';
```

### Composants
Créer de nouveaux composants dans `src/Components/`
et les importer dans `App.js`

## Résumé

L'application React frontend offre :
- ✅ Interface utilisateur moderne et responsive
- ✅ Navigation fluide entre les pages
- ✅ Formulaire d'ajout de voiture complet
- ✅ Liste des voitures avec tableau
- ✅ Design sombre cohérent
- ✅ Intégration prête pour le backend Spring Boot
- ✅ Icônes et composants Bootstrap
- ✅ Routage côté client
