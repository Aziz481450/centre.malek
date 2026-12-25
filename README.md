# Centre Malek

Site vitrine du Centre Malek, centre de formation et d'apprentissage à Tunis.

## Fonctionnalités

- **Présentation** : le centre, ses valeurs et ses activités (apprentissage du Coran, clubs français et anglais, peinture, lecture, club d'été).
- **Multilingue** : interface en français, anglais et arabe avec support RTL.
- **Expérience** : animations au scroll, parallaxe, effets de survol, section jeux et formulaire de contact.
- **Responsive** : mise en page adaptée mobile, tablette et desktop.

## Stack technique

- React 18, Vite 5
- Tailwind CSS 3, PostCSS, Autoprefixer
- lucide-react

## Démo

[https://centremalek.vercel.app](https://centremalek.vercel.app)

## Démarrage local

```bash
npm install
npm run dev
```

Build de production :

```bash
npm run build
npm run preview
```

## Structure du projet

```
centre.malek/
├─ src/
│  ├─ components/       # Hero, About, Activities, GameSection, Contact, Footer...
│  ├─ context/          # LanguageContext
│  ├─ translations.js   # FR / EN / AR
│  ├─ App.jsx
│  └─ index.css
├─ public/
├─ index.html
└─ vite.config.js
```

## Auteur

Mohamed Aziz Ben Hmida · [GitHub](https://github.com/Aziz481450) · [LinkedIn](https://www.linkedin.com/in/mohamed-aziz-benhamida-b795b633b/)
