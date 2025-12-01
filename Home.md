# Exercices de troubleshooting DNS1

- **Auteur(s)** : Charlier Thomas  
- **Date** : 25/11/2025  

*GNS3 n’ayant pas accès à Internet, je considérerai qu’une trace Wireshark vers le routeur est un accès Internet réussi.*

---

## 1. Bug Report

Je travaille sur un réseau complet contenant un serveur DHCP utilisant *dhcpd*, un serveur DNS résolveur, un NS interne à l’entreprise, ainsi que deux clients DHCP : Direction et Atelier.

Le client me dit avoir des problèmes de connexion lorsqu’il est connecté dans l’entreprise.

---

## 2. Collecte des symptômes

Depuis le PC Direction, un ping vers 1.1.1.1 réussit car une trace vers le routeur est reçue (rappel : la VM n’a pas d’accès à Internet, un ping ne peut donc pas réellement réussir).

Depuis le PC Direction, je ping **google.com** : ma trace vers le résolveur est bien reçue, mais le résolveur répond « Refused ».  
![capture](https://github.com/thomas40404/Charlier-Thomas-Troubleshooting-ADMIN/blob/main/2_TroubleShooting_DNS/capture_refused.png?raw=true)

Je regarde l’IP du PC Direction et je vois : **192.168.0.10**.

### Liste des outils utilisés

Les outils utilisés pour cette analyse sont :  
Wireshark,  
netstat,  
ping,  
ip a,  
named -g.

---

## 3. Identification et description du problème

Le problème observé est que le résolveur refuse les demandes des clients. Il semblerait que le résolveur n’accepte pas les requêtes provenant de la plage d’adresses IP de la machine.

---

## 4. Proposition de solution

Modifier la plage d’adresses pour que le résolveur accepte les requêtes des clients DNS. Il faut donc aller dans */etc/bind/named.conf* pour vérifier cela.  
![config avant résolution](https://github.com/thomas40404/Charlier-Thomas-Troubleshooting-ADMIN/blob/main/2_TroubleShooting_DNS/config1.png?raw=true)

Nous pouvons voir :

```
allow-recursion {
    192.168.1.0/24;  --> tous les 192.168.1.
    127.0.0.1/32;    --> pour lui-même
};
```

Mais notre client DNS a pour IP **192.168.0.10**, il n’est donc effectivement pas dans le bon réseau.  
Nous pouvons soit aller dans le serveur DHCP pour vérifier les IP qu’il attribue et modifier le serveur DNS pour que cela corresponde exactement, soit mettre quelque chose de plus large comme **192.168.0.0/18**, mais cela englobera beaucoup trop de machines inexistantes.

Je choisis la solution la plus propre et modifie donc le résolveur comme suit :

```
allow-recursion {
    192.168.0.0/24;  --> tous les 192.168.0.
    127.0.0.1/32;    --> pour lui-même
};
```

C’est plus propre, car cela n’accepte que les 254 adresses du réseau réel, et non des milliers de machines inexistantes qui pourraient potentiellement être utilisées par des personnes malveillantes.  
L’IP **192.168.0.10** est donc maintenant prise en compte dans la plage d’adresses autorisée.

### Validation

Je réessaie après le changement et constate que le serveur envoie une requête vers le routeur, ce qui prouve qu’il a accepté la demande (le routeur répond mal car il n’a pas de connexion Internet et ne peut donc pas répondre).  
![trace après résolution](https://github.com/thomas40404/Charlier-Thomas-Troubleshooting-ADMIN/blob/main/2_TroubleShooting_DNS/traceFIn.png?raw=true)

Pour m’en assurer, je ping **www.woodytoys.lab**, et le ping fonctionne bel et bien, ce qui prouve le bon fonctionnement du résolveur et du SOA.  
![capture](https://github.com/thomas40404/Charlier-Thomas-Troubleshooting-ADMIN/blob/main/2_TroubleShooting_DNS/ping%20.png?raw=true)

---
