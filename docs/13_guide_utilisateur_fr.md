# Guide utilisateur - JDR Campaigns

## A quoi sert le plugin
JDR Campaigns aide a suivre une campagne JDR dans Obsidian sans quitter un modele Markdown simple:
- une campagne active pour borner le contexte;
- des sessions comme journal central;
- des fiches reliees pour garder une memoire transverse;
- un panneau lateral pour naviguer, creer vite et retrouver.

## Flux recommande
1. cree une campagne;
2. cree ou rouvre une session;
3. ajoute les elements lies a cette session;
4. retrouve-les ensuite via le contexte actif, les suggestions ou la recherche.

## Types de fiches V1
- campagne;
- session;
- lieu;
- PNJ;
- PJ;
- objet;
- quete;
- faction;
- relation.

## Panneau lateral

### Recherche
La recherche laterale travaille d'abord dans la campagne active.
Tu peux chercher:
- un nom complet ou incomplet;
- un role;
- un lieu;
- une session;
- un alias;
- certains mots de type comme `pnj`, `lieu`, `quete`, `faction`.

### Actions rapides
Le panneau affiche des actions selon le contexte:
- creer session;
- creer PNJ ici;
- creer lieu ou sous-lieu;
- creer objet;
- creer quete;
- creer PJ;
- creer faction;
- creer relation;
- ajouter historique;
- generer canvas.

### Contexte actif
Le bloc resume la note ouverte:
- type;
- campagne;
- lieu ou role si utile;
- session precedente ou participants pour une session;
- liens detectes et elements lies si disponibles.

### Suggestions
Le bloc remonte des fiches utiles a partir:
- du frontmatter;
- des liens detectes;
- de l'historique recent;
- du contexte de campagne et de session.

### Personnages joueurs
Quand une campagne active contient des PJ, le panneau peut afficher:
- la liste des PJ;
- leurs ressources;
- un masquage / reaffichage manuel;
- l'edition rapide `- / +` des ressources.

## Donnees et stockage
- les notes `.md` restent la source de verite;
- `data.json` sert surtout aux settings, au cache et aux profils PJ par campagne;
- les canvases sont des vues derivees;
- la structure des campagnes peut etre re-rangee automatiquement selon le dossier parent choisi.

## Limites V1
- pas de collaboration multi-utilisateur;
- pas de synchronisation MJ/PJ;
- pas de fusion automatique;
- pas d'automatisation canvas continue;
- pas de compatibilite mobile officiellement revendiquee pour cette release.
