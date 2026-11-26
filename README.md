# 🌐 Inclusiv'IA - Média de l'IA au service de l'accessibilité et du handicap

**Inclusiv'IA** est une plateforme web d'information, de décryptage et d'audit dédiée aux innovations technologiques basées sur l'intelligence artificielle pour l'accessibilité numérique et l'autonomie des personnes en situation de handicap.

* **Projet Chef d'Œuvre** : Inclusiv'IA
* **Candidat** : Abdennour L.
* **Évaluation** : Épreuve E2 — Cas pratique d'optimisation (Accessibilité RGAA & SEO)

---

## 🛠️ 1. Architecture Technique & Choix du CMS

* **Framework / CMS** : Python 3.12 / Django 5 avec **Wagtail CMS**.
* **Design & UI** : HTML5 sémantique, Bootstrap 5.3.2 (Mobile-First) et CSS3 sur-mesure.
* **Base de données** : SQLite3 en développement local / **PostgreSQL** en production.
* **Serveur & Déploiement** : VPS Ubuntu Linux (Hetzner Cloud) avec **Nginx** (Proxy Reverse / SSL Let's Encrypt) et **Gunicorn**.
* **Analyse de trafic** : **GoatCounter** (Mesure d'audience éco-responsable sans cookie, 100 % conforme RGPD).

### Pourquoi Wagtail CMS ?
Contrairement à d'autres CMS, Wagtail garantit une génération de code HTML5 sémantique pur maîtrisée par le développeur, une gestion native des formulaires et une interface d'administration épurée sans extensions tierces lourdes.

---

## 📂 2. Modélisation des Données & Structure des Applications

Le projet s'organise en deux applications Django principales :

### 1. Application `home`
* **`HomePage`** : Bannière Hero d'accroche, présentation du projet et injection dynamique des technologies.
* **`TechnologieIA` (Snippet Wagtail)** : Catalogue d'outils d'assistance (Ava, IRIS Vision, Kinova, Goblin Tools) classés par type de handicap avec attribution automatique de badges de couleurs.

### 2. Application `pages`
* **`DossiersIndexPage`** : Page catalogue parente regroupant les fiches thématiques.
* **`DossierPage`** : Articles détaillés avec chapeau, image principale, corps RichText et propriété Python `bibliographie_externe` (ouverture automatique des liens externes dans un nouvel onglet sécurisé `target="_blank" rel="noopener noreferrer"`).
* **`ContactPage` (`AbstractEmailForm`)** : Formulaire dynamique de demande d'audit et de contact avec stockage des soumissions et notification e-mail.
* **`RgpdPage`** : Page dédiée aux Mentions Légales et à la Politique de Confidentialité.

---

## ♿ 3. Accessibilité Numérique (RGAA 4.1 & WCAG — Score 100/100)

L'application a été auditée et validée à **100/100 en accessibilité** sur Chrome DevTools Lighthouse :

* **Structure HTML5 Sémantique** : Utilisation stricte des balises structurelles (`<header role="banner">`, `<nav>`, `<main id="main-content">`, `<footer role="contentinfo">`).
* **Lien d'évitement (Skip Link RGAA 12.7)** : Lien "Aller au contenu principal" (`visually-hidden-focusable`) positionné au sommet de `base.html` pour la navigation directe au clavier.
* **Navigation & Contrastes** : Charte graphique harmonisée en bleu nuit (`#0f172a`) assurant un ratio de contraste supérieur aux normes exigées.
* **Gestion des Formulaires & Lecteurs d'Écran** : Association native `for/id` des labels et champs (`AbstractEmailForm`), masquage des astérisques visuels (`aria-hidden="true"`) et annonce dynamique des erreurs (`role="alert"`).

---

## 🔍 4. Justification des Choix d'Optimisation SEO et Référencement (Score 100/100)

### 1. Titres SEO (`seo_title`) et Méta-descriptions (`search_description`)
* **Problématique et Enjeu** : Sans balises spécifiques, Google génère un titre brut et un extrait aléatoire dans les résultats de recherche (SERP), réduisant le taux de clic (CTR). Pour Inclusiv'IA, média spécialisé, il est primordial de positionner des mots-clés stratégiques (*IA, accessibilité, handicap, autonomie, LSF, BCI*).
* **Mise en œuvre** : Dans l'administration Wagtail (onglet *Promote*), chaque page principale a été dotée d'un `seo_title` et d'une `search_description` uniques :
  * **Accueil (`/`)** :
    * *SEO title* : `Inclusiv'IA - Média de l'IA au service de l'accessibilité et du handicap`
    * *Search description* : `Découvrez les innovations technologiques et assistants IA (transcription LSF, vision par ordinateur, cobotique) favorisant l'autonomie et l'inclusion.`
  * **Nos Dossiers (`/nos-dossiers/`)** :
    * *SEO title* : `Nos Dossiers & Décryptages IA - Inclusiv'IA`
    * *Search description* : `Explorez nos enquêtes et comparatifs sur l'intelligence artificielle appliquée à l'accessibilité : handicap visuel, auditif, moteur et cognitif.`
  * **Contact (`/contact/`)** :
    * *SEO title* : `Contact & Demande d'Audit Accessibilité Web - Inclusiv'IA`
    * *Search description* : `Une question sur l'IA inclusive ou besoin d'un accompagnement en accessibilité numérique ? Contactez l'équipe Inclusiv'IA à Bègles.`
  * **Mentions Légales & RGPD (`/mentions-legales/`)** :
    * *SEO title* : `Mentions Légales & Protection des Données (RGPD) - Inclusiv'IA`
    * *Search description* : `Consultez les informations légales, la politique de confidentialité RGPD et les droits d'accès aux données du site Inclusiv'IA.`
* **Sécurité Code (`base.html`)** : Intégration d'un mécanisme de secours (*fallback*) conditionnel Django dans la balise `<head>` : si une description venait à manquer sur un article, une description générique sur Inclusiv'IA est automatiquement injectée pour garantir un score Lighthouse maximal.

### 2. Structure et Hiérarchie Sémantique des Titres
* **Problématique** : Les robots d'indexation analysent la structure HTML pour identifier le sujet central. La présence de plusieurs `<h1>` ou des sauts de niveaux (ex. `<h2>` suivi d'un `<h4>`) perturbent la compréhension du contenu.
* **Mise en œuvre** : Un unique `<h1>` est présent sur chaque template de page (le nom de la plateforme sur l'accueil, l'intitulé de la section sur les sous-pages, ou le titre de la fiche technologie). Les sous-titres dans le champ éditorial `RichTextField` de Wagtail ont été configurés en `<h2>` pour structurer logiquement les paragraphes de décryptage sans sauts de niveau.

### 3. Textes Alternatifs des Images (`alt`)
* **Problématique** : Les moteurs de recherche ne "voient" pas les images et les lecteurs d'écran (utilisés par les personnes déficientes visuelles) ont besoin d'une description textuelle explicite.
* **Mise en œuvre** : Sur le modèle des fiches et des snippets d'outils d'assistance (*Ava, IRIS, Kinova, Goblin Tools*), le tag Wagtail `{% image page.photo fill-... alt=page.photo_alt %}` ou l'attribut `alt` personnalisé dans le CMS est systématiquement renseigné. Les descriptions apportent du contexte (ex: *"Application de sous-titrage instantané Ava utilisée lors d'une réunion"* plutôt qu'un texte générique *"Image 1"*). Les éléments graphiques purement décoratifs disposent d'un `alt=""` explicite afin d'être ignorés par les lecteurs d'écran sans créer d'erreur d'accessibilité.

### 4. Génération Dynamique du Plan de Site (`/sitemap.xml`)
* **Problématique** : Garantir l'exploration et l'indexation exhaustive de toutes les pages de l'arborescence Wagtail par Googlebot sans dépendre uniquement du maillage interne.
* **Mise en œuvre** : Activation des modules `django.contrib.sitemaps` et `wagtail.contrib.sitemaps` dans `INSTALLED_APPS` (`base.py`). Branchement de la route d'URL `path('sitemap.xml', sitemap)` dans `urls.py`. Le fichier XML est généré en temps réel et liste dynamiquement l'accueil, les dossiers, les fiches thématiques et les pages institutionnelles avec leur date de dernière modification (`<lastmod>`).

### 5. Fichier d'Instruction aux Robots (`/robots.txt`)
* **Problématique** : Indiquer aux robots les zones à ne pas explorer et leur fournir le point d'entrée direct vers le plan de site.
* **Mise en œuvre** : Implémentation d'une vue dédiée dans `urls.py` renvoyant le fichier texte aux robots :
  * `User-agent: *` (s'adresse à l'ensemble des crawlers).
  * `Disallow: /admin/` et `Disallow: /django-admin/` (sécurise et évite l'indexation inutile de l'interface d'administration back-office).
  * `Sitemap: [suspicious link removed]` (pointe directement vers le plan de site XML).

### 6. Maîtrise du Poids des Images et Performance
* **Problématique** : Le temps de chargement d'une page impacte directement le positionnement Google (Core Web Vitals) et l'expérience utilisateur, particulièrement sur mobile.
* **Mise en œuvre** : Utilisation systématique du filtre de redimensionnement dynamique de Wagtail (`{% image page.cover_image fill-800x600 %}`). Les images téléversées en haute résolution par les éditeurs sont automatiquement compressées et recadrées à la dimension exacte du conteneur d'affichage, réduisant le poids transféré sur le réseau de plusieurs mégaoctets à quelques dizaines de kilo-octets.

### 7. Vérification et Audit Chrome Lighthouse
* **Résultats obtenus sur Chrome DevTools** :
  * **Score Accessibilité : 100 / 100** (Validation RGAA, contrastes, navigation clavier, liens d'évitement).
  * **Score SEO : 100 / 100** (Validation des méta-descriptions, balises viewport, titre de document, robots.txt et sitemap.xml).

---

## 🔒 5. Respect de la Vie Privée & RGPD

* **Mesure d'audience éco-responsable** : Intégration de **GoatCounter**, solution open-source fonctionnant sans dépôt de cookie publicitaire et sans collecte de données personnelles.
* **Conformité juridique** : Absence de bandeau de consentement modal intrusif (*Privacy by Design*) et mise à jour de la Politique de Confidentialité sur la page Mentions Légales.
* **Formulaire de contact** : Collecte minimale de données conservées 12 mois maximum.

---

## ⚙️ 6. Guide d'Installation & Déploiement Local

### 1. Prérequis & Environnement Virtuel

```bash
python -m venv venv
# Linux / macOS :
source venv/bin/activate
# Windows :
venv\Scripts\activate
2. Installation des dépendances
pip install --upgrade pip
pip install -r requirements.txt
3. Base de données & Compte Administrateur
python manage.py migrate
python manage.py createsuperuser
4. Lancement du serveur de développement
python manage.py runserver
Accès à l'application sur http://localhost:8000 et au back-office sur http://localhost:8000/admin/