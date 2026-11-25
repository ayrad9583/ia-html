# KOD HTML V4

Éditeur HTML/CSS/JavaScript en français, sans clé API.

## Utilisation
Ouvre `public/index.html` dans un navigateur récent.

## Déploiement Render
Créer un **Static Site**, connecter le dépôt GitHub, laisser la commande de build vide et choisir `public` comme répertoire publié. Aucune variable d'environnement ni clé API n'est nécessaire.

## Fonctions
- Éditeur multi-fichiers HTML, CSS et JavaScript.
- Aperçu dans un iframe isolé.
- Assistant local à modèles pour créer des bases de sites et de petits jeux.
- Sauvegarde locale et modèles.
- Diagnostic de base.
- Import/export ZIP via une bibliothèque chargée depuis un CDN (connexion Internet requise).

L'assistant est un générateur local à modèles et ne possède pas les capacités de raisonnement d'un modèle cloud comme Claude.

## Assistant amélioré (V4.1)
- Comprend mieux les demandes en français : type (site, portfolio, restaurant, blog, jeu, Snake, Memory, quiz, clicker), titre, couleur (nom ou #hex) et thème sombre ou clair.
- Retient le projet en cours : « change la couleur en vert », « mets le thème clair », « ajoute une section Galerie », « supprime la section Contact », « transforme en jeu snake ».
- Vérifie le JavaScript généré avant de l'afficher et signale les erreurs.
- Corrige le script d'origine, qui ne se chargeait pas à cause de doubles antislashs.
- Reste un assistant à règles, sans API : il ne raisonne pas comme un modèle cloud.

## Version 4.2 : IA plus forte
- IA en ligne optionnelle : colle ta propre clé API dans le panneau « IA en ligne ». Elle reste en mémoire dans la page et n'est envoyée qu'à api.anthropic.com. Sans clé, l'assistant local fonctionne seul.
- Annulation (« annule ») et réponses sur le projet courant (titre, sections, couleur, thème).
- Blocs prêts à l'emploi : formulaire, FAQ, tarifs, témoignages, galerie, à la création ou en modification.
- Nouveaux types de sites : boutique, événement, landing.
- Correction des fautes de frappe courantes et petites notions HTML/CSS.

## Version 4.3 : plusieurs fournisseurs
- Le panneau « IA en ligne » accepte Anthropic (Claude), OpenAI et xAI (Grok), avec ta propre clé.
- Si le navigateur est bloqué par le fournisseur (CORS), indique un relais dans « Relais » : la requête passe par lui. Le relais doit transmettre les en-têtes d'authentification.
- Sans clé ou case décochée, le mode local reste utilisé.

## Version 4.4 : assistant local plus intelligent (sans clé API)
- Reconnaît le secteur d'activité (restauration, beauté, services professionnels, santé, sport, musique, artisanat, formation, association, mode) et adapte sections, textes, couleur et titre.
- Propose des ajouts pertinents selon le secteur (« Suggestion : ajoute… ») et demande le secteur quand il manque.
- Répond à « pourquoi cette couleur ? » et à « conseille-moi ».
- Base de notions HTML/CSS/JavaScript élargie (flexbox, grille, variables, clics, sélecteurs, listes, tableaux, données JSON, formulaires).
- Les questions « c'est quoi… ? » ne créent plus de projet par erreur.
- Meilleur rendu des sites générés : description, adaptation aux téléphones, respect de la réduction des animations.
