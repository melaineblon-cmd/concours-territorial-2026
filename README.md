# 🏛 Concours Administrateur Territorial 2026 — Préparation IA

Application web de préparation au concours d'administrateur territorial CNFPT, session 2026.  
Assistée par l'intelligence artificielle Claude (Anthropic).

## ✨ Fonctionnalités

| Module | Description |
|--------|-------------|
| 💬 **FAQ** | Chatbot expert : épreuves, programme, coefficients, méthodes, jurisprudences |
| 🎯 **Entraînement** | Génération de sujets réalistes + correction IA avec note /20 |
| 📊 **QCM** | Questions à choix multiples, mode rapide ou chronométré |
| 📚 **Bibliographie** | Ouvrages de référence sélectionnés pour le concours |

## 🚀 Démarrage rapide

1. Ouvrez l'application (URL GitHub Pages ou fichier `index.html` en local)
2. Entrez votre clé API Anthropic (`sk-ant-...`)
3. Obtenez une clé gratuite sur [console.anthropic.com](https://console.anthropic.com)

> 🔒 Votre clé reste dans votre navigateur (sessionStorage). Elle n'est envoyée qu'à l'API Anthropic.

## 🔧 Ajouter un livre à la bibliographie

Ouvrez `index.html` dans VS Code et cherchez `const BIBLIO = [`.  
Copiez ce modèle dans la bonne catégorie :

```js
{ 
  titre: "Titre du livre ou article", 
  auteur: "Prénom Nom", 
  ed: "Éditeur ou source", 
  note: "Pourquoi cette ressource est utile pour le concours.", 
  amazon: "https://www.amazon.fr/s?k=mots+clés" 
},
```

Pour ajouter une catégorie "Articles & MOOCs", décommentez le bloc commenté dans `BIBLIO`.

## 🛠 Stack technique

- React 18 (via CDN — aucune installation requise)
- Babel Standalone (transpilation JSX dans le navigateur)
- API Anthropic Claude Sonnet (streaming SSE)
- Un seul fichier `index.html` — aucune dépendance, aucun build

## 📄 Licence

Usage personnel et éducatif.
