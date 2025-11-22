# 📸 Capture Automatique de Pages Web

Application Streamlit pour capturer automatiquement des pages web en screenshots avec gestion des cookies et authentification.

## ✨ Fonctionnalités

- 🔍 **Découverte automatique** des pages via sitemap.xml ou scan de la home
- 🔐 **Authentification interactive** avec récupération automatique des cookies
- 🍪 **Gestion des cookies** avec injection automatique et acceptation des bandeaux
- 📱 **Capture responsive** en mode guest et mode connecté
- 🎯 **Sélection intelligente** des pages à capturer avec checkboxes
- 📦 **Export ZIP personnalisé** avec nom au choix
- 📊 **Rapport Excel** des captures effectuées
- 🎬 **Loader amusant** avec barre de progression
- 🏢 **Support des sous-pages** `/industry/*` et `/node/*`

## 🚀 Déploiement sur Streamlit Cloud

### 1️⃣ Prérequis

- Compte GitHub avec votre repository
- Compte Streamlit Cloud (gratuit)

### 2️⃣ Fichiers nécessaires

```
mon-projet/
├── app.py                 # Application principale
├── requirements.txt       # Dépendances Python
├── packages.txt          # Dépendances système
├── crop.py               # Script de traitement des images (optionnel)
└── README.md             # Cette documentation
```

### 3️⃣ Déployer sur Streamlit Cloud

1. **Pousser le code sur GitHub :**
   ```bash
   git add .
   git commit -m "Initial commit"
   git push origin main
   ```

2. **Aller sur [Streamlit Cloud](https://share.streamlit.io/)**

3. **Cliquer sur "New app"**

4. **Sélectionner :**
   - Repository : `mon-compte/mon-repo`
   - Branch : `main`
   - Main file path : `app.py`

5. **Cliquer "Deploy"** ✅

L'app sera accessible à : `https://mon-compte-mon-repo.streamlit.app`

## 💻 Installation Locale

### Prérequis
- Python 3.8+
- Google Chrome ou Chromium installé

### Installation

1. **Cloner le repository :**
   ```bash
   git clone https://github.com/votre-compte/mon-repo.git
   cd mon-repo
   ```

2. **Créer un environnement virtuel :**
   ```bash
   python -m venv venv
   source venv/bin/activate  # Sur Windows: venv\Scripts\activate
   ```

3. **Installer les dépendances :**
   ```bash
   pip install -r requirements.txt
   ```

4. **Lancer l'app :**
   ```bash
   streamlit run app.py
   ```

5. **Ouvrir dans le navigateur :**
   ```
   http://localhost:8501
   ```

## 📖 Guide d'utilisation

### 1️⃣ Configuration de base

- 🌐 **URL de base** : Entrez l'URL du site à capturer
- 🍪 **Classe du bouton cookies** : `button.cm-btn.cm-btn-success.cm-btn-info.cm-btn-accept`

### 2️⃣ Authentification

- **🌐 Ouvrir navigateur** : Lance un navigateur visible pour se connecter
- **✅ J'ai terminé** : Récupère les cookies une fois connecté
- **🚪 Se déconnecter** : Réinitialise la session

### 3️⃣ Configuration des captures

- **🔁 Inclure les sous-pages** : Ajoute les pages `/industry/*` et `/node/*`
- **⭐ Ne capturer QUE les industries** : Capture uniquement les pages spéciales
- **📝 Chemins manuels** : Ajoute des pages supplémentaires
- **Max pages industry** : Limite le nombre de pages (par défaut 1000)

### 4️⃣ Sélection des pages

- Après le scan, une liste complète s'affiche
- **Cochez/Décochez** les pages à capturer
- Les pages industry et normales sont séparées

### 5️⃣ Dossier de destination

- **Chemin du dossier** : Où sauvegarder les screenshots
- **📁 Parcourir** : Navigateur interactif des dossiers

### 6️⃣ Téléchargement

- **📦 Nom du ZIP** : Personnalisez le nom du fichier ZIP
- **📸 Lancer les captures** : Démarre les captures
- **⬇️ Télécharger** : Récupère le ZIP avec tous les fichiers

## 📋 Structure du ZIP téléchargé

```
captures.zip
├── home_guest.png
├── home_logged.png
├── programme_guest.png
├── programme_logged.png
├── industry/
│   ├── node_33_logged.png
│   ├── node_34_logged.png
│   └── ...
└── liste_captures.xlsx
```

## ⚙️ Configuration avancée

### Sélecteur CSS du bouton cookies

Si le bouton d'acceptation des cookies n'est pas trouvé automatiquement :

1. Ouvrez votre site
2. Faites **F12** (DevTools)
3. Inspectez le bouton "Accepter"
4. Copiez la classe CSS
5. Modifiez dans `app.py` :
   ```python
   COOKIE_BUTTON_SELECTOR = "votre.classe.ici"
   ```

### Limiters les pages industry

Par défaut, le script cherche jusqu'à 1000 pages. Vous pouvez réduire :

- Allez dans le formulaire
- Modifiez **"Max pages industry"** à une valeur inférieure

## 🐛 Dépannage

### "Aucune page trouvée"

1. Vérifiez l'URL
2. Le site peut ne pas avoir de sitemap.xml
3. Essayez d'ajouter des chemins manuels

### "Mode connecté ignoré"

- Vous n'êtes pas connecté
- Cliquez sur **"Ouvrir navigateur"** d'abord
- Attendez la page de connexion
- Connectez-vous manuellement
- Cliquez **"J'ai terminé"**

### "Accès refusé au dossier"

Sur Streamlit Cloud, les fichiers sont sauvegardés temporairement. Utilisez le ZIP pour télécharger.

### Screenshots vides ou noirs

- La page met peut-être trop de temps à charger
- Augmentez le timeout dans `capture_full_page()`
- Vérifiez que JavaScript se charge correctement

## 📦 Dépendances

| Package | Version | Utilité |
|---------|---------|---------|
| streamlit | 1.28.1 | Framework web |
| selenium | 4.15.2 | Automation navigateur |
| pandas | 2.1.3 | Traitement données Excel |
| beautifulsoup4 | 4.12.2 | Parsing HTML |
| requests | 2.31.0 | Requêtes HTTP |
| webdriver-manager | 4.0.1 | Gestion ChromeDriver |
| openpyxl | 3.11.0 | Génération Excel |

## 🔒 Sécurité

- Les cookies sont **stockés temporairement** dans la session Streamlit
- Aucune donnée n'est sauvegardée sur nos serveurs
- Les fichiers sont supprimés après téléchargement
- **N'utilisez pas sur un ordinateur public** avec vos identifiants

## 📄 Licence

Ce projet est fourni tel quel.

## 📧 Support

Pour les problèmes :

1. Vérifiez que l'URL est correcte
2. Testez en local d'abord
3. Consultez les logs Streamlit Cloud

## 🎯 Cas d'usage

✅ Audit de design des sites web  
✅ Capture de contenu pour archivage  
✅ Tests de responsive design  
✅ Monitoring visuel de sites  
✅ Génération de rapports visuels  

## 🚀 Améliorations futures

- [ ] Support des vidéos
- [ ] Comparaison avant/après
- [ ] Annotations sur les captures
- [ ] Intégration avec APIs tierces
- [ ] Export PDF

---

**Créé avec ❤️ pour capturer le web**
