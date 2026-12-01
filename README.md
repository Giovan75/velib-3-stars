# Bike in Paris 🚲⭐

Vélos Vélib mécaniques (verts) notés 3 étoiles autour de soi : borne, station, distance, score Velibest, dernier avis.

## Fonctionnalités
- 🥇🥈🥉 Top 3 : < 250 m + score Velibest ≥ 75/100, à défaut 3 ⭐ avec avis ≤ 7 j ; Top 3 = plus proche avec meilleure note
- 📍 Position / 🏠 Domicile / 💼 Travail (adresses personnalisables, enregistrées sur le téléphone)
- ⌨️ Recherche automatique pendant la saisie
- 🧭 Guidage à pied : flèches, rues, distances, temps, repères visuels (commerces OpenStreetMap)
- 🅿️ Parking : les 2 stations avec bornes libres les plus proches + dernier vélo branché
- 📲 Installation sur écran d'accueil iPhone (Safari → Partager → Sur l'écran d'accueil)

## Hébergement
GitHub Pages (statique). L'API Vélibest (tdqr.ovh) est appelée en direct avec repli proxy public — pas de configuration serveur nécessaire.

## Sources de données
- Notes 1-3 ⭐ : application officielle Vélib, exposées par l'API Velibest (tdqr.ovh, non officielle)
- Géocodage : Photon / api-adresse.data.gouv.fr / Nominatim
- Repères visuels : OpenStreetMap (Overpass)
