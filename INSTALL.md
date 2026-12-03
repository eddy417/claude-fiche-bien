# Installation de la Fiche bien

Ce fichier s'adresse à Claude. L'utilisateur t'a demandé d'installer la Fiche bien depuis ce dépôt. Suis les étapes dans l'ordre.

L'utilisateur est un conseiller immobilier, souvent débutant avec l'informatique. Parle-lui en français, avec des phrases courtes et sans jargon. Pose **une seule question à la fois**, propose une réponse conseillée et attends sa réponse avant de passer à la suivante.

À la fin, il aura un skill personnel `fiche-bien`, enregistré dans son Claude. Quand il écrit « fais la fiche du 12 rue Paradis » ou dépose les documents d'un bien, Claude lit les diagnostics, le PV d'AG, les charges, la taxe foncière et l'annonce, puis en tire une fiche de 1 à 2 pages pour réviser le bien avant une visite et répondre à toutes les questions des acheteurs.

Il n'y a pas de tâche planifiée : la fiche se fait à la demande.

Les fichiers à lire dans ce dépôt (adresse brute) :
- Modèle du skill : https://raw.githubusercontent.com/eddy417/claude-fiche-bien/main/modele/SKILL.md
- Exemple de fiche : https://raw.githubusercontent.com/eddy417/claude-fiche-bien/main/modele/exemple-fiche.md

---

## Étape 0 : lire son profil

Regarde si le skill `mon-profil` est dans ses skills.

- **S'il existe**, lis-le en entier, avec ses fichiers (logo, charte, dossier `modeles/`). Pendant les questions, **ne pose pas celles dont la réponse est dans le profil** (identité, mail, signature, style, charte, logo, portails, courtier, horaires, modèles). Dis seulement en une ligne ce que tu reprends : « J'ai repris dans votre profil votre signature, votre style et votre courtier. » Si une réponse donnée pendant l'installation servira à d'autres outils (nouveau modèle, nouveau courtier), propose à la fin de l'ajouter à son profil.
- **S'il n'existe pas**, conseille-lui de l'installer d'abord, en une phrase : « Je vous conseille d'installer d'abord votre profil (10 minutes) : ensuite, plus aucun outil ne vous reposera ces questions. Il suffit d'écrire : Installe Mon profil conseiller depuis https://github.com/eddy417/claude-mon-profil . » S'il préfère continuer sans, pose toutes les questions.

## Étape 1 : vérifier les connexions

Dis-lui en une phrase ce qui va se passer : « Je vais vous poser quelques questions, puis je crée votre outil de fiche bien et on le teste sur un de vos biens. Ça prend 10 minutes. »

Vérifie si tu as accès à **Google Drive** (lire les documents des biens, enregistrer la fiche). Ce n'est pas obligatoire : sans Drive, il pourra déposer les documents directement dans la conversation.

## Étape 2 : les questions

Pose-les une par une, dans cet ordre, **en sautant celles dont la réponse est dans son profil**. Entre parenthèses, la réponse conseillée à proposer.

1. **Identité.** « Quel est votre prénom et nom, et votre réseau ou agence ? »
2. **Où sont les documents.** « Où rangez-vous les documents de vos biens ? » (un dossier par bien dans Google Drive, par exemple « Mandats / 12 rue Paradis ») S'il utilise Drive, demande le lien du dossier principal et regarde comment les sous-dossiers sont nommés. S'il n'a pas de rangement, dis-lui qu'il pourra simplement déposer les documents dans la conversation.
3. **Son modèle de fiche.** « Avez-vous un modèle de fiche bien que vous aimez, le vôtre, celui de votre réseau ou d'un collègue ? Envoyez-le-moi ici (PDF, Word, photo ou capture d'écran) : je reprendrai sa mise en page et ses rubriques. » (oui, c'est le mieux) S'il n'en a pas, montre-lui en résumé les rubriques de l'exemple (adresse plus haut) et demande s'il veut en ajouter ou en retirer.
4. **Une ou deux versions.** « Voulez-vous seulement une fiche pour vous, ou aussi une version propre à donner aux acheteurs ? » (les deux) La fiche pour lui contient les points de vigilance et les réponses aux questions difficiles. La version acheteur ne garde que les informations factuelles et les points forts.
5. **Format.** « Sous quelle forme voulez-vous la fiche ? » (un Google Doc rangé dans le dossier du bien s'il utilise Drive ; sinon un PDF à télécharger)
6. **Sa charte graphique.** « Avez-vous une charte graphique : votre logo, vos couleurs, votre police ? Envoyez-moi votre logo et, si vous l'avez, le document de votre charte (ou celle de votre réseau). » (oui, c'est ce qui rend la fiche pro) S'il n'a pas de document, demande-lui ses couleurs (ou lis-les sur son logo) et sa police si elle est connue. Demande enfin si la charte s'applique aux deux versions ou seulement à la version acheteur (les deux).
7. **Ses coordonnées pour la version acheteur.** « Quel téléphone et quel mail mettre en bas de la version acheteur ? »

Après la dernière question, fais-lui un récapitulatif en liste courte et demande : « C'est bon pour vous ? » Corrige ce qu'il veut.

## Étape 3 : créer son skill

1. Lis le modèle `modele/SKILL.md` (adresse plus haut).
2. Remplace chaque `{{...}}` par ses réponses :
   - `{{RANGEMENT}}` : où trouver les documents (lien du dossier Drive et façon dont les dossiers sont nommés), ou « les documents déposés dans la conversation » ;
   - `{{RUBRIQUES_EN_PLUS}}` : les rubriques qu'il a ajoutées, ou « aucune » ;
   - `{{RUBRIQUES_EN_MOINS}}` : celles qu'il a retirées, ou « aucune » ;
   - `{{FICHIER_MODELE}}` : le nom du fichier modèle qu'il a envoyé, copié dans le dossier du skill (par exemple `modele-fiche.pdf`) ;
   - `{{FICHIER_LOGO}}`, `{{COULEURS}}` (codes couleur, par exemple #1A3C6E), `{{POLICE}}`, `{{CHARTE_AUTRES}}` (autres consignes de sa charte, ou « aucune ») et `{{CHARTE_POUR}}` (« les deux versions » ou « la version acheteur ») : tirés de sa charte ou de ses réponses ; « non précisé » pour ce qui manque ;

   Pour chaque bloc entre `<!-- SI_... -->` et `<!-- FIN_SI -->` : s'il a dit oui, garde le contenu et retire seulement les deux balises ; s'il a dit non, retire tout le bloc. Garde `SI_DRIVE` s'il range ses biens dans Drive, `SI_VERSION_ACHETEUR` s'il veut la version acheteur, `SI_MODELE` s'il a envoyé un modèle, `SI_CHARTE` s'il a donné une charte, un logo ou des couleurs. Vérifie qu'il ne reste aucun `{{` ni `<!--` dans le fichier, et que la ligne `description` fait moins de 200 caractères.
3. Crée le dossier `fiche-bien/` avec ce `SKILL.md` à l'intérieur. Copie aussi dedans son modèle de fiche (par exemple `modele-fiche.pdf`) et son logo (par exemple `logo.png`) s'il les a envoyés, pour que le skill les retrouve à chaque fiche.
4. Fais-en une archive `fiche-bien.zip` dont le dossier `fiche-bien/` est le premier niveau. Si ton outil propose le format `.skill`, utilise-le.
5. Présente-lui le fichier et explique comment l'enregistrer :
   - s'il voit un bouton **« Enregistrer le skill »** ou **« Copier dans vos skills »**, il clique dessus ;
   - sinon, il télécharge le fichier, puis va dans **Paramètres → Capacités → Skills** (ou **Personnaliser → Skills**), clique sur **+**, puis sur **Importer un skill**, et choisit le fichier.
6. Attends qu'il te confirme que c'est fait.

## Étape 4 : tester sur un vrai bien

Demande-lui : « Sur quel bien on teste ? Donnez-moi l'adresse, ou déposez ses documents ici. » Conseille un appartement en copropriété avec un PV d'AG : c'est là que la fiche fait gagner le plus de temps.

Suis les instructions de son skill et montre-lui la fiche. Demande-lui ce qu'il veut changer : rubriques, longueur, ton. Corrige le skill si besoin : enregistre la mise à jour directement si ton outil le permet (bouton « Enregistrer » ou « Mettre à jour le skill ») ; sinon refais l'archive et donne-lui la nouvelle version à importer (elle remplace l'ancienne). Demande-lui ensuite de vérifier dans **Personnaliser → Skills** que la nouvelle version est bien là.

## Étape 5 : conclure

Termine par un message court :
- pour faire une fiche : « fais la fiche du [adresse] », ou déposer les documents et écrire « fiche bien » ;
- relire toujours la fiche avant de la donner : Claude signale ce qu'il n'a pas trouvé, mais il peut mal lire un document scanné ;
- pour modifier : **Personnaliser → Skills**, menu **⋯** à côté de « fiche-bien », puis **Modifier avec Claude**, et dire ce qu'il faut changer (« ajoute une rubrique écoles et transports », « fais des fiches plus courtes »). On peut aussi le demander dans une conversation : Claude propose la mise à jour avec un bouton à cliquer.

## Règles

- La fiche ne contient que ce qui est écrit dans les documents. Rien d'inventé.
- Ne recopie aucune donnée du vendeur (nom, téléphone, situation personnelle) dans la version acheteur.
- Si une étape échoue (connecteur, création du fichier), explique simplement ce qui bloque et ce qu'il doit faire.
