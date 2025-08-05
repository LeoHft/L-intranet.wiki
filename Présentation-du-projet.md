# Quel est le but de cette application ?
L'Intranet permet aux utilisateurs hébergeant des services chez eux, sur leur serveur, de regrouper l'accès à tous leurs services en un seul endroit, comme un tableau de bord (dashboard).
Il propose également des fonctionnalités supplémentaires : l’admin peut ajouter des utilisateurs et leur attribuer l’accès à certaines applications uniquement, selon ses préférences.
Il peut aussi ajouter des catégories, des services, des statuts et des utilisateurs, le tout dans une base de données MariaDB entièrement modulable.
L’Intranet permet d’attribuer à chaque service un lien local et un lien externe, une description, ainsi que des catégories et des statuts.
De plus, l’admin peut consulter les statistiques d’accès à chaque service, par utilisateur, par lien et par date.
Les utilisateurs peuvent se connecter via le compte créé par l’admin et voir les services auxquels ils ont accès, le tout sur une interface épurée intégrant plusieurs animations.

# Quelques photos : 
<img alt="dashboard" src="https://github.com/user-attachments/assets/981cf94e-d52c-4925-8209-5c02bff8d517" />
<img alt="detail" src="https://github.com/user-attachments/assets/6134b9a6-048a-4258-94e9-c65c647681aa" />
<img alt="stat_1" src="https://github.com/user-attachments/assets/36c772ba-7b75-4764-84a8-eda0e090a499" />
<img alt="stat_2" src="https://github.com/user-attachments/assets/6212ae9e-2a42-474c-90d9-dfa8d82a5dcf" />
<img alt="services" src="https://github.com/user-attachments/assets/e5f771e5-7d86-44ec-820e-6b6b535d1ddf" />
<img alt="category" src="https://github.com/user-attachments/assets/c705c0f7-dd3b-4f56-9890-1ccf992bbd18" />
<img alt="status_nv" src="https://github.com/user-attachments/assets/9a598f13-d3e2-49f9-8430-7116cecbe4fa" />
<img alt="Users" src="https://github.com/user-attachments/assets/69c1350c-1231-47b3-a7f3-74d660360aa0" />
<img alt="profile" src="https://github.com/user-attachments/assets/f94585c3-0c87-47e6-be9f-e5685beeb0b9" />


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