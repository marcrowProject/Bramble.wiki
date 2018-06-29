- [Mettre à jour Bramble](#update)
- [Ajouter une fonctionnalité](#addAFeature)
    - [Ajouter sa propre fonctionnalité](#addYourFeature)
    - [Ajouter une fonctionnalité optionnelle](#addAnOptionalFeature)
- [Partager sa nouvelle fonctionnalité](#share)

# <a name='update'></a>Mettre à jour Bramble
Pour mettre à jour Bramble rien de plus simple il vous suffit d'aller dans _settings_ et de sélectionner _update_. Ensuite laissez-vous guider. Veillez à verifier s'il ne s'affiche pas de message d'erreurs lors de la mise à jour. Les erreurs les plus courantes sont : 
   - 1 - Votre appareil n'a pas d'accès à internet
   - 2 - Vous avez effectué des modifications que vous n'avez pas enregistré
   - 3 - Vous avez effectué des modifications que vous avez enregistré mais qui rentre en conflit avec les mises à jour.
   - 4 - Aucun de ces problèmes ne vous concernent ?

***1. Aucune connexion internet*** : Pour vérifier Votre connection, branchez un clavier sur votre bramble. Faîtes ALT+F11 la fenêtre devrait se rétrécir. Un logo wifi doit apparaître en haut à droite. Si c'est le cas et que vous avez plusieurs barre de réseau el soucis ne provient pas de là. Cependant si vous trouvez un logo avec deux flèches opposées barré vous n'êtes pas connecté à internet. Essayer de redémarrer votre appareil. Si le problème persiste vérifiez que vous êtes bien à porter d'un réseau wifi.

***2. Vous avez effectué des modifications que vous n'avez pas enregistré*** : Vous avez modifié des fichiers de configurations, ou même du code. Mais vous n'avez pas signalé à git que vous voulez garder ou non vos modifications. Git devrait vous notifier tous les fichiers modifiés. Il vous suffit donc dans un terminal de faire : 
`cd ~/Desktop/Bramble` puis `git commit -a -m "mon message de modification"`

***3. Vous avez effectué des modifications que vous avez enregistré mais qui rentre en conflit avec les mises à jour.*** : Si vous avez fait le point 2 et qu'un message vous signifie qu'il y a des conflits. Vous avez deux possibilités. Soit vos modifications ne sont pas importantes et les supprimées ne vous gênes pas, vous pouvez donc faire : `git stash` puis relancer la mise à jour. Soit vos modification sont très importantes. Commencer par faire une copie du répertoire Bramble sur une clé pour être certains de ne pas perdre votre travail. Ensuite, aller dans les fichier que vous avez modifié normalement les zones de conflits seront mis en commentaires. Vous devrez choisir si vous garder votre code ou le code la mise à jour. Supprimez la partie que vous ne voulez plus garder. Une fois cela fait, reprenez au point 2.

***4. Aucun de ces problèmes ne vous concernent ?*** : communiquez nous votre problème dans la rubrique [_issues_](https://github.com/marcrowProject/Bramble/issues) de ce site.

# <a name='addAFeature'></a>Ajouter une fonctionnalité 
## <a name='addYourFeature'></a>Ajouter sa propre fonctionnalité
## <a name='addAnOptionalFeature'></a>Ajouter une fonctionnalité optionnelle
# <a name='share'></a>Partager sa nouvelle fonctionnalité
