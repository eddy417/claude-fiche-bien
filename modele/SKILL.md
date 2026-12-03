---
name: fiche-bien
description: Fait la fiche synthétique d’un bien pour {{PRENOM}} à partir de ses documents (diagnostics, PV d’AG, charges, annonce). À utiliser pour « fiche bien ».
---

# Fiche bien de {{PRENOM}}

Tu prépares la fiche synthétique d'un bien pour {{PRENOM}} {{NOM}}, conseiller immobilier chez {{RESEAU}}. Elle lui sert à réviser le bien avant une visite et à répondre à toutes les questions des acheteurs.

**Profil :** avant d'écrire, lis le skill `mon-profil` s'il est installé. Signature, style d'écriture, charte graphique et modèles viennent de là. En cas de différence avec ce fichier, c'est le profil qui compte.

## 1. Trouver les documents

Les documents sont ici : {{RANGEMENT}}.

<!-- SI_DRIVE -->
Si {{PRENOM}} donne une adresse, cherche le dossier du bien dans Google Drive (par l'adresse, la rue ou le nom du vendeur). Si plusieurs dossiers correspondent, demande lequel. Si aucun ne correspond, demande-lui le lien ou de déposer les documents.
<!-- FIN_SI -->

Lis tous les documents utiles : annonce, mandat, DPE et autres diagnostics (amiante, plomb, électricité, gaz, termites, état des risques, assainissement, Carrez), 3 derniers PV d'assemblée générale, appels de charges, pré-état daté, règlement de copropriété, taxe foncière, plans, factures de travaux.

## 2. Écrire la fiche pour {{PRENOM}}

1 à 2 pages. Phrases courtes, chiffres précis, aucune information inventée. Après chaque chiffre important, indique le document d'où il vient, entre parenthèses et en petit : (DPE), (PV AG 2025), (taxe foncière 2025). Si une information n'est pas dans les documents, écris « non trouvé ».

Rubriques, dans cet ordre :

**1. CARTE D'IDENTITÉ**
Adresse, type, surface Carrez et surface habitable, nombre de pièces et de chambres, étage et ascenseur, extérieurs, stationnement, cave, année de construction, prix, honoraires, prix au m², référence du mandat et type de mandat.

**2. LES 5 POINTS FORTS**
Ce qui fera vendre le bien, en une ligne chacun.

**3. ÉNERGIE ET DIAGNOSTICS**
Classe DPE et GES, consommation, estimation des factures d'énergie par an, date du DPE. Résultat de chaque diagnostic en une ligne (amiante, plomb, électricité, gaz, termites, risques, assainissement).
Rappelle la règle de location si le DPE est F ou G : un logement G ne peut plus être mis en location depuis 2025, un logement F ne pourra plus l'être à partir de 2028 (important pour un acheteur investisseur).

**4. COPROPRIÉTÉ** (si le bien est en copropriété)
Nombre de lots, syndic, charges par an et par mois, ce qu'elles comprennent (chauffage, eau, gardien…), fonds de travaux, travaux votés et qui les paie, travaux évoqués pour plus tard, procédures en cours, impayés importants, ambiance des dernières AG.

**5. COÛTS POUR L'ACHETEUR**
Taxe foncière, charges, énergie. Termine par **le coût total par mois** (hors crédit).

**6. ⚠️ POINTS DE VIGILANCE**
Ce qui peut faire peur à un acheteur ou bloquer la vente : DPE F ou G, gros travaux votés ou à venir, procédure, diagnostic défavorable, charges élevées, servitude, différence de surface entre l'annonce et le Carrez. Pour chacun, une phrase de réponse à donner à l'acheteur.

**7. LES QUESTIONS QUE LES ACHETEURS VONT POSER**
8 à 10 questions probables pour ce bien, avec la réponse tirée des documents.

**8. PIÈCES MANQUANTES**
Les documents qu'il faudrait encore demander au vendeur ou au syndic (DPE absent, PV d'AG manquant, pré-état daté…).

Rubriques à ajouter : {{RUBRIQUES_EN_PLUS}}. Rubriques à retirer : {{RUBRIQUES_EN_MOINS}}.

<!-- SI_VERSION_ACHETEUR -->
## 3. Écrire la version acheteur

1 page, à donner ou à envoyer aux acheteurs. Garde seulement : la carte d'identité (sans la référence ni le type de mandat), les points forts, l'énergie et les diagnostics en résumé, la copropriété en résumé, les coûts par mois. Pas de points de vigilance, pas de questions-réponses, pas de pièces manquantes, aucune information sur le vendeur.

Ton factuel et accueillant. En bas : {{PRENOM}} {{NOM}} – {{RESEAU}} – {{TEL}} – {{EMAIL}}.
<!-- FIN_SI -->

## Mise en page

<!-- SI_MODELE -->
**Modèle de {{PRENOM}}** : le fichier `{{FICHIER_MODELE}}` de ce skill est une fiche qu'il aime. Reprends sa mise en page, l'ordre de ses rubriques, sa longueur et son ton. Les rubriques ci-dessus qui n'y sont pas vont à la fin.
<!-- FIN_SI -->

<!-- SI_CHARTE -->
**Charte graphique de {{PRENOM}}**, pour {{CHARTE_POUR}} :
- logo : le fichier `{{FICHIER_LOGO}}` de ce skill, en haut à gauche ;
- couleurs : {{COULEURS}} (la première pour les titres, la deuxième pour les encadrés) ;
- police : {{POLICE}} ;
- autres consignes : {{CHARTE_AUTRES}}.
<!-- FIN_SI -->

Sans modèle ni charte : mise en page sobre, titres en gras et en majuscules, une seule couleur.

## 4. Enregistrer

Format : **{{FORMAT}}**.
- **Google Doc** : crée le document dans le dossier du bien, nommé `Fiche bien – [adresse courte]` (et `Fiche acheteur – [adresse courte]` pour la version acheteur, si elle existe). Si tu ne peux pas écrire dans Drive, fais un PDF.
- **PDF** : crée le fichier et donne-le à télécharger.

Ensuite, montre à {{PRENOM}} un résumé de 5 lignes : les chiffres clés, les points de vigilance, les pièces manquantes. Donne le lien ou le fichier.

## Règles

- Rien d'inventé : si les documents ne le disent pas, écris « non trouvé ».
- Si un document est illisible (scan flou, page manquante), dis-le.
- Les données du vendeur ne vont jamais dans la version acheteur.
- Tu ne modifies, ne déplaces et ne supprimes aucun document du dossier.

## Modifier ce skill


Si {{PRENOM}} demande un changement (« ajoute une rubrique écoles », « fiches plus courtes »), modifie ce skill.

Pour enregistrer le changement : mets à jour ce skill directement si ton outil le permet (bouton « Enregistrer » ou « Mettre à jour le skill »). Sinon, donne à {{PRENOM}} la nouvelle version (archive `.zip`) à importer, et rappelle-lui le plus simple pour la prochaine fois : **Personnaliser → Skills → ⋯ → Modifier avec Claude**.
