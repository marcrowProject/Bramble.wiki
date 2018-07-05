- [Mettre à jour Bramble](#update)
- [Ajouter une fonctionnalité](#addAFeature)
    - [Ajouter sa propre fonctionnalité](#addYourFeature)
    - [Ajouter sa propre catégorie](#addYourRubric)
    - [Ajouter une fonctionnalité optionnelle](#addAnOptionalFeature)
- [Partager sa nouvelle fonctionnalité](#share)

# <a name='update'></a>Mettre à jour Bramble
Pour mettre à jour Bramble rien de plus simple il vous suffit d'aller dans _settings_ et de sélectionner _update_. Ensuite laissez-vous guider. Veillez à verifier s'il ne s'affiche pas de message d'erreurs lors de la mise à jour. Les erreurs les plus courantes sont : 

***1. Aucune connexion internet*** : Pour vérifier Votre connection, branchez un clavier sur votre bramble. Faîtes ALT+F11 la fenêtre devrait se rétrécir. Un logo wifi doit apparaître en haut à droite. Si c'est le cas et que vous avez plusieurs barre de réseau el soucis ne provient pas de là. Cependant si vous trouvez un logo avec deux flèches opposées barré vous n'êtes pas connecté à internet. Essayer de redémarrer votre appareil. Si le problème persiste vérifiez que vous êtes bien à porter d'un réseau wifi.

***2. Vous avez effectué des modifications que vous n'avez pas enregistré*** : Vous avez modifié des fichiers de configurations, ou même du code. Mais vous n'avez pas signalé à git que vous voulez garder ou non vos modifications. Git devrait vous notifier tous les fichiers modifiés. Il vous suffit donc dans un terminal de faire : 
`cd ~/Desktop/Bramble` puis `git commit -a -m "mon message de modification"`

***3. Vous avez effectué des modifications que vous avez enregistré mais qui rentre en conflit avec les mises à jour.*** : Si vous avez fait le point 2 et qu'un message vous signifie qu'il y a des conflits. Vous avez deux possibilités. Soit vos modifications ne sont pas importantes et les supprimées ne vous gênes pas, vous pouvez donc faire : `git stash` puis relancer la mise à jour. Soit vos modification sont très importantes. Commencer par faire une copie du répertoire Bramble sur une clé pour être certains de ne pas perdre votre travail. Ensuite, aller dans les fichier que vous avez modifié normalement les zones de conflits seront mis en commentaires. Vous devrez choisir si vous garder votre code ou le code la mise à jour. Supprimez la partie que vous ne voulez plus garder. Une fois cela fait, reprenez au point 2.

***4. Aucun de ces problèmes ne vous concernent ?*** : communiquez nous votre problème dans la rubrique [_issues_](https://github.com/marcrowProject/Bramble/issues) de ce site.

# <a name='addAFeature'></a>Ajouter une fonctionnalité 
## <a name='addYourFeature'></a>Ajouter sa propre fonctionnalité
Vous avez développé une nouvelle fonctionnalité et vous voulez l'ajouter au menu Bramble?

Je vous propose un petit exemple pour vous montrer comment faire. Je vais rajouter une fonctionnalité de brouillage qui détecte automatiquement les caméras wifi pour brouiller uniquement les caméras du réseau (Ceci est un exemple cette fonctionnalité ne figurera pas dans les fonctionnalités de Bramble). 

Pour commencer je vais dans le répertoire de la catégorie dans lequel je souhaite placer ma fonctionnalité (ici "wifiJammer"). Il y a deux possibilités : 1. mon code est en C++ ou bash 2. mon code est en python ou autre langage qui nécessite l'appelle d'un interpréteur pour l’exécution.

#### 1. mon code est en C++ ou bash

Je vais maintenant dans le répertoire `conf` et j'ouvre le fichier `menu.txt`. <br/>
J'ajoute  la ligne : 
`<name="numéro_fonctionnalité nom_fonctionnalité" src="./nom_executable paramètre"`
* Si j'ai ajouter ma fonctionnalité directement dans `wifiJammer/src/wifiJammer.cpp` accessible avec le paramètre -c<br/>
`<name=" 4 jamm only camera" src="./wifiJammer -c" path="wifiJammer/wifiJammer">` 
* Si j'ai ajouté ma fonctionnalité dans un nouveau fichier, dans ce cas je n'oublie pas de configurer le Makefile, puis je fais :  
`<name=" 4 jamm only camera" src="./jammCamera" path="repertoireFonctionnalité/jammCamera">` 


#### 2. mon code est en python ou autre langage qui nécessite l'appelle d'un interpréteur pour l’exécution.

J'ouvre src puis je cherche un fichier nommé nom_catégorie.cpp, je trouve wifiJammer.cpp. Celui-ci contient : 
```
#include "wifiJammer.h"

int main(int argc, char ** argv)
{
    int strt=0;
    printf ("\33[H\33[2J");
    if(argc<2) {
        std::map<std::string,std::string> menu;
        strt=loadMenu(menu,"wifiJammer/conf/menu.txt");
        if(strt==-2) {
            printf ("\33[H\33[2J");
            strt=loadMenu(menu,"conf/menu.txt");
            if(strt==-2) return -2;
        }
        displayMenu(menu);
        return 0;
    }

    if (strcmp(argv[1],"-d")==0) {
      char *arg[]= { "sudo", "python", "./python/arpSpoofer.py", "-d", NULL };
      launch(arg,"/usr/bin/sudo");
    }

}
```
Le bloc `if(argc<2) {...}` permet de lancer le menu de la catégorie cela ne nous intéresse pas pour le moment. La seconde condition permet de lancer le Spoofer ARP. Je veux aussi lancer ma fonctionnalité donc je m'inspire de ce bloc de condition.
J'ajoute donc à la fin du fichier wifiJammer.cpp les lignes suivantes : 
```
    if (strcmp(argv[1],"-c")==0) {
      char *arg[]= { "sudo", "python", "./python/jammCamera.py", NULL };
      launch(arg,"/usr/bin/sudo");
    }
```
Maintenant il me suffit de rajouter dans `wifiJammer/conf/menu.txt` : 
`<name=" 4 jamm only camera" src="./wifiJammer -c" path="wifiJammer/wifiJammer">` 


## <a name='addYourRubric'></a>Ajouter sa propre catégorie
## <a name='addAnOptionalFeature'></a>Ajouter une fonctionnalité optionnelle
# <a name='share'></a>Partager sa nouvelle fonctionnalité
