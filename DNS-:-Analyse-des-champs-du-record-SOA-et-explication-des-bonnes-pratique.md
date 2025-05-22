# DNS : Analyse des champs du record SOA et bonnes pratiques

Rédigé par : Dierickx Simon 
Date de création : 17/05/2025

## Section 1 : Qu'est-ce que le SOA ?

Le SOA (Start Of Authority) est un type d'enregistrement de ressource défini par la RFC 1035 [6] qui fournit des informations faisant autorité sur une zone DNS. Il contient des informations importantes sur un domaine dont il est responsable.

### Informations fournies par le SOA :

- Adresse mail de l'administrateur [9]
- Date de la dernière mise à jour du serveur [6]
- Temps que le serveur doit attendre entre chaque rafraîchissement [5]
- Et d'autres paramètres critiques pour la gestion de la zone [6]

### Placement d'un record SOA

En règle générale, le SOA se place en haut d'un fichier de zone, et doit être unique dans celle-ci [6]. Il contient différents champs structurés.

### Exemple d'un record SOA (Cloudflare)

| Field | Value | Description |
|-------|-------|-------------|
| name | example.com | Nom du domaine de la zone DNS concernée  |
| record type | SOA | Type d'enregistrement DNS (Start of Authority)  |
| MNAME | ns.primaryserver.com | Serveur DNS primaire faisant autorité pour cette zone  |
| RNAME | admin.example.com | Email de l'administrateur (notation sans @ : admin@example.com)  |
| SERIAL | 1111111111 | Numéro de version incrémenté à chaque modification de la zone  |
| REFRESH | 86400 | Intervalle en secondes auquel les serveurs secondaires vérifient les mises à jour  |
| RETRY | 7200 | Intervalle en secondes pour réessayer en cas d'échec de rafraîchissement  |
| EXPIRE | 4000000 | Durée en secondes après laquelle les données sont considérées obsolètes si le serveur primaire est inaccessible  |
| TTL | 11200 | Durée en secondes de mise en cache négative (NXDOMAIN) selon la RFC 2308  |

## Importance du SOA dans la hiérarchie DNS : 

L'enregistrement SOA est essentiel dans la gestion et la propagation d'un DNS efficace [6]. Il coordonne les transferts de zone entre les différents serveurs DNS [7]. Il garantit également la fiabilité et la cohérence sur tous les réseaux [7]. Pour de bonnes performances et une excellente stabilité de votre infrastructure DNS, une bonne mise en place et compréhension du SOA est indispensable [4].

## Représentation du SOA sur le VPS de l'Ephec : 

Notre serveur VPS possède un SOA défini dans notre zone DNS : 

Utilisation de la commande `dig SOA l2-10.ephec-ti.be +short` afin d'obtenir l'enregistrement SOA seulement avec les informations essentielles.

<img width="580" alt="image" src="https://github.com/user-attachments/assets/de47c442-b5b1-4c7b-8391-57a2aa79b22d" />

Utilisation de la commande `dig @8.8.8.8 SOA l2-10.ephec-ti.be` dans le but d'obtenir l'enregistrement SOA mais en utilisant le DNS de Google.

<img width="929" alt="image" src="https://github.com/user-attachments/assets/df25e391-3a7a-4fca-a39c-3739a1014434" />

Plusieurs informations : 

- `Statut : NOERROR` : indique que la requête a bien abouti.
- `Query: 1, Answer: 1` : Indique qu'il y a eu 1 requête et 1 réponse.
- `udp: 512` : Taille des paquets UDP.
- `;; QUESTION SECTION:
;l2-10.ephec-ti.be. IN SOA` : Questionnement au SOA 
- `;; ANSWER SECTION:
l2-10.ephec-ti.be. 3600 IN SOA ns.l2-10.ephec-ti.be. admin.l2-10.ephec-ti.be. 2025040712 3600 1800 604800 86400` : Réponses au SOA. 

On peut également voir l'implémentation du SOA dans notre fichier de zone [4] : 

<img width="513" alt="image" src="https://github.com/user-attachments/assets/d1e08eee-7a0c-4cfd-bc93-1dcaf1fee419" />

## Section 2 : Bonnes Pratiques

### Pourquoi les bonnes pratiques sont-elles importantes ? 

Tout d'abord, le SOA est un élément essentiel dans notre zone DNS [6]. Une bonne maîtrise et un SOA bien organisé permettent de garantir la performance, la fiabilité et la sécurité de votre zone DNS [9].

Les bonnes pratiques sont importantes dans différents domaines tels que : 

- **La résilience** : Permet aux services de continuer en cas de panne temporaire [5].
- **Les performances** : Un SOA bien configuré assure de grandes performances [5]. 
- **La cohérence** : Permet aux potentiels serveurs secondaires de rester synchronisés [7].
- **La sécurité** : Un SOA bien défini assure une certaine protection contre de potentielles attaques [9].
- **Le scaling** : Un SOA correctement configuré facilite l'adaptation dans notre infrastructure DNS sans compromettre les performances [4].
- **La maintenabilité** : Si le SOA est standardisé et bien documenté, cela simplifiera la gestion à long terme [9].

Maintenant, nous allons voir les bonnes pratiques par rapport à chaque champ selon les recommandations RIPE [5] : 

| Champ | Valeur recommandée | Pourquoi le faire | Exemple concret | Risques si mal configuré |
|-------|-------------------|-------------------|-----------------|-------------------------|
| **MNAME** | FQDN du serveur primaire opérationnel [5] | **Sécurité & Maintenabilité** : Identifie clairement l'autorité [9] | `ns1.example.com` plutôt qu'une IP | **Cohérence compromise** : Transferts de zone échouent, confusion hiérarchique |
| **RNAME** | Format : admin.example.com [9] | **Sécurité** : Contact rapide en cas d'incident [9] | `admin.ephec-ti.be` pour admin@ephec-ti.be | **Sécurité** : Impossible de contacter l'admin lors d'attaques DNS |
| **SERIAL** | Format : YYYYMMDDnn [5] | **Cohérence** : Assure la synchronisation [7] | `2025052201` (22 mai 2025, v01) | **Cohérence brisée** : Serveurs secondaires ignorent les mises à jour |
| **REFRESH** | 86400s (zones stables) 3600s (dynamiques) [5] | **Performances & Résilience** : Équilibre charge/fraîcheur [5] | 24h pour zone corporate stable | **Performances** : Trop court = surcharge, trop long = données périmées |
| **RETRY** | 7200s ou 1/3 du REFRESH [5] | **Résilience** : Récupération après panne [5] | 2h de retry si REFRESH = 6h | **Résilience** : Service dégradé prolongé après incident résolu |
| **EXPIRE** | 3600000s (≈41 jours) [5] | **Résilience** : Continuité de service [5] | 41 jours de grâce si serveur primaire down | **Résilience** : Perte totale de résolution DNS si trop court |
| **MINIMUM TTL** | 172800s (48h) zones stables [5] | **Performances & Scaling** : Réduit la charge [8] | 48h de cache pour erreurs NXDOMAIN | **Scaling** : Surcharge due aux requêtes répétées d'enregistrements inexistants |

## Exemple de mauvaises pratiques et leurs conséquences

**MNAME avec des adresses IP au lieu de FQDN** [9] 
- **Exemple :** `MNAME 192.168.1.10` au lieu de `ns1.ephec-ti.be`
- **Conséquence :** Les serveurs secondaire, ne pourront pas résoudre l'aurotité, il y aura un échec des transferts de zones et une confusion dans la hiérarchie DNS (Ils ne sauront plus qui est le primaire parmis tous les serveurs).

**RNAME avec le format email classique**
- **Exemple :** `admin@ephec-ti.be` à la place de `admin.ephec-ti.be`
- **Conséquence :** Selon la RFC le format est invalide, les outils de monitoring pourraient ne pas reconnaitre le contact et donc l'impossibilité de joindre l'administrateur lors d'incidents de sécurité.

**SERIAL jamais incrémenté**
- **Exemple :** Garder le SERIAL 2025010101 durant des mois malgré les modifications
- **Conséquence :** Les serveurs ne détectent pas de changement et se pense synchronisé. Les changements ne sont pas appliqués et les zones sont désynchronisées, il existe donc des incohérences DNS permanentes.

**REFRESH trop élevé pour une zone dynamique**
- **Exemple :** `REFRESH 604800 (7 jours)` pour un site d'e-commerce
- **Conséquence :** Les changements d'IP metteront une semaine à se propager, la perte de client est fortement envisageable du à la durée trop longue et donc la perte de revenu également.  

**RETRY trop court**
- **Exemple :** `RETRY 60 (1 minute)` avec un `REFESH 3600 (1 heure)`
- **Conséquence :** En cas de panne sur le serveur primaire, les serveurs secondaires vont envoyé des requêtes constantes toutes les minutes et vont donc surchargé le réseau.

**EXPIRE trop court également**
- **Exemple :** `EXPIRE 86400 (24h)` au lieu de 41 jours
- **Conséquence :** Si le serveur primaire tombe en panne durant 24 heures, le domaine deviendra complètement innacessible.

**MINIMUM TTL trop élevé**
- **Exemple :** `MINIMUM TTL 604800 (7 jours)`
- **Conséquence :** Un enregistrement peut être supprimé par une erreur d'inaccessibilité durant 7 jours sans avoir de moyen pour vider la cache.

La mise en cache négative, c'est le processus par lequel un serveur DNS mémorise temporairement des réponses d'erreur pour éviter de répéter des requêtes qui n'aboutiront pas.  La durée est déterminée par le minimum entre le champ `MINIMUM` du SOA et le `TTL` du SOA lui-même.

## Section sur la sécurité :

### Quelles sont les différentes menaces pour le DNS : 

**DNS Spoofing [10] :** C'est une attaque qui est de type `Man in the Middle` c'est à dire que l'attaquant intercepte un message et à la place de renvoyé le message, il introduit un virus, ou autre chose et c'est le fait de renvoyé une fausse réponse à une requête. 

--> Pour se protéger, il faut mettre à jour les serveurs DNS , configurer le DNS pour qu'il résolve directement les noms des machines, limiter le cache et le vérifier, ne pas baser de systèmes d'authentifications par le nom de domaine.

**ID Spoofing [11]:** Le but de cette attaque est de s'insérer entre le client et son résolveur. l'attaquant va alors envoyé une fausse réponse DNS en redirigeant le client sur des sites malveillants. Pour celà, l'attquant doit juste intercepté le champ `ID` dans l'entête de la requête. Après ça, il pourra envoyé des réponses falcifiée au client en se faisant passer pour le résolveur.

--> Pour se protéger, il suffit d'utilise des `ID` non prédictibles et d'utiliser un mécanisme de vérification d'authenticité des informations contenues dans le Record DNS grâce au DNSSEC.

**Cache Poisoning [11]:** L'attaque de cache poisoning consiste à injecter de fausses informations sur le résolveur directement. Comme les résolveurs utilisent des caches d'informations, pour économiser sur le trafic, pouvoir compromettre les informations dans la cache, permet d'amplifier l'attaque car ça ne va pas atteindre qu'un seul client mais potentiellement plusieurs.

--> Pour se protéger contre cette attaque, il faut s'assurer que le résolveur ne répondent qu'aux requêtes de clients internes, garder le logiciel à jours pour combler les failles de sécurité. Mettre en place, un système pour vérifier l'authenticité des informations dans le RECORD (DNSSEC)

### La liaison au SOA dans toutes ses attaques : 

## Section Bonus : 

## Les enregistrements de ressources DNS

### Définition d'un enregistrement de ressources

Un enregistrement de ressources est une entrée dans un fichier de base de données DNS [6]. Cette entrée contient différentes informations telles que :

- **Nom** : Premier champ dans l'entrée, il ne peut pas être *NULL* . Si le champ est laissé vide, le nom prendra celui de la dernière ressource.
- **Durée de vie (TTL)** : Spécifie la durée de validité de l'enregistrement dans le cache . S'il n'est pas précisé, il prendra la valeur par défaut.
- **Classe d'adresse** : Généralement "IN" pour Internet .
- **Type d'enregistrement** : Définit le type de données (A, CNAME, MX, etc.) .
- **Données spécifiques** : Dépend du type d'enregistrement .

Toutes ces données sont organisées de manière hiérarchique et constituent le système de noms de domaine (DNS) [6].

### Format standard d'un enregistrement de ressource

`{name} {ttl} addr-class type-enregistrement données-spécifiques` [6]

### Types d'enregistrements de ressources courants

| Type d'enregistrement | Description | Exemple |
|----------------------|-------------|---------|
| A (Adresse) | Mappe les noms d'hôtes aux adresses IP  | `example.com. IN A 192.168.1.1` |
| CNAME (nom canonique) | Définit un alias d'hôte | `www.example.com. IN CNAME example.com.` |
| MX (échange de courrier) | Identifie où envoyer le courrier pour un nom de domaine donné | `example.com. IN MX 10 mail.example.com.` |
| NS (serveur de noms) | Identifie les serveurs de noms pour un domaine  | `example.com. IN NS ns1.example.com.` |
| PTR (Pointeur) | Mappe les adresses IP aux noms d'hôtes  | `1.1.168.192.in-addr.arpa. IN PTR example.com.` |
| SOA (Début d'autorité) | Indique qu'un serveur de noms est la meilleure source d'informations pour les données d'une zone  | `example.com. IN SOA ns1.example.com. admin.example.com. (`<br>`2023050101 ; serial`<br>`86400      ; refresh (1 day)`<br>`7200       ; retry (2 hours)`<br>`3600000    ; expire (41 days)`<br>`172800     ; minimum (2 days)`<br>`)` |

## Conclusion 

En conclusion, le SOA est vraiment très utile dans notre zone DNS, car il permet la communication, la synchronisation entre les serveurs [7], ainsi que la sécurité et la fiabilité [9]. Une bonne compréhension du SOA et la mise en place des bonnes pratiques [5] permet d'avoir de bonnes performances tout en maintenant la stabilité [4].

## Section 3 : Bibliographie 

- [1] ANTHROPIC. (2024). *Claude AI Assistant*. Intelligence artificielle. Anthropic. https://claude.ai/

- [2] CLOUDFLARE. (2024). *DNS SOA record*. Documentation technique. Cloudflare Learning Center. https://www.cloudflare.com/learning/dns/dns-records/dns-soa-record/

- [3] WIKIPÉDIA. (2024). *SOA Resource Record*. Article encyclopédique. Wikimedia Foundation. https://fr.wikipedia.org/wiki/SOA_Resource_Record

- [4] INTERNET SYSTEMS CONSORTIUM. (2024). *BIND 9 Administrator Reference Manual*. Documentation technique. Internet Systems Consortium. https://bind9.readthedocs.io/en/v9.20.8/chapter3.html

- [5] RÉSEAUX IP EUROPÉENS (RIPE). (1994). *Recommended values to be used in the SOA Resource Record*. Document technique RIPE-203. RIPE Network Coordination Centre. https://www.ripe.net/publications/docs/ripe-203/

- [6] MOCKAPETRIS, P. (1987). *Domain names - implementation and specification*. RFC 1035. Internet Engineering Task Force. https://www.ietf.org/rfc/rfc1035.txt

- [7] ELZ, R. et BUSH, R. (1997). *Clarifications to the DNS Specification*. RFC 2181. Internet Engineering Task Force. https://datatracker.ietf.org/doc/html/rfc2181

- [8] ANDREWS, M. et al. (1998). *Negative Caching of DNS Queries (DNS NCACHE)*. RFC 2308. Internet Engineering Task Force. https://datatracker.ietf.org/doc/html/rfc2308

- [9] BARR, D. (1996). *Common DNS Operational and Configuration Errors*. RFC 1912. Internet Engineering Task Force. https://datatracker.ietf.org/doc/html/rfc1912

- [10] VALGASU (2001) *Le DNS Spoofing : Comment ça marche et comment se protéger ?* SecuriteInfo.com. 
https://www.securiteinfo.com/attaques/hacking/dnsspoofing.shtml

- [11] V. Van Den Schriek (----) *Menaces contre le DNS* Ephec.
https://epheclln.github.io/admin-II/th%C3%A9orie/5.2.%20Menaces%20contre%20le%20DNS.html

## Annexe : Utilisation de l'IA dans la réalisation de ce travail

Dans ce travail, j'ai utilisé l'IA claude [1] pour différentes raisons que je vais vous décrire : 

#### Structuration du contenu 

- Il m'a aidé dans l'organisation de mes tableaux et des titres github ainsi que la page.

#### Amélioration linguistique

- Il m'a également aidé dans la reformulation de certaines phrases 
- Correction de la grammaire et de l'orthographe

#### Analyse et synthèse

- Grâce à claude, il m'a permis d'analyser ou corriger ma synthèse afin de proposer de potentielles améliorations.