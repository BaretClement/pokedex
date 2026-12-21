# Pokédex Kanto

Application web en français pour reconnaître et explorer les 151 premiers Pokémon depuis un téléphone.

## Utilisation

Ouvrir `index.html` dans un navigateur moderne, ou publier le dépôt avec GitHub Pages. Sur téléphone, le bouton **Reconnaître par photo** ouvre l’appareil photo ou la galerie. Le modèle analyse l’image dans le navigateur et propose jusqu’à cinq correspondances. La recherche manuelle et le bouton **Au hasard** restent disponibles si la reconnaissance hésite.

La première utilisation charge TensorFlow.js et le modèle visuel depuis un CDN. Les fiches, illustrations et descriptions sont chargées depuis PokéAPI. Une connexion Internet est donc nécessaire. La photo choisie reste dans le navigateur.

## Développement

Aucun outil de compilation n’est nécessaire : servir le dossier avec un serveur HTTP local et ouvrir son adresse dans le navigateur. L’accès à l’appareil photo nécessite une origine sécurisée (HTTPS ou `localhost`).

## Sources

- Données et illustrations : [PokéAPI](https://pokeapi.co/)
- Modèle visuel : [Cosmidex](https://github.com/Ansh9045/Cosmidex)
