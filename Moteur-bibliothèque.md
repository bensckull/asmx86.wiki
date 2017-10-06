# **Moteur :**
* Appeler le parser sur le fichier assembleur donné pour pouvoir récupérer les variables ainsi que les instructions.
* Stocker les variables dans une map Variable<"nom de la variable","sa valeur">.
* Création d'une structure Registre {EAX,EBX,ECX,EDX ...} (partagée entre le moteur et la bibliothèque).
* Création d'une liste (ebp) pour les positions (ebp+4, ebp+8 ...)
* de même pour ebp-4 ebp-8...   
* Utilisations des fonctions définies dans la bibliothèque, avec les pointeurs de fonctions.

# **Bibliothèque :**
* Initialisation de la map Variable.
* Création d'un dossier instruction, qui regroupera l'ensemble des classes d'instructions par exemple (dans la classe mov nous aurons toutes les instructions du mov comme movq, movdq, movs, movzx...).
* définitions de toutes ces méthodes ( mov, add, mul ...).
## Les fonctions : 
### MOV
#### mov(str:nom_du_registre, str:valeur)
{si valeur est un double faire 
stocker dans la structure Registre nom_du_regstre=la valeur;
sinon si valeur est une adresse Récupération de la valeur dans cette adresse et la stocker dans nom_du_registre)