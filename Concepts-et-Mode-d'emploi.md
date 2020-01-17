PBC ne gère pas les devises multiples. Tous les montants sont donc entendus en Euros.

## Conventions <img src="https://raw.githubusercontent.com/larmarange/pbc/master/.extra_files/icones/035-legal-document.png" align="right" />

Élément central de PBC, la table **Conventions** regroupe tous les projets de recherche suivis. La notion de **convention** est ici entendue au sens large, indépendamment de la signature ou non d'une convention juridique. Il peut donc s'agir d'un projet non encore financé ou bien encore correspondre à la dotation budgétaire d'une UMR.

Toutes les autres tables (à l'exception de la table **Individus**) sont rattachées à une convention. Par exemple, une **ouverture de crédits** ou une **dépense** seront systématiquement rattachées à une **convention** particulière. Une **convention** peut avoir des fonds gérées par plusieurs organismes gestionnaires, par exemple dans le cas de la dotation budgétaire d'une unité de recherche ayant plusieurs tutelles.

*A minima*, pour créer une nouvelle **convention**, il faut renseigner son *nom* et son *statut* (en projet, soumise à financement, active, clôturée ou refusée). Si la date de *début* et la date de *fin* sont renseignée, la *durée* en mois sera automatiquement calculée.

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

Le suivi des **dépenses** est un des éléments centraux de PBC, une fois les **lignes budgétaires**, les **lignes de crédits**, la **ventilation budgétaire** et les **recrutements** définis.

Une **dépense** nécessite *a minima* une **convention**, une **ligne de crédits**, une *date* et un *montant*. 

PBC distingue les dépenses *non liquidées* et *liquidées*. Le statut *non liquidée* est très générique dans PBC : il peut s'agir d'une dépense réservée et/ou engagée au sens de l'organisme gestionnaire, ou bien d'une dépense prévue par l'équipe de recherche, pour laquelle on souhaite réserver des fonds, mais qui n'a pas encore été enregistrée auprès de l'organisme gestionnaire. Le statut *liquidée* fait référence au fait que la dépense a été liquidée au niveau de l'organisme gestionnaire.

Assez typiquement au cours de la vie d'un projet, les dépenses seront saisies au fil de l'eau avec le statut *non liquidée* et leur *montant* prévisionnel lorsqu'elles sont initiées (lancement d'une commande, organisation d'une mission...). À intervalles réguliers (par exemple tous les mois ou les deux mois), il est pertinent de vérifier le système de suivi comptable de l'organisme gestionnaire pour vérifier les dépenses qui ont été *liquidées* et le cas échéant ajuster leur *montant* (par exemple, certains organismes gestionnaires réservent une certaine somme lors de l'organisation d'une mission, le coût réel de la mission étant ensuite ajustée une fois les justificatifs comptables reçus).

Le niveau de détail des **dépenses** est à l'appréciation de l'équipe de recherche. Par exemple, pour une mission, on pourra saisir une seule dépense globale incluant les frais de transport, d'hébergement et de repas plutôt que de saisir 3 dépenses différentes.

Dans le cadre d'une **dépense** autre qu'un salaire, on pourra saisir optionnellement un *bénéficiaire* (par exemple la personne ayant réalisé une mission). Si le *bénéficiaire* n'apparaît pas dans la liste déroulante, il faudra créer un nouvel enregistrement dans la table générale **Individus**.

On peut également indiquer optionnellement la **ventilation budgétaire** à laquelle cette dépense est rattachée. Cela peut se faire en deux temps. Par exemple, un chargé de suivi administratif peut saisir les différentes **dépenses** dans PBC à partir de l'outil comptable de l'organisme gestionnaire et dans un second temps le porteur du projet, qui lui a connaissance fine des activités du projet, précisera la **ventilation budgétaire** de chaque dépense. Sur la fiche **convention**, l'indicateur *dépenses non ventilées* indique le montant total des **dépenses** qui n'ont pas de **ventilation budgétaire**. Si une **dépense** doit être répartie sur deux lignes différentes de **ventilation budgétaire**, il sera nécessaire de la transformer en deux **dépenses** distinctes, chacune ayant une ligne de **ventilation budgétaire** différente.

Dans le cadre d'une **dépense** de type salaire, on indiquera toujours la **ligne de crédits** correspondante puis le *contrat* auquel est rattaché ce salaire. Les champs *bénéficiaire* et **ventilation budgétaire** seront automatiquement remplis à partir des données de la table **recrutements**. Si un salaire est prélevé sur plusieurs **lignes de crédits** (certains organismes gestionnaires gère par exemple la PPE ou provision perte d'emploi sur des lignes spécifiques), on saisira une **dépense** différente par **ligne de crédits**.

Dans le cas d'un remboursement, on enregistrera une **dépense** avec un *montant* négatif.

## Fichiers <img src="https://github.com/larmarange/pbc/raw/master/.extra_files/icones/025-exchange.png" align="right" />

La table **Fichiers** permet d'associer à une **convention** tout type de documents : lettre de notification, budget prévisionnel, attestation de versement, rapport d'activités...

## Individus <img src="https://github.com/larmarange/pbc/raw/master/.extra_files/icones/023-human-resources.png" align="right" />

Il s'agit d'une table générique partagée entre les différentes **conventions**. Les **individus** ne sont pas à confondre avec les utilisateurs du logiciel PBC (il s'agit de deux tables différentes). Les **individus** peuvent être mentionnés comme *porteur* d'une **convention**, *bénficiaire* d'un **recrutement** ou *bénéficiaire* d'une **dépense**. Sur la fiche d'un **individu**, on peut voir tous les enregistrements qui lui sont associés.

