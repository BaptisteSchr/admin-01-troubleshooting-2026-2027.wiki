# **Exercice 1 Troubleshooting 3 WEB**

* Auteur(s) : Schraepen Baptiste
* Date : 09/12/2026
* Usage des IAGs : Oui, pour corriger les potentielles erreurs grammaticales et d’orthographe (Chatgpt).
## **1. Bug Report**
> L'entreprise Woodytoys vous contacte car son serveur web semble capricieux depuis la dernière maintenance, effectuée par un stagiaire.  Le serveur gère deux sites : le site www.woodytoys.lab et le site blog.woodytoys.lab.  Actuellement, l'adresse blog.woodytoys.lab affiche le site web principal au lieu du blog lui-même!

### **Environnement**
* Serveurs : Ubuntu Server
* Postes clients : Ubuntu Desktop
* Service concerné : serveur web Apache
* Clients utilisé : Lynks
* Contexte : environnement de diagnostic web avec accès aux sites en HTTP

### **Procédure de reproduction**
> Sur un poste client sous Ubuntu, lancer un terminal.
> > Saisir la commande suivante :
`links http://www.woodytoys.lab`
<img width="570" height="251" alt="530697479-992009e2-a2d0-43c3-a182-8eb42f3bc8ea" src="https://github.com/user-attachments/assets/c170b399-8420-4198-a030-ee2da5e48087" />


> La page du site www s’affiche sans problème.
> > Lancer ensuite la commande suivante :
`links http://blog.woodytoys.lab`
<img width="534" height="244" alt="530697354-71795987-db33-4b1b-961d-443055cd9852" src="https://github.com/user-attachments/assets/36b5eb2e-6bcd-4e94-9659-b31e5e1ce98d" />

> La page affichée correspond au site www et non à celle du blog.
### **Résultat constaté**
Le site accessible via blog.woodytoys.lab présente exactement le même contenu que [www.woodytoys.lab](http://www.woodytoys.lab/)
, alors que les adresses sont différentes.

### **Résultat attendu**
L’URL blog.woodytoys.lab devrait afficher une page spécifique, distincte de celle du site www, conformément à la configuration définie dans Apache.

***


## **2. Collecte des symptômes**

### **Outil utilisé** : **`ip a`**

* Machine concernée : serveur web (www)
* But : s’assurer que le serveur web possède une adresse IP valide et correctement configurée.
* Résultat obtenu :
<img width="1144" height="315" alt="530682891-50c97a0a-ab2d-4a34-accc-d472117dcba4" src="https://github.com/user-attachments/assets/aeece668-689d-4174-a5bc-cf747bf1b0b1" />

> Le serveur web est configuré avec l’adresse IP 192.168.0.4.

### **Outil 2** : **`ping`**

* Machine concernée : poste du directeur
* Commande exécutée :
`ping www.woodytoys.lab`
* Résultat attendu :
Réception de réponses ICMP émises par le serveur web.
* Résultat obtenu :
<img width="847" height="223" alt="530677621-3f2b5290-5e48-4768-bb0c-23ba37da1456" src="https://github.com/user-attachments/assets/d92bb620-ecd6-4b2e-bb3b-7660fff0c8ba" />

> Les paquets ICMP sont correctement reçus depuis l’adresse IP du serveur web.

### **Outil 3** : **`netstat -nltp`**
* Machine concernée : serveur web (www)
* Résultat attendu :
Le service Apache doit être à l’écoute sur l’adresse 0.0.0.0, port 80.
* Résultat obtenu :
<img width="1008" height="135" alt="530683440-a8eb32f1-619a-475b-906b-fc79d9325704" src="https://github.com/user-attachments/assets/e0e472c3-5e17-430f-a54e-997bd821483a" />

* tcp6 → Apache est en écoute sur des sockets IPv6 ; grâce à la compatibilité IPv6, cela permet également la prise en charge des connexions IPv4 via l’adresse ::: (équivalent de 0.0.0.0 en IPv4).
* :::80 → le serveur Apache écoute sur l’ensemble des interfaces réseau au port 80 (HTTP).
* :::8000 → le service est également à l’écoute sur le port 8000, généralement utilisé pour des tests ou un service web alternatif.
* LISTEN → le service est actif et prêt à recevoir des connexions entrantes.
* PID 978 / apache2 → le processus apache2 identifié par le PID 978 est responsable de l’écoute des ports mentionnés.

### **Outil 4** : **`Wireshark`**
* Machine concernée : serveur web (www)
* Observation :
<img width="1840" height="847" alt="530692150-9c86cc29-d7a7-4788-b36d-c2e5f8ee7e2c" src="https://github.com/user-attachments/assets/c980dc28-7a46-45d8-8063-64ac7f47ef30" />

* Toutes les requêtes HTTP (Links, auditeurs.labs, blog, etc.) sont envoyées vers le port 80.
* Dans le cas du site blog, le client tente bien d’accéder au service via ce port, mais Apache n’associe pas la requête à blog.woodytoys.lab, car le VirtualHost correspondant est configuré pour écouter sur le port 8000.
<img width="1822" height="423" alt="530685118-20e42551-bd00-460e-b4f9-0c22fdfe747d" src="https://github.com/user-attachments/assets/2886f16d-5aa2-4594-a334-4a9ea122b725" />

* HTTP/1.1 200 OK : la requête a été traitée avec succès par le serveur.
* Server: Apache/2.4.41 (Ubuntu) : indique la version du serveur Apache utilisée.
* Content-Length: 10918 : le serveur renvoie un volume de données conforme au contenu attendu.
* Keep-Alive : la connexion est maintenue ouverte pour permettre d’éventuelles requêtes ultérieures.
* Content-Type: text/html : la réponse contient bien une page HTML.
* Ces éléments confirment que, localement ou depuis une machine résolvant correctement [www.woodytoys.lab](http://www.woodytoys.lab/)
 et blog.woodytoys.lab, les sites sont accessibles et fonctionnels.

### **Outil 5** : **`tail -f /var/log/apache2/error.log`**
* Machine concernée : serveur web (www)
* Résultat obtenu :
<img width="1427" height="77" alt="530687027-ab16d6ae-eb98-439e-938c-cc7c8d84dcd4" src="https://github.com/user-attachments/assets/3ae57ea8-b79e-4e4f-8ae6-36cfd33d204e" />

* Le service Apache démarre sans difficulté.
* Aucune erreur critique n’est détectée.
* La configuration du serveur est considérée comme valide.

### **Outil 6** : **`apache2ctl -S`**
* Machine concernée : serveur web (www)
* Objectif :
Analyser la manière dont Apache sélectionne le site à fournir lorsqu’une requête HTTP est reçue.
* Résultat obtenu :
<img width="1001" height="332" alt="530691482-8f5b0d3d-5cb5-445a-bd28-1928ecd75251" src="https://github.com/user-attachments/assets/dc3d6228-9103-44d9-a39a-f04f87d4eaf4" />

* Le VirtualHost dédié au blog est configuré pour le port 8000.
* Cependant, Apache n’est pas à l’écoute sur ce port, ce qui empêche ce VirtualHost de recevoir la moindre requête.

***
## **3. Identification et description du problème**

> Après analyse des symptômes et des résultats des outils de diagnostic :

* Le site [www.woodytoys.lab](http://www.woodytoys.lab/)
 fonctionne correctement sur le port 80.
* Le site blog.woodytoys.lab est configuré dans Apache pour écouter sur le port 8000, mais Apache n’est pas à l’écoute de ce port.
* Toutes les requêtes HTTP des clients (navigateur ou Links) arrivent sur le port 80, y compris celles destinées au blog.
* Aucun message d’erreur n’apparaît dans les journaux Apache, ce qui indique que le problème est uniquement lié à la configuration du serveur.
* Le blog n’est pas servi correctement parce que le VirtualHost correspondant utilise un port différent (8000) de celui sur lequel les clients envoient leurs requêtes (80).

***

## **4. Proposition de solution**

> Pour résoudre ce problème, il est nécessaire de faire correspondre le VirtualHost du blog à un port sur lequel Apache est à l’écoute et que les clients utilisent :

> > Modifier le fichier de configuration du blog
`(/etc/apache2/sites-available/blog-woodytoys-lab.conf)` :
<img width="877" height="678" alt="530703640-1354e689-4dcc-4260-8776-e34da2f4c05b" src="https://github.com/user-attachments/assets/23e2c9a7-2a90-435c-86b4-389d02fec4ac" />

### **Résultats**

<img width="532" height="169" alt="530704107-3e530e29-4cc6-43bf-823e-fe831dd3d286" src="https://github.com/user-attachments/assets/948f5e8f-f91b-4ad5-8ae8-2ea4cdc11fff" />
