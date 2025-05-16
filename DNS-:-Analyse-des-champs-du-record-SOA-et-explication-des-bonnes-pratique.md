**Section 1 C'est quoi le SOA ?**

# C'est quoi le SOA : 

Le SOA (Start Of Authority), est un type d'enregistrement de ressource qui fournit des informations faisant autorité sur une zone DNS. Celui-ci contient des informations importantes sur un domaine sur lequel il en est responsable.

## Informations qu'il pourrait fournir : 

— Adresse mail de l'administrateur.
- Date de la dernière mise à jour du serveur.
- Temps que le serveur doit attendre entre chaque rafraichissement.

## Où se place généralement un SOA ? 

En règle générale, le SOA se place en haut d'un fichier de zone, et contient différents champs : 

# Example of an SOA record: (Cloudflare)

| Field | Value |
|-------|-------|
| name | example.com |
| record type | SOA |
| MNAME | ns.primaryserver.com |
| RNAME | admin.example.com |
| SERIAL | 1111111111 |
| REFRESH | 86400 |
| RETRY | 7200 |
| EXPIRE | 4000000 |
| TTL | 11200 |

### Explication des différents champs : 

1) _name_ valeur : _example.com_ Champ qui représente le nom du domaine de la zone DNS concerné.
2) _record type_ valeur : _SOA_ Type d'enregistrement DNS.
3) _MNAME_ valeur : _ns.primaryserver.com_ Serveur DNS primaire faisant authorité sur la zone. 
4) _RNAME_ valeur : _admin.example.com_ Email de l'administrateur de la zone (Pourquoi pas de @ voir section Bonnes Pratiques).
5) _SERIAL_ valeur : _1111111111_ Numéro de la version du fichier (Attention à incrémenter à chaque modification).
6) _REFRESH_ valeur : _86400_ Intervalle de temps (en seconde) entre les vérifications de mise à jour du serveur secondaire.
7) _RETRY_ valeur : _7200_ Intervalle de temps (en seconde) entre les rafraichissements en cas d'échec.
8) _EXPIRE_ valeur : _4000000_ Durée en seconde après lesquelles les données sont considérées comme obsolète si le serveur primaire est inaccessible.
9) _TTL_ valeur : _11200_ Durée en seconde de mise en cache négatif (NXDOMAIN).


# Comprendre les enregistrements des ressources DNS : 

## Tout d'abord, qu'est-ce qu'un enregistrement de ressources ? 

C'est une entrée dans un fichier de base de donnée DNS. Cette entrée contient différentes informations telles que : 

- Nom : 1er champ dans l'entrée, il ne peut pas être * NULL *, si le champ est laissé vide, le nom prendra celui de la dernière ressource.
- D'une durée de vie (TTL) : Il spécifie la durée de l'enregistrement, s'il n'est pas précisé, il prendra la valeur par défaut.
- D'un type de donnée spécifique.

Toutes ces données formes sont organisées de manière hiérarchique et constituent le système de nom de domaine (DNS).

Le format d'enregistrement de ressource standard : 

`{name} {ttl} addr-class type d'enregistrement données spécifiques à l'enregistrement`.

## Type d'enregistrement de ressources : (https://techdocs.f5.com/ + Claude pour mise en forme)

| Type d'enregistrement de ressource | Description |
|-----------------------------------|-------------|
| A (Adresse) | Mappe les noms d'hôtes aux adresses IP. |
| CNAME (nom canonique) | Définit un alias d'hôte. |
| MX (échange de courrier) | Identifie où envoyer le courrier pour un nom de domaine donné. |
| NS (serveur de noms) | Identifie les serveurs de noms pour un domaine. |
| PTR (Pointeur) | Mappe les adresses IP aux noms d'hôtes. |
| SOA (Début d'autorité) | Indique qu'un serveur de noms est la meilleure source d'informations pour les données d'une zone ; définit les paramètres par défaut d'une zone. |





**Section 2 : Bonnes Pratiques**



**Section 3 : Sources ** 
 
# Différentes source utilisée : 

- https://www.cloudflare.com/learning/dns/dns-records/dns-soa-record/
- https://fr.wikipedia.org/wiki/SOA_Resource_Record
- https://techdocs.f5.com/kb/en-us/archived_products/3-dns/manuals/product/3dns4_5ref/3dns_resourcerecs.html
