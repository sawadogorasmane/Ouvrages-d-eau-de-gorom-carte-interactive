# Carte interactive des ouvrages d'eau potable de Gorom-Gorom

Carte web interactive des ouvrages d'eau potable de la commune de Gorom-Gorom (province de l'Oudalan, Burkina Faso), réalisée à partir des données d'inventaire 2025.

**Voir la carte en ligne :** https://sawadogorasmane.github.io/Ouvrages-d-eau-de-gorom-carte-interactive/

## Contenu de la carte

| Couche | Nombre | Description |
|---|---|---|
| Points d'eau | 446 | 339 forages et 107 puits, avec leur état (fonctionnel / en panne / non renseigné) |
| Bornes-fontaines | 67 | Bornes-fontaines des réseaux d'adduction d'eau |
| Châteaux d'eau | 19 | Réservoirs, avec leur capacité |
| Localités | 86 | Villages et quartiers de la commune |
| Commune de Gorom-Gorom | 1 | Limite communale |
| Communes limitrophes | 8 | Arbinda, Déou, Dori, Falagountou, Gorgadji, Markoye, Oursi, Tin-Akoff |

En cliquant sur un ouvrage, on affiche sa fiche : village, type, statut, état de fonctionnement, année de réalisation, etc.

## Fonctionnalités

- Choix du fond de carte : Carto (clair), OpenStreetMap, imagerie satellite Esri
- Affichage / masquage des couches avec légende
- Géolocalisation de l'utilisateur
- Outil de mesure de distances et de surfaces
- Lien partageable conservant la position et le zoom

## Utilisation en local

La carte est autonome : il suffit de télécharger le dépôt et d'ouvrir `index.html` dans un navigateur. Aucun serveur ni logiciel supplémentaire n'est nécessaire (une connexion internet reste utile pour les fonds de carte).

## Structure

```
.
├── index.html   # Page de la carte
├── data/        # Couches géographiques (GeoJSON au format .js)
├── legend/      # Symboles de la légende
├── css/ js/     # Styles et bibliothèques (Leaflet et extensions)
└── webfonts/    # Polices d'icônes
```

## Réalisation

Carte conçue avec **QGIS** et exportée en carte web avec l'extension **qgis2web** (bibliothèque **Leaflet**), publiée via GitHub Pages.

**Auteur :** SAWADOGO Rasmané
