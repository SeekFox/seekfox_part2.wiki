# Modele

Le Modele se décompose en plusieurs parties en *C* 
* 3 programmes d'indexation (Texte, Audio, Image)
* 5 programmes de recherche (Texte, Audio, Image, Mot-Clef et Couleur Dominante).

Afin d’exécuter ces programmes, il les appeler avec en argument le parametre. La sortie se trouvent dans un fichier texte de ma forme *{typeRecherche}Out.txt*.

***

## Indexation
### Texte
_**indexationTexte.out**_ _all_ 
> Indexe tout les fichiers présents dans _base_de_document_ et dans le fichier _data/fichierIndexesTexte_.   
 
_**indexationTexte.out**_ _fichier.xml_  
> Indexe le fichier _fichier.xml_ si il existe. 

### Image
🍅 
### Audio
🍅 
***

## Recherche
### Texte
_**rechercheTexte.out**_ _fichier.xml_   
> Ecrit, dans _rechercheTexteOut.txt_, les noms fichiers ainsi que leurs scores (si supérieurs à 20%) de ressemblance avec _fichier.xml_ séparés par un ";"

### Mot-Clef
_**rechercheMotClef.out**_ _mot_   
> Ecrit, dans _rechercheMotClefOut.txt_, les noms fichiers ainsi que leurs scores (si supérieurs à 0) séparés par un ";"

### Audio
🍅 

### Image
🍅 

### Couleur Dominante
🍅 
