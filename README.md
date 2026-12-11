# Carte interactive des ouvrages d'eau potable de Gorom-Gorom

Carte web interactive des ouvrages d'eau potable de la commune de Gorom-Gorom (province de l'Oudalan, Burkina Faso).

**Voir la carte en ligne :** https://sawadogorasmane.github.io/Ouvrages-d-eau-de-gorom-carte-interactive/

## Contenu de la carte

| Couche | Nombre | Description |
|---|---|---|
| Points d'eau (forages) | 339 | Couleur selon l'état : fonctionnel, en panne ou non renseigné |
| Puits | 107 | Couche à part, masquée au chargement (à cocher dans la liste des couches) |
| Bornes-fontaines | 67 | Bornes-fontaines des réseaux d'adduction d'eau |
| Châteaux d'eau | 16 | Réservoirs, avec leur capacité et leur type (3 autres sont dans les données mais sans coordonnées) |
| Localités | 86 | Villages et quartiers de la commune |
| Commune de Gorom-Gorom | 1 | Limite communale |
| Communes limitrophes | 8 | Arbinda, Déou, Dori, Falagountou, Gorgadji, Markoye, Oursi, Tin-Akoff |

## Fonctionnalités

- **Fiches d'information** : un clic sur un ouvrage affiche ses caractéristiques (village, type, statut, fonctionnement, année, projet…).
- **Itinéraire** : depuis chaque fiche, un bouton ouvre le trajet vers l'ouvrage dans Google Maps ou OpenStreetMap.
- **Filtre des points d'eau** par état de fonctionnement, avec le nombre affiché et le **taux de fonctionnement**.
- **Recherche** d'une localité ou d'un château d'eau, avec zoom automatique.
- **Chiffres clés** dans l'en-tête (châteaux d'eau, bornes-fontaines, forages, localités).
- Choix du fond de carte : sans fond, fond clair (Esri, ouvert par défaut), OpenStreetMap, imagerie satellite (Esri).
- Géolocalisation, outil de mesure de distances et de surfaces, échelle, bouton « vue d'ensemble ».
- Lien partageable conservant la position et le zoom.
- Adaptée aux mobiles (une recommandation d'ouvrir la carte sur ordinateur s'affiche sur petit écran).

## Sources des données

BNDT-2012 et INOH 2025.

## Utilisation en local

La carte est autonome : il suffit de télécharger le dépôt et d'ouvrir `index.html` dans un navigateur. Aucun serveur ni logiciel supplémentaire n'est nécessaire (une connexion internet reste utile pour les fonds de carte).

## Structure

```
.
├── index.html   # Page de la carte (mise en page, filtres, recherche)
├── data/        # Couches géographiques (GeoJSON au format .js)
├── css/ js/     # Styles et bibliothèques (Leaflet et extensions)
└── webfonts/    # Polices d'icônes
```

## Réalisation

Carte conçue avec **QGIS**, exportée avec l'extension **qgis2web** puis personnalisée (bibliothèque **Leaflet**), publiée via GitHub Pages.

**Auteur :** SAWADOGO Rasmané (DPAERAH-UDL)
