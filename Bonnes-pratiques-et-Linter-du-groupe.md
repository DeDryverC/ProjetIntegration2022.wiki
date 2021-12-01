# Linters Utilisés
Nous utilisons le Linter "Lint Check" directement implémenté à Android Studio, qui nous permet de facilement visualiser des erreurs de syntaxe, des warnings lors de la compilation de l'application, ... . <br>
Ce Linter nous permet également de simplifier notre code lorsque celui-ci peut être simplifié. <br>
Voici un exemple de situation où notre code peut être plus facilement lisible et ainsi nous permet d'éviter des erreurs de relecture.<br>
Dans cet exemple, nous testons un formulaire pour tester que tous les champs soient correctement complétés (ici il ne s'agit que de simples vérification de champs non vides), ces tests se font au moyen d'une multitude de else if, rendant le code lourd et redondant.

![image](https://user-images.githubusercontent.com/49406566/144226585-9b2f4705-f28d-4b0d-9fa4-950f49747197.png)

En faisant un simple clic droit sur la première condition, voici ce que le Linter nous propose :

![image](https://user-images.githubusercontent.com/49406566/144227124-32860fdc-c1ec-4f9a-9d69-857e1e0387ed.png) 

Et voici le résultat obtenu après avoir accepté la proposition du Linter : 

![image](https://user-images.githubusercontent.com/49406566/144227325-8365c94c-7e63-4c70-9680-e8b337af9fbf.png)