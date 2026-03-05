# CCGP - Cabinet de Conseils et de Gestion de Performances

Site web professionnel multi-pages pour le cabinet CCGP, basé en Guinée et intervenant à l'international.

## 🎯 Caractéristiques

- **Architecture Multi-pages** : 6 pages principales (Accueil, À propos, Services, Expertise, Insights, Contact)
- **Design Professionnel** : Minimalisme Institutionnel Nordique avec palette bleu marine, rouge et jaune
- **Responsive** : Entièrement adapté aux appareils mobiles, tablettes et desktop
- **SEO Optimisé** : Métadonnées, Open Graph, structure sémantique
- **Performance** : Optimisé pour les performances et la vitesse de chargement
- **Composants Réutilisables** : Architecture modulaire avec composants React réutilisables
- **Animations Subtiles** : Transitions fluides et animations au scroll

## 🛠️ Stack Technique

- **Framework** : React 19 + Wouter (routing côté client)
- **Styling** : Tailwind CSS 4
- **UI Components** : shadcn/ui
- **Build Tool** : Vite
- **Language** : TypeScript
- **Icons** : Lucide React

## 📁 Structure du Projet

```
ccgp-website/
├── client/
│   ├── public/              # Fichiers statiques
│   ├── src/
│   │   ├── components/      # Composants réutilisables
│   │   │   ├── Navbar.tsx
│   │   │   ├── Footer.tsx
│   │   │   ├── WhatsAppButton.tsx
│   │   │   └── ServiceCard.tsx
│   │   ├── pages/           # Pages principales
│   │   │   ├── Home.tsx
│   │   │   ├── About.tsx
│   │   │   ├── Services.tsx
│   │   │   ├── Expertise.tsx
│   │   │   ├── Insights.tsx
│   │   │   ├── Contact.tsx
│   │   │   └── NotFound.tsx
│   │   ├── contexts/        # React Contexts
│   │   ├── lib/             # Utilitaires
│   │   ├── App.tsx          # Router principal
│   │   ├── main.tsx         # Entry point
│   │   └── index.css        # Styles globaux
│   └── index.html
├── server/                  # Serveur Express (production)
├── package.json
└── README.md
```

## 🚀 Démarrage Rapide

### Installation des dépendances

```bash
cd ccgp-website
pnpm install
```

### Développement local

```bash
pnpm dev
```

Le site sera accessible sur `http://localhost:3000`

### Build pour production

```bash
pnpm build
```

### Vérification TypeScript

```bash
pnpm check
```

## 📄 Pages du Site

### 1. **Accueil** (`/`)
- Hero section avec titre principal et CTA
- Présentation du cabinet
- Domaines clés avec cartes modernes
- Statistiques de crédibilité
- Section conformité aux standards internationaux
- Appel à action final

### 2. **À Propos** (`/about`)
- Présentation officielle du cabinet
- Mission, Vision et Engagement
- Valeurs fondamentales (Rigueur, Excellence, Transparence, Innovation, Impact durable)
- Équipe avec cartes profil
- CTA pour collaboration

### 3. **Services** (`/services`)
- 10 domaines de services détaillés :
  - Transformation Organisationnelle & Gouvernance
  - Ressources Humaines & Gestion du Capital Humain
  - Conseil Juridique & Fiscal
  - Ingénierie Comptable & Financière
  - Audit, Contrôle & Évaluation
  - Gestion de Projets & Stratégie
  - Performance Commerciale & Développement
  - Digitalisation & Innovation
  - Formation & Renforcement de Capacités
  - Responsabilité Sociétale des Entreprises (RSE)
- Méthodologie en 4 étapes
- CTA pour devis

### 4. **Expertise** (`/expertise`)
- Secteurs d'intervention (Entreprises privées, PME, ONG, Institutions publiques, Startups)
- Méthodologie détaillée en 4 étapes
- Étude de cas avec résultats mesurables

### 5. **Insights** (`/insights`)
- Blog avec 3 articles exemples
- Cartes d'articles avec image, date, auteur
- Section newsletter
- CTA pour accompagnement

### 6. **Contact** (`/contact`)
- Formulaire de contact fonctionnel
- Informations de contact (email, téléphone, localisation)
- Horaires d'ouverture
- Bouton WhatsApp flottant

## 🎨 Design & Identité Visuelle

### Palette de Couleurs

- **Bleu Marine** : `#0B1C2D` (Autorité, confiance, stabilité)
- **Rouge Stratégique** : `#D62828` (Points d'appel, CTA)
- **Jaune Premium** : `#F4A261` (Accents, highlights)
- **Blanc & Gris** : Fond et texte secondaire

### Typographie

- **Titres** : Poppins Bold (48-64px)
- **Sous-titres** : Poppins Regular (20-24px)
- **Corps** : Inter Regular (16px)

### Animations

- Fade-in au scroll (0.6s)
- Slide-up pour les cartes (0.6s)
- Underline animation sur les liens
- Hover effects subtils

## 📱 Responsive Design

Le site est entièrement responsive avec breakpoints Tailwind :
- **Mobile** : < 640px
- **Tablet** : 640px - 1024px
- **Desktop** : > 1024px

## 🔍 SEO & Métadonnées

Chaque page inclut :
- Titre unique et descriptif
- Meta description
- Open Graph tags (og:title, og:description, og:image)
- Favicon
- Robots meta tags
- Structured data (JSON-LD) pour les organisations

## 🚀 Déploiement sur Vercel

### Étape 1 : Préparer le projet

```bash
# Assurez-vous que le build est sans erreurs
pnpm build

# Vérifier qu'il n'y a pas d'erreurs TypeScript
pnpm check
```

### Étape 2 : Exporter en ZIP

```bash
# Créer un ZIP du projet
zip -r ccgp-website.zip ccgp-website/ \
  -x "ccgp-website/node_modules/*" \
  "ccgp-website/.git/*" \
  "ccgp-website/dist/*"
```

### Étape 3 : Déployer sur Vercel

#### Option A : Via GitHub (Recommandé)

1. Créer un repository GitHub avec le code du projet
2. Aller sur [vercel.com](https://vercel.com)
3. Cliquer sur "New Project"
4. Sélectionner le repository GitHub
5. Vercel détectera automatiquement Next.js/Vite
6. Cliquer sur "Deploy"

#### Option B : Via Vercel CLI

```bash
# Installer Vercel CLI
npm i -g vercel

# Déployer depuis le répertoire du projet
cd ccgp-website
vercel
```

#### Option C : Via Upload Direct

1. Aller sur [vercel.com](https://vercel.com)
2. Cliquer sur "New Project"
3. Sélectionner "Other" et uploader le ZIP
4. Configurer les paramètres de build
5. Cliquer sur "Deploy"

### Configuration Vercel

**Build Command** :
```bash
pnpm build
```

**Output Directory** :
```bash
dist
```

**Install Command** :
```bash
pnpm install
```

### Variables d'Environnement

Aucune variable d'environnement requise pour ce projet statique.

## 📞 Informations de Contact

- **Email** : ccgpsarlu@gmail.com
- **Téléphone** : +224 620 06 22 90
- **Localisation** : Lambanyi, Guinée

## 📋 Checklist de Lancement

- [x] Toutes les pages créées et testées
- [x] Design responsive validé
- [x] Compilation TypeScript sans erreurs
- [x] Animations et transitions fonctionnelles
- [x] Formulaire de contact fonctionnel
- [x] Bouton WhatsApp flottant actif
- [x] Navigation sticky fonctionnelle
- [x] Footer complet avec liens
- [x] SEO métadonnées configurées
- [x] Favicon configuré
- [x] README de déploiement

## 🔧 Maintenance & Mises à Jour

### Ajouter une nouvelle page

1. Créer un fichier dans `client/src/pages/`
2. Importer dans `client/src/App.tsx`
3. Ajouter la route dans le Switch

### Modifier le design

1. Éditer les variables CSS dans `client/src/index.css`
2. Mettre à jour les couleurs Tailwind si nécessaire
3. Tester la compilation avec `pnpm check`

### Ajouter des articles au blog

1. Créer un nouvel article dans `client/src/pages/Insights.tsx`
2. Ajouter l'image et les métadonnées
3. Rebuild avec `pnpm build`

## 📝 Notes de Développement

- Le projet utilise Wouter pour le routing côté client (pas de serveur Next.js)
- Tous les styles utilisent Tailwind CSS 4 avec variables CSS personnalisées
- Les composants shadcn/ui sont disponibles dans `client/src/components/ui/`
- Les animations utilisent Tailwind CSS et CSS keyframes
- Le projet est entièrement statique et peut être hébergé sur n'importe quel serveur statique

## 📄 Licence

Tous droits réservés © 2026 CCGP SARLU

---

**Créé avec ❤️ pour CCGP - Cabinet de Conseils et de Gestion de Performances**
