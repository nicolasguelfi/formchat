# Sprint 1 - MVP Chatbot Basique (Semaines 1-2)

## 🎯 Objectif du Sprint
Créer un chatbot fonctionnel avec un formulaire simple de 5 champs, déployé et testable par les utilisateurs finaux.

## 📋 Backlog Sprint 1

### **Épique 1 : Setup Environnement**
- [ ] **US-001** : Configuration de l'environnement de développement
  - **Critères d'acceptation** :
    - [ ] `uv` configuré avec environnement virtuel
    - [ ] Docker fonctionnel pour Railway
    - [ ] Repository Git configuré
    - [ ] Variables d'environnement configurées
  - **Effort** : 2 points

### **Épique 2 : Backend Minimal**
- [ ] **US-002** : Agent LangGraph basique
  - **Critères d'acceptation** :
    - [ ] 1 agent LangGraph simple qui gère la conversation
    - [ ] API FastAPI avec endpoint `/chat`
    - [ ] Connexion à PostgreSQL pour stocker les réponses
    - [ ] Validation Pydantic basique
  - **Effort** : 8 points

- [ ] **US-003** : JSON Schema parser basique
  - **Critères d'acceptation** :
    - [ ] Support des types : string, email, integer, boolean
    - [ ] Génération de modèles Pydantic dynamiques
    - [ ] Validation des champs obligatoires
  - **Effort** : 5 points

### **Épique 3 : Frontend LobeChat**
- [ ] **US-004** : Interface LobeChat basique
  - **Critères d'acceptation** :
    - [ ] LobeChat configuré et fonctionnel
    - [ ] Plugin FormChat basique qui communique avec le backend
    - [ ] Interface de chat simple et responsive
    - [ ] Affichage des messages utilisateur et bot
  - **Effort** : 8 points

### **Épique 4 : Formulaire Test**
- [ ] **US-005** : Formulaire d'inscription utilisateur
  - **Critères d'acceptation** :
    - [ ] Formulaire avec 5 champs : nom, email, âge, ville, intérêts
    - [ ] Validation en temps réel
    - [ ] Sauvegarde des données en base
    - [ ] Message de confirmation à la fin
  - **Effort** : 5 points

### **Épique 5 : Déploiement**
- [ ] **US-006** : Déploiement Railway
  - **Critères d'acceptation** :
    - [ ] Application déployée sur Railway
    - [ ] URL publique accessible : `https://formchat-v1.railway.app`
    - [ ] Base de données PostgreSQL en production
    - [ ] Variables d'environnement configurées
  - **Effort** : 3 points

## 📊 Estimation et Planning

### **Répartition des Tâches**
| Jour | Tâches | Objectif |
|------|--------|----------|
| **Jour 1** | US-001: Setup environnement | Environnement prêt |
| **Jour 2** | US-002: Agent LangGraph | Backend fonctionnel |
| **Jour 3** | US-003: JSON Schema parser | Validation dynamique |
| **Jour 4** | US-004: Interface LobeChat | Frontend connecté |
| **Jour 5** | US-005: Formulaire test | Formulaire complet |
| **Jour 6** | US-006: Déploiement | Version en ligne |
| **Jour 7** | Tests et corrections | Version stable |
| **Jour 8** | Tests utilisateurs | Validation MVP |

### **Effort Total**
- **Total Points** : 31 points
- **Capacité** : 4 points/jour × 8 jours = 32 points
- **Buffer** : 1 point (3% de marge)

## 🧪 Tests Utilisateurs Sprint 1

### **Recrutement**
- **Cible** : 5-10 utilisateurs
- **Profil** : Famille, amis, collègues
- **Critères** : Expérience variée avec les formulaires

### **Scénario de Test**
1. **Accueil** (5 min)
   - Présentation du projet
   - Objectif : tester un nouveau type de formulaire

2. **Test Guidé** (15 min)
   - Remplir le formulaire d'inscription
   - Observer les réactions et difficultés
   - Noter les points de friction

3. **Test Libre** (10 min)
   - Exploration autonome
   - Test des limites du système

4. **Feedback** (10 min)
   - Questionnaire de satisfaction
   - Suggestions d'amélioration

### **Métriques de Succès**
- **Taux de completion** : > 80%
- **Temps de completion** : < 5 minutes
- **Satisfaction** : > 7/10
- **Erreurs** : < 2 erreurs par utilisateur

## 📝 Formulaire Test - Inscription Utilisateur

### **JSON Schema**
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "title": "Inscription Utilisateur",
  "description": "Formulaire d'inscription simple pour tester le chatbot",
  "properties": {
    "nom": {
      "type": "string",
      "title": "Nom complet",
      "description": "Votre nom et prénom",
      "minLength": 2,
      "maxLength": 100
    },
    "email": {
      "type": "string",
      "format": "email",
      "title": "Adresse email",
      "description": "Votre adresse email principale"
    },
    "age": {
      "type": "integer",
      "title": "Âge",
      "description": "Votre âge en années",
      "minimum": 18,
      "maximum": 120
    },
    "ville": {
      "type": "string",
      "title": "Ville",
      "description": "Votre ville de résidence",
      "minLength": 2,
      "maxLength": 50
    },
    "interets": {
      "type": "string",
      "title": "Centres d'intérêt",
      "description": "Décrivez vos centres d'intérêt principaux",
      "minLength": 10,
      "maxLength": 500
    }
  },
  "required": ["nom", "email", "age", "ville", "interets"],
  "x-persona": {
    "name": "Marie",
    "title": "Assistante d'Inscription",
    "description": "Je vais vous aider à vous inscrire étape par étape",
    "tone": "friendly_professional",
    "language": "fr"
  }
}
```

### **Messages de l'Assistant**
```json
{
  "greeting": "Bonjour ! Je suis Marie, votre assistante d'inscription. Je vais vous accompagner pour remplir ce formulaire simple étape par étape. Commençons par votre nom complet.",
  "field_prompts": {
    "nom": "Parfait ! Maintenant, pouvez-vous me donner votre adresse email ?",
    "email": "Excellent ! Quel est votre âge ?",
    "age": "Merci ! Dans quelle ville résidez-vous ?",
    "ville": "Parfait ! Pour finir, pouvez-vous me décrire vos principaux centres d'intérêt ?",
    "interets": "Merci beaucoup ! Votre inscription est maintenant complète. Toutes vos informations ont été enregistrées avec succès."
  },
  "validation_errors": {
    "nom": "Le nom doit contenir au moins 2 caractères.",
    "email": "Veuillez entrer une adresse email valide.",
    "age": "L'âge doit être entre 18 et 120 ans.",
    "ville": "Le nom de la ville doit contenir au moins 2 caractères.",
    "interets": "Veuillez décrire vos centres d'intérêt en au moins 10 caractères."
  },
  "success": "🎉 Félicitations ! Votre inscription est terminée. Merci d'avoir testé notre nouveau système de formulaire conversationnel !"
}
```

## 🔧 Configuration Technique

### **Variables d'Environnement**
```bash
# Sprint 1 - Configuration minimale
DATABASE_URL=postgresql://user:password@localhost:5432/formchat_v1
REDIS_URL=redis://localhost:6379
OPENAI_API_KEY=your_openai_key
SECRET_KEY=your_secret_key
DEBUG=true
ENVIRONMENT=development
```

### **Structure des Fichiers**
```
formchat/
├── backend/
│   ├── agents/
│   │   └── simple_chat_agent.py    # Agent LangGraph basique
│   ├── api/
│   │   └── chat_api.py             # API FastAPI simple
│   ├── models/
│   │   └── user_registration.py    # Modèle Pydantic
│   └── main.py                     # Point d'entrée
├── frontend/
│   ├── lobechat_app.py             # App LobeChat
│   └── plugins/
│       └── formchat_basic.py       # Plugin basique
└── config/
    └── forms/
        └── user_registration.json  # Schema du formulaire test
```

## 📈 Critères de Validation Sprint 1

### **Fonctionnels**
- [ ] Utilisateur peut accéder à l'URL publique
- [ ] Chatbot répond aux messages
- [ ] Formulaire se remplit étape par étape
- [ ] Validation des champs fonctionne
- [ ] Données sauvegardées en base
- [ ] Message de confirmation affiché

### **Techniques**
- [ ] Temps de réponse < 500ms
- [ ] Application stable pendant 1h
- [ ] Pas d'erreurs 500
- [ ] Base de données accessible
- [ ] Logs fonctionnels

### **Utilisabilité**
- [ ] Interface intuitive
- [ ] Messages clairs
- [ ] Progression visible
- [ ] Responsive sur mobile
- [ ] Accessible (basique)

## 🚀 Déploiement

### **Railway Configuration**
```yaml
# railway.yaml
version: 1
services:
  formchat-backend:
    source: ./backend
    build:
      dockerfile: Dockerfile
    environment:
      - DATABASE_URL=$DATABASE_URL
      - REDIS_URL=$REDIS_URL
      - OPENAI_API_KEY=$OPENAI_API_KEY
    healthcheck:
      path: /health
      port: 8000
```

### **URL de Déploiement**
- **Environnement** : Railway
- **URL** : `https://formchat-v1.railway.app`
- **Base de données** : PostgreSQL Railway
- **Cache** : Redis Railway

## 📊 Métriques de Succès

### **Objectifs Sprint 1**
- **Fonctionnalité** : MVP chatbot opérationnel
- **Performance** : < 500ms temps de réponse
- **Utilisabilité** : > 80% taux de completion
- **Satisfaction** : > 7/10 score utilisateur
- **Stabilité** : 0 erreur critique

### **Indicateurs de Progression**
- **Jour 1-2** : Environnement et backend
- **Jour 3-4** : Frontend et intégration
- **Jour 5-6** : Formulaire et déploiement
- **Jour 7-8** : Tests et validation

## 🔄 Préparation Sprint 2

### **Learnings Attendus**
- Validation de l'approche chatbot
- Identification des points d'amélioration UX
- Feedback sur la vitesse de réponse
- Suggestions pour la logique conditionnelle

### **Éléments pour Sprint 2**
- Extensions JSON Schema (`x-conditional`, `x-calculations`)
- Agent Calculateur pour les calculs simples
- Formulaire plus complexe (demande de crédit)
- Améliorations UX basées sur les retours

---

**Sprint 1 - Objectif** : Démontrer la faisabilité et obtenir le premier feedback utilisateur pour orienter les sprints suivants.
