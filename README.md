# Intégration Maquette Agence Web

Intégration HTML/CSS responsive de la maquette « WebAgency », projet d'entraînement OpenClassrooms : présentation des services d'une agence web, portfolio de projets et formulaire de contact.

## Contenu

- Page unique `index.html` : navigation, slider (2 slides), section services, portfolio (8 projets), contact avec iframe Google Maps
- `css/style.css` : mise en page responsive, sliders en CSS pur (technique des ancres `:target`)
- Polices Roboto embarquées (`fonts/`, licence incluse)
- Icônes : Font Awesome 5 via CDN

## Structure

```
├── index.html
├── css/style.css
├── fonts/          polices Roboto (TTF)
└── images/         logo, visuels, portfolio, slider, favicon
```

## Lancement

Site statique, aucune dépendance à installer :

```bash
docker-compose up -d --build
```

Le site est disponible sur `http://localhost:8080/` (ou en ouvrant directement `index.html`).

## Crédit

Maquette : OpenClassrooms (projet « WebAgency »). Polices Roboto sous licence Apache (voir `fonts/LICENSE.txt`).
