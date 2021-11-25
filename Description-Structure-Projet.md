# Code
Concernant le code du projet, nous respectons la structure d'un projet Kotlin habituel. <br>
Nous retrouvons différents dossiers tels que : 
* Le fichier manifests, où nous retrouvons des informations relatives à notre application (permissions, icône d'application, nom d'application, ...
* Le répertoire Java, où nous retrouvons tous les fichiers de code source de l'application ainsi que les codes de tests JUnit.
* Le répertoire res, où nous retrouvons toutes les ressources de l'application : 
    * drawable : contient les images de l'application.
    * layout : contient les fichiers layout qui composent les différentes vues de l'application.
    * mipmap : contient plusieurs icons utilisées dans l’application tel que l’icon de l’application.
    * values : contient contient plusieurs fichiers tel que le fichier: 
        * colors.xml: Ce fichier contient les couleurs utilisées dans votre application
        * strings.xml: Ce fichier contient les chaines de caractère utilisées dans votre application
        * style.xml: Ce fichier contient tous les style de votre application
* Le fichier build.gradle(Project), utilisé pour définir toutes les dépendances et les configurations qui seront appliquées dans le projet.
* Le fichier build.gradle(app), utilisé pour définir les configurations dans le module application.

# Base de données 
Pour stocker nos données, nous avons décidé d'utiliser "l'environnement" Firebase qui est directement utilisable avec Android Studio. Nous utilisons dans cet "environnement" différentes fonctionnalités telles que : 
* La Realtime Database 
* La Firestore Database
* Le Storage 
<br>
Cet environnement permet la création, modification et suppression d'objets de façon simple et efficace. Aucun code n'est requis, tout est pensé pour que l'utilisateur puisse facilement manipuler ses différents objets. <br>
Nous avons décidé d'utiliser Firebase justement pour sa simplicité d'utilisation, sa sécurité et le fait que ce soit une des solutions les plus utilisées dans le cadre d'application android. 

## La Realtime Database
Louis et Arthur utilisent cette fonctionnalité dans le cadre de leurs US personnelles ((US6) Organisation de collecte et (US11) Boutique) afin de pouvoir modifier, créer ou supprimer des éléments de manière dynamique. <br>
Dans le cadre de l'US6 par exemple, l'utilisateur peut placer une collecte en tant que favorite, cette collecte passe donc directement dans la liste des collectes favorites de l'utilisateurs de façon dynamique grâce à cette fonctionnalité. <br>
Nous retrouvons dans cette Database plusieurs tables telles que "articles-boutique", "collectes", "panier-boutique". Voici un aperçu des différentes tables avec un exemple de collecte.

![image](https://user-images.githubusercontent.com/49406566/143415555-a9e5261c-80fa-46f7-9e5e-603974e4da91.png)

## La Firestore Database
L'ensemble du groupe utilise cette fonctionnalité afin de stocker plusieurs types de données, telles que : 
* Les utilisateurs de l'application
* Les différents dépôts 
* Les différents tickets 
* ...<br>

La différence entre cette Database et la Realtime Database réside dans le fait que cette dernière met à jour ses différents éléments de manière dynamique, ce qui n'est pas le cas de cette Database.<br>
Voici l'aperçu des différentes tables présentes dans la Firestore Database.

![image](https://user-images.githubusercontent.com/49406566/143415971-9899d4aa-1208-4435-aca0-bae0d8190283.png)


## Le storage
Ce type de database permet l'enregistrement d'image utilisée dans le cadre de l'US6 afin de stocker des photos des déchets à ramasser.<br>
Voici un aperçu des différentes images déjà enregistrées dans ce Storage.

![image](https://user-images.githubusercontent.com/49406566/143416222-952856b0-9e8d-4a47-976a-7a05b47e5ccb.png)


 
