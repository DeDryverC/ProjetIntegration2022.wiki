# Présentation de l'API
Nous utilisons différentes APIs pour une multitudes d'actions comme par exemple :
* L'envoi de formulaire vers notre base de données,
* L'envoi d'images vers notre base de données,
* L'utilisation de Google Maps,
* ...

Nous utilisons ainsi l'API Firebase pour tout ce qui concerne les envois de données vers notre base de données Firebase dont voici un exemple de code : 
![image](https://user-images.githubusercontent.com/49406566/144224633-b952e1c8-e998-4681-8655-95d22929e6b0.png)

Dans cette section de code, nous créons une liaison entre notre application et notre base de données, plus précisément vers un Storage Firebase.<br>
Nous utilisons également l'API Google Map pour tout ce qui concerne l'utilisation de carte, pour localiser une collecte de déchets, des dépôts sauvages. Voici une partie de code où nous utilisons cette API Google Map.

![image](https://user-images.githubusercontent.com/49406566/144225366-95ce55d3-fc76-4b75-a8e1-279d2ebdaa6b.png)

Dans cette section de code, nous utilisons notre Api Google Map afin de créer la carte, de créer un marqueur initial sur l'Ephec, nous servant ainsi de point de référence, permettre le déplacement sur la carte, ... .<br>
Evidemment, nous demandons l'autorisation à l'utilisateur de pouvoir utiliser sa localisation lors de la création de compte de celui-ci.
Nous parvenons à lier ces différentes API entre elles afin de rendre notre application plus poussée et plus intéressante.


