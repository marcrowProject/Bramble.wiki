_Cette page n'a pas vocation de présenter des tutoriels pour toutes les fonctionnalités de Bramble mais seulement pour les plus "complexes"._

## Network backdoor
La fonctionnalité Network backdoor de Bramble est particulièrement intéressante. Elle vous permet de laisser votre Bramble connecté sur un réseau de rentrer chez vous et de pouvoir accéder à votre bramble ainsi qu'à toutes ses fonctionnalités depuis votre pc.

Pour que cela soit possible il vous faudra tout d'abord ouvrir le port 22 de votre box. Beaucoup de tutoriels existent sur internet. La méthode varie selon votre fournisseur internet. Pour SFR : Entrez l'adresse de votre box dans la barre de recherche de votre navigateur. Cette adresse est généralement 192.168.1.1 (vous pouvez la retrouver avec Bramble Tools > scan a network (arp)). Une page devrait s'ouvrir aller dans Réseau V4 > NAT. Vos identifiants vous seront demandés. L'identifiant est "admin" et le mot de passe est le même que celui de votre wifi. <br/>
Nous allons maintenant renseigner les champs : 
- Nom = bramble
- Protocole = TCP
- Type = Port
- Ports externes = 22
- Ip de destination = ip de votre pc (vous pouvez soit la trouver avec Bramble soit en utilisant la liste)
- Port de destination = 22

et vous appuyez sur le bouton +. Voila le plus dur est fait. :+1: 

Maintenant il vous faut configurer votre Bramble. Votre ordinateur et votre bramble doivent être connectés à internet et ssh doit être lancé sur votre pc `sudo /etc/init.d/ssh start`. Pour lancer la configuration faites : gain Access > config network backdoor.
Sur votre pc allez sur [whatismyipaddress](https://whatismyipaddress.com/) pour connaître votre adresse ip mondiale, puis renseignez la dans Bramble. Ensuite entrez le nom d'utilisateur du pc que vous avez mis comme ip de destination sur votre box. Enfin, entrez le mot de passe de la session ouverte sur votre ordinateur lorsque Bramble vous le demandera. Voilà, Bramble est configuré. Pour s'assurer que tout fonctionne lancez : gain access > use my backdoor.
Si le message : _Creating new tunnel connection..._ s'affiche et que plus rien ne se passe alors c'est très bon signe.

Une fois que votre box et votre bramble sont configurés nous allons pouvoir nous connecter à notre bramble qui sera sur un autre réseau. Avant de laisser votre Bramble sur un réseau distant vérifiez qu'il est connecté à internet et lancez :  gain access > use my backdoor

- Votre PC est sur Linux : Vous avez de la chance, c'est le plus simple! Ouvrez un terminal, et entrez la commande suivante
```bash
ssh -l pi -p 2222 localhost
``` 
Si la console affiche ceci : ''pi@raspberrypi:~ $'' bravo vous êtes connecté sur votre bramble.

- Votre PC est sur OSX :

- Votre PC est sur Windows :  

Pour lancer BrambleS rien de plus simple dans le terminal tapez : `cd Desktop/Bramble ; ./bramble`
BrambleS devrait se lancer. Pour naviguer et faire des choix faites _y+entrée_/_n+entrée_ pour oui / non.

Bonus : Vous pouvez aussi vous connecter sur votre pc depuis votre smartphone. Pour cela installez l'application "Termux" sur votre smartphone. Lancez-la, et tapez "ssh nomUtilisateur@adresseIp" où le nom d'utilisateur est celui de votre machine tout comme l'adresse ip. Renseignez le mot de passe et hop vous êtes connecté depuis votre téléphone. Maintenant, pour utiliser Bramble réalisez la même procédure que lorsque vous vous connectez depuis votre ordinateur sur votre Bramble.