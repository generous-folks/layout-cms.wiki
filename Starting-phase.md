# Analyse Site Configurable

**Pitch produit**
Proposer un site facilement configurable pour des professionnels à moindre coût. 
Peu de customization sur les visuels [Composants Material-UI](https://material-ui.com/) mais de l'édition de contenu (texte et composition visuelle des pages) et différents modules de gestion (réservations, e-mailing, paiement, stock etc). 
L'idée est d'avoir une solution CMS simple et limitée, mais facile à mettre en place et peu coûteuse pour le client.

**Pourquoi nous plutôt que wordpress ou wix ?**
Wix et WordPress sont des solutions très complètes, difficile de rivaliser.

Cependant, 
 1. Technologies récentes
 2. Propriété du code
 3. Site performant
 4. Scalabilité
 5. Simplicité d'usage

## Besoins

### Hébergement

Chaque client doit pouvoir "posséder" son architecture. Utiliser une solution Cloud managée telle que Google Cloud (Firebase) permet un hébergement payant au quota, les clients paieront donc uniquement leur nom de domaine et le traffic réel sur le site.

Cette solution s'adresse donc particulièrement aux sites à faibles trafic (individuels et PME) pour des coûts nuls ou modeste, mais offre tout de même une haute disponibilité internationale et la possibilité d'encaisser de forts pics de trafics.
La monétisation par la pub n'est pas encore intégrée à la roadmap.

#### Pré-requis

##### Prestation

- Donner les accès aux différentes base de données
- Tutoriels
- Accompagnement forfaitaire
- Intervention ponctuelles

##### Client

- Un compte google
- Achat d'un nom de domaine
- Souscription Firebase Payante

#### Piste d'amélioration technique

Terraform pour générer les projets.


### Templates

Analyse des différents besoins de templates selon les features et les business.

Catégories de templates:

- Screens
- Organisms
- Molecules
- Atoms

#### Organisms

- Hero(s)
- Jumbotron(s)
- CustomSections
	- Composer des sections via un système de grid 
- CustomArticles

#### Molecules

- Cards
	- DefaultCard
	- ProductCard
	- OfferCard
	- HorizontalCard
- Posters
- Grids



#### Special Templates by Business

List des types de business à adresser en priorité:

 1. Cibles principales

- Vitrine
- E-commerce
- Restaurant

 2. Cibles secondaires

- Blogs
- Auteurs

##### Vitrine

La cible par défaut de tous les sites étant d'avoir à minima une page vitrine, la page vitrine n'a pas de spécificité, à part peut être la composition de templates plus personnalisés à l'avenir.

##### E-commerce

- Shopping Cart
- Checkout Form
- Graphiques Admin
- Recherche avancée (formulaires avec filtres)
- Gestion des produits
	- Tableau filtrable
	- Formulaire d'ajout et modification
	- Graphiques de suivis

##### Restaurants

- Réservations
	- Formulaire de réservation
	- Formulaire d'annulation
	- Graphiques de suivis
	- Tableau et formulaire de gestion des réservations
- Commandes (si commandes en lignes)
- Graphiques Admin
- Recherche avancée (formulaires avec filtres)

### Features by Business

#### Global

##### Must Have

- Créer des pages en composant des templates
- Éditer le contenu des pages
- Activer/Désactiver des pages
- Activer/Désactiver des features
- Emailing
- (GDPR)

##### Nice to have

- Splash Ads
- 

#### E-commerce

- Product Catalog
- Shopping Cart
- Checkout Form
- Third Party Payment

#### Restaurant

- Booking
- Click n'collect
- Products
- PDF Menu(s)

## Possible Alternatives

Strapi