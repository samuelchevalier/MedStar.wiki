# Welcome to the MedStar wiki!

Gestion des rôles

_A mettre dans une page dédiée_

Les roles disponibles sont hiérarchisés et stockés dans la table dic_role.

La hiérarchie est la suivante :
`
ROLE_SUPER_ADMIN +--- ROLE_ALLOWED_TO_SWITCH
                 +--- ROLE_ADMIN ------------+--- ROLE_USER (inutilisé)
                                             +--- ROLE_MEDSTAR +--- ROLE_MEDSTAR_PMSI +--- ROLE_MEDSTAR_C_DEFAULT_INDEX
`

Pour toute l'application Medstar, le préfixe DOIT être ROLE_MEDSTAR_ suivi du nom du bundle et _ (exemple : ROLE_MEDSTAR_PMSI_)

Le rôle ROLE_MEDSTAR_[NOMDUBUNDLE]_ doit impérativement exister et l'ensemble des rôles ci-dessous doivent s'y rattacher (utiliser le bon id du parent).

Dans le cas d'un contrôleur :
- Rajouter C_
- Rajouter le nom du contrôleur en majuscule et _ (exemple : DEFAULT_)
- Rajouter le nom de la méthode en majuscule (exemple : INDEX)

Dans le cas d'un manager :
- rajouter M_
- Rajouter le nom du manager en majuscule et _ (exemple : ROLE_MEDSTAR_PMSI_M_RUMMCO_OUVRIRRUMMCO)

