PBC est bâti autour de différentes tables.

## Conventions <img src="https://raw.githubusercontent.com/larmarange/pbc/master/.extra_files/icones/035-legal-document.png" align="right" />

Élément central de PBC, la table **Conventions** regroupe tous les projets de recherche suivis. La notion de **convention** est ici entendue au sens large, indépendamment de la signature ou non d'une convention juridique. Il peut donc s'agir d'un projet non encore financé ou bien encore correspondre à la dotation budgétaire d'une UMR.

Toutes les autres tables (à l'exception de la table **Individus**) sont rattachées à une convention. Par exemple, une **ouverture de crédits** ou une **dépense** seront systématiquement rattachées à une **convention** particulière. Une **convention** peut avoir des fonds gérées par plusieurs organismes gestionnaires, par exemple dans le cas de la dotation budgétaire d'une unité de recherche ayant plusieurs tutelles.

*A minima*, pour créer une nouvelle **convention* *, il faut renseigner son nom et son statut (en projet, soumise à financement, active, clôturée ou refusée). Si la date de début et la date de fin sont renseignée, la durée en mois sera automatiquement calculée.

Pour un projet en cours de soumission à financement, il est possible d'indiquer le budget demandé. Une fois le projet accepté, le montant du financement accordé sera renseigné dans la sous-table **Lignes budgétaires**.

## Lignes budgétaires <img src="https://raw.githubusercontent.com/larmarange/pbc/master/.extra_files/icones/006-business.png" align="right" />

Cette sous-table a vocation à indiquer le budget accordé dans le cadre de cette convention, selon les grandes catégories comptables usuelles (Fonctionnement, Équipement, Personnel, Frais de Gestion) et selon l'organisme gestionnaire. Note : les **types de lignes budgétaires** auront été paramétrées lors de l'installation de l'application.

On renseignera donc le budget accordé en prévoyant un enregistrement par **ligne budgétaire** et en indiquant pour chacune le montant accordé. Le budget total accordé de la **convention** sera quant à lui automatiquement calculé.

Certains bailleurs intègrent les frais de gestion dans le Fonctionnement. Il importe de bien les distinguer lors de la saisie du budget accordé dans PBC (Fonctionnement s'entends donc hors frais de gestion).

## Versements <img src="https://raw.githubusercontent.com/larmarange/pbc/master/.extra_files/icones/009-cash.png" align="right" />

La sous-table **Versements** permets de garder l'historique des montants transférés par le bailleur à l'organisme gestionnaire. Certains bailleurs peuvent verser l'ensemble du budget en une seule fois, d'autres prévoient des **versements** en plusieurs tranches.

Dans PBC, les **versements** sont collectés par **ligne budgétaire**. 