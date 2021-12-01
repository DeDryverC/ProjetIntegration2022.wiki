// Localisation utilisateur ( accord - android etc)
// Creation de compte, suppression, changement d'information
// Avoir un delégué protection des données
// Documenter les informations stocké dans la db.

Notre application respecte le RGPD sous plusieurs aspects

## Localisation

La permission pour accéder à la localisation de l'utilisateur est demandée à chaque fois qu'un utilisateur utilise l'application pour la première fois et il peut changer son choix à tout moment. De plus la localisation de l'utilisateur n'est utilisée que lorsqu'il utilise l'application et elle n'est enregistrée sous aucune forme.

Seul Google peut potentiellement utiliser la localisation à d'autres fins mais ça nous n'y pouvons rien à notre échelle.

## Gestion des données des comptes

Les informations des comptes seront gardées uniquement à des fins de bon fonctionnement de l'application, elles ne seront conservées que le temps dont nous en avons besoin et l'utilisateur pourra supprimer son compte à n'importe quel moment ou il le décidera. Il pourra également modifier les données de son compte à tout moment et si l'utilisateur vient à ne plus utiliser l'application nous finirons par supprimer ses données inutilisées après un certain temps.

## Sécurité des données
Nous aurons une personne qui se chargera de la sécurité des données en temps réel et nous aurons mit en place plusieurs solutions de sécurité afin d'éviter que les données des utilisateurs soient interceptées par des personnes mal intentionnées.

## Documentation des informations stockées dans la db