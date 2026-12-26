# DREAM — Les rêves d'aujourd'hui, les opportunités de demain

Projet statique sans serveur, Supabase, dépendances ni compte utilisateur.

## Publier le formulaire avec GitHub Pages

1. Décompresse l'archive.
2. Sur GitHub, crée un dépôt nommé `dream`.
3. Dans ce dépôt, importe les fichiers publics directement **à la racine** : `index.html`, `style.css`, `form.js`, `privacy.html`, `favicon.svg`, `.nojekyll` et `.gitignore` (ainsi que ce README si tu le souhaites). Ne publie pas le dossier `prive`. Si l'ancien dossier `github-pages` existe dans le dépôt, retire-le après avoir déplacé son contenu à la racine.
4. Dans **Settings → Pages**, sélectionne **Deploy from a branch**, puis la branche `main` et le dossier `/ (root)`. Enregistre.
5. Une fois le site publié, partage le lien indiqué par GitHub Pages (`https://boucherba.github.io/dream/` pour ton dépôt).

Le formulaire s'ouvre aussi directement sur ton ordinateur avec index.html.

## Comment récupérer une réponse

La personne remplit le formulaire, coche l'accord si elle souhaite que tu conserves sa réponse et puisses la recontacter, puis clique sur « Exporter mon rêve (.json) ». Elle doit t'envoyer le fichier téléchargé par un canal privé de son choix. Le site ne t'envoie rien automatiquement.

## Gérer tes talents en privé

Ne publie pas le dossier `prive`, ni aucun JSON contenant des informations personnelles.

- Ouvre `prive/admin.html` dans ton navigateur, en gardant admin.js et style.css dans le même dossier.
- Clique sur « Importer JSON » et choisis un ou plusieurs fichiers du formulaire ou un export global Dream Manager.
- Les doublons sont ignorés par identifiant (si une personne exporte à nouveau son formulaire dans le même onglet, l'identifiant reste le même). Une nouvelle réponse indépendante peut avoir un autre identifiant : vérifie les doublons humains.
- Les fichiers sans accord de conservation et de recontact sont ignorés.
- Recherche, trie, modifie ou supprime des profils. En cas de correction provenant de la personne, supprime l'ancien profil puis importe la nouvelle version.
- Clique sur « Exporter tous les profils » pour enregistrer `dreams.json`.
- À la prochaine ouverture, importe ton fichier global pour reprendre.
- Les données sont uniquement en mémoire : actualiser ou fermer l'onglet efface la session. N'oublie pas d'exporter après chaque modification.

## Confidentialité

Le formulaire ne transmet ni ne stocke les réponses en ligne. GitHub héberge uniquement le site. Les JSON sont des fichiers texte non chiffrés : garde-les dans un emplacement privé protégé et ne les joins pas à un dépôt Git, y compris privé. Supprime les anciennes copies si la personne retire son accord. Informe les participants de ton objectif et de la façon de te joindre. Le texte de confidentialité est générique : adapte-le à ta situation et précise ton identité et un contact si tu souhaites diffuser le formulaire au-delà de tes connaissances.

## Format JSON

Le formulaire produit un objet individuel avec `schema_version: 1`, un identifiant, les dates, les réponses et le booléen `accord_recontact`. Le gestionnaire exporte un objet `format: "dream-manager"`, `schema_version: 1`, `date_export` et `profils` (tableau des réponses). Il accepte aussi un tableau d'objets individuels du même schéma.

## Technique

HTML, CSS et JavaScript natifs. Compatible avec les navigateurs modernes. Aucun téléchargement de bibliothèque, aucune API, aucune publicité ou suivi ajouté.
