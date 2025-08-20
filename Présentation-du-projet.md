# Quel est le but de cette application ?
L'Intranet permet aux utilisateurs hébergeant des services chez eux, sur leur serveur, de regrouper l'accès à tous leurs services en un seul endroit, comme un tableau de bord (dashboard).
Il propose également des fonctionnalités supplémentaires : l’admin peut ajouter des utilisateurs et leur attribuer l’accès à certaines applications uniquement, selon ses préférences.
Il peut aussi ajouter des catégories, des services, des statuts et des utilisateurs, le tout dans une base de données MariaDB entièrement modulable.
L’Intranet permet d’attribuer à chaque service un lien local et un lien externe, une description, ainsi que des catégories et des statuts.
De plus, l’admin peut consulter les statistiques d’accès à chaque service, par utilisateur, par lien et par date.
Les utilisateurs peuvent se connecter via le compte créé par l’admin et voir les services auxquels ils ont accès, le tout sur une interface épurée intégrant plusieurs animations.

Il existe 2 branches que vous pouvez utiliser : 
1) master qui contient la version frontend la plus avancée avec 10 thèmes disponnibles.
2) Without_Themes qui contient la version originale du frontend sans possibilité de personnaliser le thème.

# Ensemble des composants et versions utilisées : 

## Composants principaux : 
`php` en `v8.2.0`

`laravel` en `v12.0.0`

`node` en `v22.0.0-alpine`

`vite` en `v7.0.0`


## Packages utilisés :
### En Backend : 
`tymon/jwt-auth` en `v2.2.0`

`pestphp/pest` en `v3.8`


### En frontend : 
`react` en `v19.1.0`

`react-dom` en `v19.1.0`

`react-hot-toast` en `2.5.2`

`react-select` en `v5.10.1`

`tailwindcss` en `v4.1.11`

`axios` en `v1.10.0`

`dayjs` en `v1.11.13`

`lucide-react` en `v0.525.0`

`motion` en `v12.23.1`

`recharts` en `3.1.0` 