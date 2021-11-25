Dans le cadre de ce projet, nous utilisons du Kotlin pour l'aspect Backend, voici l'aspect global du backend.<br>

![image](https://user-images.githubusercontent.com/49406566/143417614-e3e33087-cef2-4fd9-b77e-acb958657f15.png)

<br>
Nous retrouvons différents dossiers dans ce backend tels que : 

* Les adapter 
* Les fragments
* Les "activities"

## Les adapter
Ils sont utilisés pour afficher les différentes informations d'une table stockée dans Firebase, informations recueillies par les "activities".<br>
Voici un exemple d'adapter où nous collectons les informations d'une collecte pour les afficher dans un popup.

![image](https://user-images.githubusercontent.com/49406566/143418814-2951b6ab-79af-47c9-a554-7390aca6a08f.png)

## Les fragments
Ils sont utilisés pour traiter les interactions d'une page, comme par exemple lors de l'utilisation d'un formulaire d'organisation de collecte plusieurs actions ont lieu en fonction de ce que fait l'utilisateur (affichage de la galerie pour ajout de photo, envoi de formulaire lors de l'appui sur le bouton d'envoi, ...). <br>
Voici une partie du code exécutant la partie expliquée ci-dessus : 
![image](https://user-images.githubusercontent.com/49406566/143419921-fae32218-6825-4037-82cb-3fa57246c025.png) 

## Les "activities"
Elles sont utilisées en tant que fichier de base, de configuration lors de la création de nouvelle page, nouvelle fonctionnalité. Nous pouvons y établir la liaison vers la base de données, créer un modèle pour les objets que nous envoyons en base de données, ... <br>
Voici un exemple d'activity : 

![image](https://user-images.githubusercontent.com/49406566/143420408-2d37d826-037a-4ad5-af01-d50b7484ddeb.png)

### Le repository
Les repositories peuvent être utilisés pour établir la liaison vers une table de la base de données. <br>
En voici un exemple : 
![image](https://user-images.githubusercontent.com/49406566/143420666-bc868467-7857-4053-8300-02a7a7a9fc59.png)

### Les models 
Ils permettent de créer un "modèle" pour les objets que nous souhaitons envoyer dans la base de données.<br>
Voici par exemple le modèle utilisé pour les organisations de collectes : 
![image](https://user-images.githubusercontent.com/49406566/143421074-24851c4e-9907-4208-9645-2d2a560c7fa1.png)