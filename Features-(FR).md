# Présentation

On peut décomposer les fonctionnalités en trois grandes catégories : 
* Récupération de données
* Protection des données
* Attaque réseau

Ces fonctionnalités vous donnes des solutions clefs en main pour comprendre le hacking, ses dangers et s'en protéger.

# Fonctionnalités

## Récupération de données

1. L'outil _key cloner_ intégré à Bramble vous permet de copier le contenu d'un périphérique de stockage USB en allant directement chercher tout les types de fichiers voulu (PDF, images, word, powerpoint). Outil qui devient redoutable couplé à la portabilité de Bramble. Vous comprendrez rapidement l'importance de ne pas laisser ses clés USB trainés.

2. Dans la rubrique _forensic_ se trouve une fonctionnalité permettant de récupérer des fichiers supprimés sur des périphériques de stockages externe(clé USB, disque dur externe). Vous vous rendrez compte de toutes les données sensible que vous pensez supprimées mais qui reste encore accessible. Comme pour le _key cloner_ l'outil permet de sélectionner le(s) type(s) de fichier à récupérer.

## Protection des données

Si nous avons remarqué des risques potentiels pour nos données ci-dessus il existe des solutions efficaces pour se protéger.

1. Un outil permettant de crypter vos fichiers est mis à disposition. Ainsi si une personne mal intentionné s'en empare il ne pourra pas les exploiter.

2. Seulement vous avez bien compris qu'avec des boutons oui / non / stop il n'est pas évident d'avoir un mot de passe solide. Et la faille d'un fichier crypter est souvent un mot de passe. Intervient alors une fonctionnalité permettant de générer un mot de passe unique à partir d'un fichier(votre meilleur selfie par exemple). Ce selfie deviendrait alors votre clef pour décrypter vos fichiers ou pourrait générer un mot de passe pour remplacer vos ancien mot de passe en ligne.

3. Protection supplémentaire, la _stéganographie_. L'art de cacher un fichier dans une image tout en ne dégradant quasiment pas la qualité de l'image. Complètement invisible à l’œil nu cet outil est d'une redoutable efficacité pour protéger ses données.

## Attaque réseau

Différent types d'attaque réseau existent. Les principales utilisés ici sont le [_sniffing_](https://fr.wikipedia.org/wiki/Analyseur_de_paquets), les attaques [_DOS_ ](https://fr.wikipedia.org/wiki/Attaque_par_d%C3%A9ni_de_service)(Denial of Service) et le [_phishing_](https://fr.wikipedia.org/wiki/Hame%C3%A7onnage). Attention, pour rester dans le cadre de la loi vous devez utiliser ces outils uniquement sur votre réseau et vos propres machines. Dans le cas contraire nous ne nous tenons aucunement responsable de votre utilisation de BrambleS

1. Vous voulez savoir quels sont les sites visités par les appareils connectés sur le réseau, parce que par exemple vous vous souciez de ce que font vos enfant sur le net. Bramble vous permet de récupérer ce genre d'information sans avoir à manipuler le PC de votre enfant et ce dernier ne pourra donc pas s'en rendre compte.

2. Cependant le type d'attaque précédente peut être détecter par un administrateur réseau compétent... Ou par un utilisateur Bramble qui aurait lancé l'outil de détection inclue dans BrambleS.

3. Bramble utilise deux types de brouillage wifi. Le premier vous permettra de brouiller un réseau wifi sans avoir a y être connecté au préalable. Cependant pour l'utiliser il vous faudra une carte réseau supplémentaire supportant l'injection. Le deuxième type de brouillage wifi ne nécessitera pas de carte réseau supplémentaire mais d'être connecté sur le réseau cible. Dans les deux cas vous pourrez cibler un utilisateur particulier (pratique pour bloquer l'ordinateur de votre enfant après minuit par exemple) ou tout le réseau. En réalité cet outil ne brouille pas physiquement le réseau (action strictement interdite en France) mais en réalité pour la première attaque Bramble déconnecte en boucle les ordinateur du réseau cible et pour la seconde attaque bloque simplement le traffic du réseau.

4. Bramble n'est pas suffisamment puissant pour cracker des wifi par [_bruteforce_](https://fr.wikipedia.org/wiki/Attaque_par_force_brute) de plus ce type d'attaque peut prendre un temps infini s'il est mal préparé. C'est pour cela que nous avons choisi d'utiliser une attaque pour piéger le possesseur de la box. Pour cette attaque il vous faudra une carte réseau supplémentaire compatible avec l'injection de paquets. Le principe est simple. On bloque l'accès de la box wifi. On crée un deuxième point d'accès avec le même nom que la box. L'utilisateur n'ayant plus accès à internet va se connecter à notre point d'accès. Une page "officiel"  de la box va s'ouvrir lui demandant la clé wpa pour des raison de sécurité. L'utilisateur rentre la clé et c'est gagné vous avez la clé pour vous connecter à sa box. Cette outil est une version de [***Fluxion***](https://github.com/FluxionNetwork/fluxion) adaptée pour Bramble.