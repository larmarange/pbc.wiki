## Conventions <img src="https://raw.githubusercontent.com/larmarange/pbc/master/.extra_files/icones/035-legal-document.png" align="right" />

Élément central de PBC, la table **Conventions** regroupe tous les projets de recherche suivis. La notion de **convention** est ici entendue au sens large, indépendamment de la signature ou non d'une convention juridique. Il peut donc s'agir d'un projet non encore financé ou bien encore correspondre à la dotation budgétaire d'une UMR.

Toutes les autres tables (à l'exception de la table **Individus**) sont rattachées à une convention. Par exemple, une **ouverture de crédits** ou une **dépense** seront systématiquement rattachées à une **convention** particulière. Une **convention** peut avoir des fonds gérées par plusieurs organismes gestionnaires, par exemple dans le cas de la dotation budgétaire d'une unité de recherche ayant plusieurs tutelles.

*A minima*, pour créer une nouvelle **convention* *, il faut renseigner son *nom* et son *statut* (en projet, soumise à financement, active, clôturée ou refusée). Si la date de *début* et la date de *fin* sont renseignée, la *durée* en mois sera automatiquement calculée.

On peut également indiquer le *porteur* du projet. Si le *porteur* n'est pas disponible dans la liste déroulante, il faudra créer un nouvel enregistrement dans la table générique **Individus**.

Pour un projet en cours de soumission à financement, il est possible d'indiquer le budget *demandé*. Une fois le projet accepté, le montant du financement *accordé* sera renseigné dans la sous-table **Lignes budgétaires**, le montant total étant automatiquement calculé.

## Lignes budgétaires <img src="https://raw.githubusercontent.com/larmarange/pbc/master/.extra_files/icones/006-business.png" align="right" />

Cette sous-table a vocation à indiquer le budget accordé dans le cadre de cette convention, selon les grandes catégories comptables usuelles (Fonctionnement, Équipement, Personnel, Frais de Gestion) et selon l'organisme gestionnaire. Note : les **types de lignes budgétaires** auront été paramétrées lors de l'installation de l'application.

On renseignera donc le budget accordé en prévoyant un enregistrement par **ligne budgétaire** et en indiquant pour chacune le montant accordé. Le budget total accordé de la **convention** sera quant à lui automatiquement calculé.

Certains bailleurs intègrent les frais de gestion dans le Fonctionnement. Il importe de bien les distinguer lors de la saisie du budget accordé dans PBC (Fonctionnement s'entends donc hors frais de gestion).

## Versements <img src="https://raw.githubusercontent.com/larmarange/pbc/master/.extra_files/icones/009-cash.png" align="right" />

La sous-table **Versements** permets de garder l'historique des montants transférés par le bailleur à l'organisme gestionnaire. Certains bailleurs peuvent verser l'ensemble du budget en une seule fois, d'autres prévoient des **versements** en plusieurs tranches.

Dans PBC, les **versements** sont collectés par **ligne budgétaire** : on aura donc un enregistrement par **date de versement** et par **ligne budgétaire**. 

Dans l'hypothèse où l'on aurait besoin de considérer le remboursement au bailleur d'un trop perçu, il est possible d'enregistrer un **versement** avec un montant négatif.

## Lignes de crédits <img src="https://github.com/larmarange/pbc/raw/master/.extra_files/icones/044-prince2.png" align="right" />

Les **lignes de crédits** dépendent de l'organisation comptable de l'organisme gestionnaire. Pour les organismes publics, cela correspond le plus souvent à un CFI. Il s'agit ici de reproduire les lignes comptables mises en place par l'organisme gestionnaire pour la **convention**.

Chaque **ligne de crédit** doit être rattachée à une **ligne budgétaire** et à un exercice comptable. Ainsi, dans le cadre d'un projet sur plusieurs années, les **lignes de crédit** seront recrées à chaque nouvel exercice comptable.

Avant de pouvoir engager des **dépenses** sur une **ligne de crédit**, encore faut-il que des **crédits** aient été **ouverts** sur cette ligne.

## Crédits (ouvertures) <img src="https://github.com/larmarange/pbc/raw/master/.extra_files/icones/051-revenue.png" align="right" />

La sous-table **Crédits** permets de suivre les mouvements de crédits sur les **lignes de crédit** crées précédemment. Il s'agit de reporter ici les mouvements de **crédits** mis en place par l'organisme gestionnaire.

Dans le cas de fermeture de crédits, on renseignera une ouverture de crédits avec un montant négatif.

## Ventilation budgétaire <img src="https://github.com/larmarange/pbc/raw/master/.extra_files/icones/024-tasks.png" align="right" />

Alors que les **lignes de crédits** ont vocation à reproduire le système comptable de l'organisme gestionnaire, la **ventilation budgétaire**, qui est optionnelle dans PBC, vise à permettre d'organiser le budget selon des catégories libres, selon la vision du porteur de projet. PBC permets d'avoir recours à une **ventilation budgétaire** à un niveau ou bien à deux niveaux via les **rubriques de ventilation**.

Exemple de **ventilation budgétaire** à deux niveaux :

- Collecte des données
    - Terrain volet qualitatif
    - Terrain volet quantitatif
- Coordination
    - Missions de coordination
    - Equipement informatique
- Valorisation
    - Conférences
    - Traductions
    - Frais de publications

La **ventilation budgétaire** est totalement libre et peut donc s'adapter aux spécificités de chaque projet.

Dans le cadre d'une ventilation à deux niveaux, il faut au préalable définir les **rubriques de ventilation** avant de créer les différentes lignes de **ventilation budgétaire**.

Pour chaque ligne de **ventilation budgétaire**, outre un *intitulé* (obligatoire) et une **rubrique de ventilation** (optionnelle), il est possible d'indiquer un montant *prévisionnel* afin de pouvoir suivre le taux de consommation des crédits ligne par ligne. Au cours de la vie d'un projet, on pourra toujours faire évoluer ce *prévisionnel* en fonction des arbitrages retenus.

Pour savoir si l'ensemble de son budget a été réparti selon une **ventilation budgétaire**, on pourra se référer à l'indicateur *Budget non ventilé* calculé automatiquement sur les fiches **Conventions** : il correspond au montant total accordé hors frais de gestion moins le total du prévisionnel des lignes de **ventilation budgétaire**.

## Recrutements <img src="https://github.com/larmarange/pbc/raw/master/.extra_files/icones/067-human-resources-1.png" align="right" />

La table des **recrutements** permets de suivre les différents contrats de travail prévus sur une convention. *A minima*, il faut juste indiqué l'*intitulé* du poste. Pour renseigner le *bénficiaire* du contrat, si son nom n'est pas disponible dans la liste déroulante, il faut ajouter un enregistrement à la table générale **Individus**.

Si les dates de *début* et de *fin*, la *durée* du contrat (en mois) est automatiquement calculé.

Optionnellement, on peut indiquer la **ligne budgétaire** et et la **ventilation budgétaire** sur lesquelles les salaires de ce contrat seront prélevés. Il n'y a pas de champs **ligne de crédits** dans la mesure où, selon l'organisme gestionnaire, les salaires pourront être prélevés sur plusieurs **lignes de crédits** et/ou sur plusieurs *exercices* comptables.

Si l'on précise le *coût total prévisionnel* du contrat, PBC calculera le montant *dépensé* et les *salaires restant à verser*.

## Dépenses <img src="https://github.com/larmarange/pbc/raw/master/.extra_files/icones/005-expenses.png" align="right" />