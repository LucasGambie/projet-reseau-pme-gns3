# Réseau d'une PME sur 2 sites (GNS3)

Projet personnel de conception et de mise en place d'une infrastructure réseau d'entreprise, entièrement virtualisée avec GNS3 : un siège et une agence reliés par un lien WAN, avec segmentation en VLAN et routage dynamique entre les sites.

> **État d'avancement** : le projet est terminé. Les deux sites ont leurs VLAN, sont reliés par OSPF et par un tunnel WireGuard, sortent sur Internet par un NAT au siège, distribuent leurs adresses en DHCP avec un DNS, et filtrent les flux entre VLAN avec des règles iptables. Les configurations survivent à un redémarrage des routeurs. La supervision et la sauvegarde automatisée sont des pistes d'évolution (voir la section « Suite du projet »).

---

## 1. Objectifs

- Concevoir une architecture réseau simple et cohérente pour une petite entreprise sur deux sites
- Segmenter le réseau du siège par service (Direction, Compta/RH, Serveurs) grâce aux VLAN
- Faire communiquer les VLAN entre eux via un routeur
- Relier le siège et l'agence par un lien WAN et mettre en place le routage dynamique (OSPF)
- Donner un accès à Internet aux deux sites par un seul point de sortie (NAT au siège)
- Rendre les configurations persistantes après un redémarrage
- Distribuer les adresses (DHCP) et résoudre les noms (DNS) sur chaque site, avec un serveur léger sur le routeur
- Contrôler les flux entre les VLAN et vers Internet avec des règles de filtrage (iptables)
- Chiffrer la liaison entre les deux sites avec un VPN site à site (WireGuard)
- Documenter chaque étape, avec les tests et les problèmes rencontrés

## 2. Environnement

| Élément | Détail |
|---|---|
| Poste hôte | Windows 11, 16 Go de RAM, processeur à 12 threads |
| Simulateur | GNS3 2.2.61 |
| Hyperviseur | VirtualBox 7.2.20 |
| Serveur GNS3 | GNS3 VM (2 vCPU, 4 Go de RAM), accessible en `192.168.56.101` |
| Routeurs | FRRouting 8.2.2 (images QEMU, Alpine Linux 3.16) |
| Commutateurs | Ethernet switch intégré à GNS3 (VLAN 802.1Q) |
| Postes et serveur | VPCS (PC virtuels légers) |

## 3. Topologie

Équipements :

- `Siege-R1` : routeur du siège
- `Agence-R2` : routeur de l'agence
- `Switch1` (siège) et `Switch2` (agence)
- `NAT1` : nœud NAT de GNS3, qui simule l'accès à Internet, relié à Siege-R1
- Siège : `PC-Direction`, `PC-Compta`, `SRV-1`
- Agence : `PC-Agence1`, `PC-Invite`

![Topologie du projet](captures/11-topologie-cablee.png)

Câblage :

| De | Interface | Vers | Interface |
|---|---|---|---|
| Siege-R1 | eth0 | Agence-R2 | eth0 (lien WAN) |
| Siege-R1 | eth1 | Switch1 | Ethernet0 (trunk) |
| Siege-R1 | eth2 | NAT1 | nat0 (sortie Internet) |
| Switch1 | Ethernet1 | PC-Direction | Ethernet0 |
| Switch1 | Ethernet2 | PC-Compta | Ethernet0 |
| Switch1 | Ethernet3 | SRV-1 | Ethernet0 |
| Agence-R2 | eth1 | Switch2 | Ethernet0 (trunk) |
| Switch2 | Ethernet1 | PC-Agence1 | Ethernet0 |
| Switch2 | Ethernet2 | PC-Invite | Ethernet0 |

## 4. Plan d'adressage

**Lien WAN** : `10.0.0.0/30` (Siege-R1 `10.0.0.1`, Agence-R2 `10.0.0.2`)

**Sortie Internet** : `eth2` de Siege-R1, adresse obtenue en DHCP auprès du nœud NAT de GNS3 (réseau `192.168.42.0/24`, passerelle `192.168.42.1`)

**Siège**

| VLAN | Usage | Réseau | Passerelle | Poste |
|---|---|---|---|---|
| 10 | Direction | 192.168.10.0/24 | 192.168.10.1 | PC-Direction : 192.168.10.10 |
| 20 | Compta / RH | 192.168.20.0/24 | 192.168.20.1 | PC-Compta : 192.168.20.10 |
| 30 | Serveurs | 192.168.30.0/24 | 192.168.30.1 | SRV-1 : 192.168.30.10 |
| 99 | Management | 192.168.99.0/24 | 192.168.99.1 | (prévu, non encore utilisé) |

**Agence**

| VLAN | Usage | Réseau | Passerelle | Poste |
|---|---|---|---|---|
| 10 | Utilisateurs | 192.168.110.0/24 | 192.168.110.1 | PC-Agence1 : 192.168.110.10 |
| 20 | Invités | 192.168.120.0/24 | 192.168.120.1 | PC-Invite : 192.168.120.10 |

Identifiants de routeur OSPF : `1.1.1.1` pour Siege-R1, `2.2.2.2` pour Agence-R2.

## 5. Mise en œuvre

### 5.1 Préparation de l'environnement

1. Installation de GNS3 et de VirtualBox, import de la GNS3 VM, installation de l'appareil FRR 8.2.2 depuis le catalogue GNS3.
2. Désactivation de l'accélération KVM, indisponible sur ce poste (voir la section « Problèmes rencontrés »).

![Interface GNS3 avec la VM connectée](captures/05-gns3-interface.png)

### 5.2 Lien WAN entre les deux routeurs

Configuration de `eth0` sur chaque routeur (`10.0.0.1/30` et `10.0.0.2/30`), puis test de connectivité.

```
configure terminal
interface eth0
ip address 10.0.0.1/30
no shutdown
exit
exit
write memory
```

![Configuration de Siege-R1](captures/09-config-frr1.png)
![Configuration d'Agence-R2](captures/09-config-frr2.png)
![Ping entre les deux routeurs](captures/10-ping-r1-r2.png)

### 5.3 VLAN sur le commutateur du siège

Sur `Switch1` : le port 0 est en mode trunk (`dot1q`) vers le routeur, les ports 1, 2 et 3 sont en mode accès dans les VLAN 10, 20 et 30.

| Port | VLAN | Type | Connecté à |
|---|---|---|---|
| 0 | 1 | dot1q | Siege-R1 |
| 1 | 10 | access | PC-Direction |
| 2 | 20 | access | PC-Compta |
| 3 | 30 | access | SRV-1 |

![VLAN du Switch1](captures/12-vlan-switch1.png)

### 5.4 Routage inter-VLAN du siège (« router on a stick »)

Un seul câble relie le routeur au commutateur. Il est découpé en sous-interfaces, une par VLAN, qui servent de passerelles. Les sous-interfaces VLAN sont créées au niveau Linux du routeur, puis adressées dans FRR.

```
# Dans le shell Linux du routeur
ip link add link eth1 name eth1.10 type vlan id 10
ip link add link eth1 name eth1.20 type vlan id 20
ip link add link eth1 name eth1.30 type vlan id 30
ip link set eth1 up
ip link set eth1.10 up
ip link set eth1.20 up
ip link set eth1.30 up
```

```
# Dans vtysh (configuration FRR)
configure terminal
interface eth1.10
ip address 192.168.10.1/24
exit
interface eth1.20
ip address 192.168.20.1/24
exit
interface eth1.30
ip address 192.168.30.1/24
exit
exit
write memory
```

![Sous-interfaces VLAN sur Siege-R1](captures/13b-vlan-siege-r1.png)
![Configuration de Siege-R1](captures/14-config-siege-r1.png)

### 5.5 Configuration des postes du siège (VPCS)

```
PC-Direction> ip 192.168.10.10 255.255.255.0 192.168.10.1
PC-Compta>    ip 192.168.20.10 255.255.255.0 192.168.20.1
SRV-1>        ip 192.168.30.10 255.255.255.0 192.168.30.1
```

![Configuration de PC-Direction](captures/15a-config-pc-direction.png)

Sur un VPCS, la commande `save` est indispensable après chaque configuration : sans elle, l'adresse est perdue à l'arrêt du poste.

### 5.6 Site de l'agence

L'agence reprend le même principe que le siège, avec deux VLAN.

**Switch2** : le port 0 est en trunk (`dot1q`) vers Agence-R2, le port 1 en accès VLAN 10 (PC-Agence1) et le port 2 en accès VLAN 20 (PC-Invite).

| Port | VLAN | Type | Connecté à |
|---|---|---|---|
| 0 | 1 | dot1q | Agence-R2 |
| 1 | 10 | access | PC-Agence1 |
| 2 | 20 | access | PC-Invite |

![VLAN du Switch2](captures/12-vlan-switch2.png)

**Agence-R2** : sous-interfaces VLAN sur `eth1` (shell Linux), puis adresses et lien WAN dans FRR.

```
# Dans le shell Linux du routeur
ip link add link eth1 name eth1.10 type vlan id 10
ip link add link eth1 name eth1.20 type vlan id 20
ip link set eth1 up
ip link set eth1.10 up
ip link set eth1.20 up
```

```
# Dans vtysh (configuration FRR)
configure terminal
hostname Agence-R2
interface eth0
ip address 10.0.0.2/30
no shutdown
exit
interface eth1.10
ip address 192.168.110.1/24
exit
interface eth1.20
ip address 192.168.120.1/24
exit
end
write memory
```

**Postes de l'agence**

```
PC-Agence1> ip 192.168.110.10 255.255.255.0 192.168.110.1
PC-Invite>  ip 192.168.120.10 255.255.255.0 192.168.120.1
```

![Configuration d'Agence-R2](captures/19-config-agence-r2.png)
![Configuration des postes de l'agence et ping vers leurs passerelles](captures/20-ping-agence.png)

### 5.7 Routage dynamique OSPF

Les deux routeurs annoncent leurs réseaux dans l'aire 0 (backbone). Chaque routeur apprend ainsi les réseaux de l'autre site sans route statique.

```
# Siege-R1
configure terminal
router ospf
 ospf router-id 1.1.1.1
 network 10.0.0.0/30 area 0
 network 192.168.10.0/24 area 0
 network 192.168.20.0/24 area 0
 network 192.168.30.0/24 area 0
end
write memory
```

```
# Agence-R2
configure terminal
router ospf
 ospf router-id 2.2.2.2
 network 10.0.0.0/30 area 0
 network 192.168.110.0/24 area 0
 network 192.168.120.0/24 area 0
end
write memory
```

Vérification sur Siege-R1 : `show ip ospf neighbor` montre le voisin `2.2.2.2` à l'état `Full`, et `show ip route ospf` contient deux routes apprises via `10.0.0.2` (réseaux `192.168.110.0/24` et `192.168.120.0/24`).

![Voisin OSPF et routes apprises sur Siege-R1](captures/21-ospf.png)

### 5.8 Persistance des configurations

**Le problème.** Après une fermeture de GNS3, les routeurs sont revenus à zéro : plus de sous-interfaces VLAN, plus d'adresses, plus d'OSPF. Il y avait deux causes :

- Les **sous-interfaces VLAN** créées avec `ip link` sont gérées par Linux, qui ne les conserve pas après un redémarrage.
- La **configuration FRR** (adresses, OSPF) n'est conservée que si elle a été enregistrée avec `write memory`. Elle est alors écrite dans `/etc/frr/frr.conf`.

**La solution.** Alpine Linux exécute au démarrage les scripts présents dans `/etc/local.d/`. Sur chaque routeur, un script `vlan.start` recrée les sous-interfaces. Exemple pour Siege-R1 (Agence-R2 n'a que les VLAN 10 et 20) :

```
mkdir -p /etc/local.d
cat > /etc/local.d/vlan.start << 'EOF'
#!/bin/sh
ip link set eth1 up
ip link add link eth1 name eth1.10 type vlan id 10
ip link add link eth1 name eth1.20 type vlan id 20
ip link add link eth1 name eth1.30 type vlan id 30
ip link set eth1.10 up
ip link set eth1.20 up
ip link set eth1.30 up
EOF
chmod +x /etc/local.d/vlan.start
rc-update add local default
```

La configuration FRR est ensuite enregistrée avec `write memory` dans vtysh, puis `sync` dans le shell Linux pour forcer l'écriture sur le disque.

![Script de démarrage vlan.start](captures/23-persistance-script-vlan.png)

**Vérification.** Chaque routeur a été arrêté puis relancé : les sous-interfaces reviennent toutes seules, la configuration FRR est rechargée et OSPF repasse à l'état `Full`.

![Interfaces et voisin OSPF après redémarrage](captures/24-apres-redemarrage.png)

**Sauvegarde dans le dépôt.** Les configurations sont copiées dans le dossier `configs/` :

| Fichier | Contenu |
|---|---|
| `siege-r1-frr.conf` | Configuration FRR de Siege-R1 |
| `siege-r1-vlan.start` | Script de démarrage des sous-interfaces VLAN de Siege-R1 |
| `siege-r1-nat.start` | Script de démarrage du NAT de Siege-R1 (adresse DHCP et règle `iptables`) |
| `agence-r2-frr.conf` | Configuration FRR d'Agence-R2 |
| `agence-r2-vlan.start` | Script de démarrage d'Agence-R2 |
| `siege-r1-dnsmasq.conf` | Configuration DHCP et DNS de Siege-R1 (voir 5.10) |
| `agence-r2-dnsmasq.conf` | Configuration DHCP et DNS d'Agence-R2 (voir 5.10) |
| `siege-r1-firewall.start` | Règles de filtrage de Siege-R1 (voir 5.11, version avec VPN en 5.12) |
| `agence-r2-firewall.start` | Règles de filtrage d'Agence-R2 (voir 5.11, version avec VPN en 5.12) |
| `siege-r1-wg0.conf` | Configuration WireGuard de Siege-R1 (clé privée remplacée par un texte, voir 5.12) |
| `agence-r2-wg0.conf` | Configuration WireGuard d'Agence-R2 (clé privée remplacée par un texte, voir 5.12) |
| `siege-r1-vpn.start` | Démarrage du tunnel au boot de Siege-R1 |
| `agence-r2-vpn.start` | Démarrage du tunnel au boot d'Agence-R2 |

### 5.9 NAT et accès à Internet

Un seul point de sortie vers Internet, au siège, est utilisé par les deux sites, comme dans une vraie PME.

**1. Nœud NAT dans GNS3.** Le nœud `NAT1` est relié à `eth2` de Siege-R1. Il joue le rôle de box Internet et distribue une adresse en DHCP.

**2. Adresse et NAT sur Siege-R1.** Sous Linux, `udhcpc` récupère l'adresse et la route par défaut, et `iptables` masque les adresses privées derrière celle de `eth2` :

```
ip link set eth2 up
udhcpc -i eth2
iptables -t nat -A POSTROUTING -o eth2 -j MASQUERADE
```

**3. Persistance.** Comme pour les VLAN, ces commandes sont mises dans un script de démarrage `/etc/local.d/nat.start`, que le service `local` exécute à chaque boot. Le test `iptables -C` évite d'ajouter la règle en double :

```
#!/bin/sh
ip link set eth2 up
udhcpc -i eth2 -b
iptables -t nat -C POSTROUTING -o eth2 -j MASQUERADE 2>/dev/null || iptables -t nat -A POSTROUTING -o eth2 -j MASQUERADE
```

![Adresse, route par défaut et règle NAT sur Siege-R1](captures/25-nat-siege-r1.png)

**4. Route par défaut vers l'agence.** Siege-R1 annonce sa route par défaut en OSPF, et Agence-R2 l'apprend automatiquement :

```
router ospf
 default-information originate
```

Sur Agence-R2, `show ip route` contient alors `O>* 0.0.0.0/0 via 10.0.0.1`.

![Route par défaut apprise en OSPF sur Agence-R2](captures/26-route-defaut-agence.png)

**5. Tests.** Un poste du siège (SRV-1) et un poste de l'agence (PC-Agence1) joignent `8.8.8.8`. Sur Siege-R1, les compteurs de la règle `MASQUERADE` augmentent à chaque ping, ce qui prouve que le NAT traite bien les paquets des réseaux privés. Le NAT a aussi été vérifié après un redémarrage de Siege-R1.

![Ping vers Internet depuis SRV-1](captures/27-ping-internet-srv1.png)
![Ping vers Internet depuis PC-Agence1 et compteurs du NAT](captures/28-ping-internet-agence.png)

### 5.10 DHCP et DNS

Chaque routeur sert de serveur DHCP et DNS pour son site avec **dnsmasq**, un petit service léger adapté à ce type de maquette. Le VLAN 30 (serveurs) n'est pas concerné : SRV-1 garde son adresse fixe `192.168.30.10`. Les postes des VLAN 10 et 20 passent en DHCP : les adresses `.10` du plan d'adressage ne servent plus que de configuration de départ.

**1. Plages d'adresses.** Les premières adresses (de `.1` à `.99`) restent libres pour les équipements à adresse fixe.

| Site | VLAN | Plage DHCP | Passerelle et DNS |
|---|---|---|---|
| Siège | 10 | 192.168.10.100 à .200 | 192.168.10.1 |
| Siège | 20 | 192.168.20.100 à .200 | 192.168.20.1 |
| Agence | 10 | 192.168.110.100 à .200 | 192.168.110.1 |
| Agence | 20 | 192.168.120.100 à .200 | 192.168.120.1 |

**2. Installation et configuration.** Sur chaque routeur, dnsmasq est installé avec `apk add dnsmasq`, puis configuré dans `/etc/dnsmasq.conf` (voir `configs/siege-r1-dnsmasq.conf` et `configs/agence-r2-dnsmasq.conf`). Extrait pour Agence-R2 :

```
interface=eth1.10
interface=eth1.20
bind-dynamic

no-resolv
server=8.8.8.8

dhcp-range=set:vlan10,192.168.110.100,192.168.110.200,255.255.255.0,12h
dhcp-range=set:vlan20,192.168.120.100,192.168.120.200,255.255.255.0,12h

dhcp-option=tag:vlan10,option:router,192.168.110.1
dhcp-option=tag:vlan10,option:dns-server,192.168.110.1
dhcp-option=tag:vlan20,option:router,192.168.120.1
dhcp-option=tag:vlan20,option:dns-server,192.168.120.1
```

- `interface` limite dnsmasq aux sous-interfaces des VLAN d'utilisateurs, et `bind-dynamic` lui permet de démarrer même si une sous-interface n'est pas encore montée.
- `no-resolv` et `server=8.8.8.8` : les requêtes DNS des clients sont relayées vers `8.8.8.8` sans dépendre du fichier `/etc/resolv.conf` du routeur (voir la section 7).
- Chaque `dhcp-option` indique aux clients la passerelle et le serveur DNS, c'est-à-dire le routeur lui-même.

**3. Démarrage automatique.** Le service est vérifié avec `dnsmasq --test`, puis démarré et activé au boot :

```
dnsmasq --test
rc-service dnsmasq start
rc-update add dnsmasq default
sync
```

![dnsmasq sur Siege-R1](captures/29-dnsmasq-siege-r1.png)
![dnsmasq sur Agence-R2](captures/30-dnsmasq-agence-r2.png)

**4. Tests.** Sur un poste VPCS, `ip dhcp` récupère l'adresse, puis `ping google.com` vérifie à la fois la résolution de noms et la sortie sur Internet.

![DHCP et DNS sur PC-Compta](captures/31-dhcp-dns-pc-compta.png)
![DHCP et DNS sur PC-Agence1](captures/32-dhcp-dns-pc-agence1.png)
![DHCP et DNS sur PC-Invite](captures/33-dhcp-dns-pc-invite.png)

**5. Après redémarrage.** Les deux routeurs ont été redémarrés : dnsmasq repart tout seul (`rc-status` affiche `started`), la configuration de Siege-R1 contient toujours `no-resolv` et `server=8.8.8.8` (capture ci-dessous), et les postes obtiennent à nouveau une adresse et résolvent les noms.

![Siege-R1 après redémarrage](captures/34-apres-redemarrage-siege-r1.png)

### 5.11 Filtrage entre VLAN (ACL)

Les routeurs sont des Alpine Linux : il n'y a pas d'ACL « à la Cisco », le filtrage se fait avec **iptables**, sur la chaîne `FORWARD`, qui contient le trafic traversant le routeur. Le trafic destiné au routeur lui-même (DHCP, DNS) passe par une autre chaîne (`INPUT`) et n'est donc pas touché par ces règles.

> Cette section décrit la **première version** des règles, avant le VPN. À l'étape 5.12, le trafic de l'agence arrive par le tunnel `wg0` au lieu de `eth0` : les scripts `firewall.start` sont alors mis à jour (version finale dans la section 5.12).

**1. La politique.**

| Source | Peut atteindre | Bloqué |
|---|---|---|
| Direction (VLAN 10 siège) | Tout : Compta, Serveurs, agence, Internet | Rien |
| Compta (VLAN 20 siège) | Serveurs, Internet | Direction |
| Serveurs (VLAN 30) | Internet | Connexions initiées vers Direction et Compta |
| Agence1 (VLAN 10 agence) | Serveurs du siège, Internet | Direction et Compta |
| Invités (VLAN 20 agence) | Internet seulement | Tous les réseaux internes (siège et agence) |

**2. Les principes.**

- La première règle laisse passer les **réponses aux connexions déjà autorisées** (`ESTABLISHED,RELATED`). Elle est indispensable : sans elle, un ping autorisé n'aurait jamais de réponse. C'est ce qui rend le filtrage « à état » : la Direction peut joindre la Compta, mais la Compta ne peut pas ouvrir de connexion vers la Direction.
- Les règles sont lues **dans l'ordre**, de haut en bas, et la première qui correspond s'applique. L'ordre compte donc.
- La politique par défaut de la chaîne reste `ACCEPT`, et le blocage est une règle `DROP` explicite placée en dernier. En cas d'erreur de configuration, `iptables -F FORWARD` remet la chaîne à zéro sans perdre l'accès aux routeurs.

**3. Les règles de Siege-R1.** Le siège décide pour ses VLAN, pour les serveurs et pour le trafic qui arrive de l'agence (`eth0`). `eth2` est la sortie Internet.

```
iptables -F FORWARD
iptables -A FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
iptables -A FORWARD -i eth1.10 -j ACCEPT
iptables -A FORWARD -i eth1.20 -d 192.168.30.0/24 -j ACCEPT
iptables -A FORWARD -i eth1.20 -o eth2 -j ACCEPT
iptables -A FORWARD -i eth1.30 -o eth2 -j ACCEPT
iptables -A FORWARD -i eth0 -s 10.0.0.2 -o eth2 -j ACCEPT
iptables -A FORWARD -i eth0 -s 192.168.110.0/24 -d 192.168.30.0/24 -j ACCEPT
iptables -A FORWARD -i eth0 -s 192.168.110.0/24 -o eth2 -j ACCEPT
iptables -A FORWARD -i eth0 -s 192.168.120.0/24 -o eth2 -j ACCEPT
iptables -A FORWARD -j DROP
```

- `eth1.10` : la Direction peut tout faire.
- `eth1.20` : la Compta n'atteint que les serveurs (`192.168.30.0/24`) et Internet.
- `eth1.30` : les serveurs ne sortent que vers Internet.
- `eth0` : le trafic venant de l'agence. Agence-R2 lui-même (`10.0.0.2`) peut sortir, par exemple pour ses mises à jour. Les utilisateurs de l'agence (`192.168.110.0/24`) joignent les serveurs et Internet, et les invités (`192.168.120.0/24`) Internet seulement.

**4. Les règles d'Agence-R2.** L'agence isole ses invités, le reste est filtré au siège.

```
iptables -F FORWARD
iptables -A FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
iptables -A FORWARD -i eth1.20 -d 192.168.0.0/16 -j DROP
iptables -A FORWARD -i eth1.20 -d 10.0.0.0/30 -j DROP
iptables -A FORWARD -i eth1.20 -o eth0 -j ACCEPT
iptables -A FORWARD -i eth1.10 -j ACCEPT
iptables -A FORWARD -i eth0 -j ACCEPT
iptables -A FORWARD -j DROP
```

- Les deux règles `DROP` sur `eth1.20` interdisent aux invités tous les réseaux internes (`192.168.0.0/16`, qui couvre le siège et l'agence) ainsi que le lien WAN. Elles sont placées **avant** la règle qui autorise la sortie, sinon elles ne serviraient à rien.
- Les invités ne peuvent ensuite sortir que vers le siège (`eth0`), qui les envoie vers Internet.
- Le trafic des utilisateurs de l'agence (`eth1.10`) est accepté ici et filtré ensuite par Siege-R1. Le trafic qui arrive du siège (`eth0`) est accepté ici car il a déjà été filtré là-bas.

**5. Persistance.** Les règles iptables sont en mémoire et disparaissent au redémarrage. Comme pour les VLAN et le NAT, elles sont posées au démarrage par un script `/etc/local.d/firewall.start` (voir `configs/siege-r1-firewall.start` et `configs/agence-r2-firewall.start`). Il commence par `iptables -F FORWARD`, ce qui permet de le relancer à la main sans créer de doublons.

```
cat > /etc/local.d/firewall.start << 'EOF'
#!/bin/sh
iptables -F FORWARD
(les règles du routeur, voir ci-dessus, sans la première ligne)
EOF
chmod +x /etc/local.d/firewall.start
/etc/local.d/firewall.start
iptables -L FORWARD -n -v --line-numbers
sync
```

![Pose des règles sur Siege-R1](captures/36-acl-siege-r1-regles.png)

**6. Tests.** Les tests sont résumés dans la section 6. Les compteurs montrent que les règles `DROP` sont bien celles qui bloquent le trafic interdit.

![PC-Compta : Internet et serveurs OK, Direction bloquée](captures/37-acl-pc-compta.png)
![SRV-1 : Internet OK, Direction et Compta bloquées](captures/38-acl-srv1.png)
![Compteurs de Siege-R1, DROP supérieur à 0](captures/39-acl-compteurs-siege-r1.png)
![PC-Invite : Internet seulement](captures/40-acl-pc-invite.png)
![PC-Agence1 : Internet et serveurs, Direction et Compta bloquées](captures/41-acl-pc-agence1.png)
![Compteurs d'Agence-R2, DROP des invités supérieur à 0](captures/42-acl-compteurs-agence-r2.png)

**7. Après redémarrage.** Les deux routeurs ont été redémarrés : `firewall.start` recharge automatiquement les 10 règles de Siege-R1 et les 7 règles d'Agence-R2, avec les compteurs repartis à zéro.

![Siege-R1 après redémarrage](captures/43-acl-apres-redemarrage-siege-r1.png)
![Agence-R2 après redémarrage](captures/44-acl-apres-redemarrage-agence-r2.png)

### 5.12 VPN site à site (WireGuard)

Le lien entre les deux sites (`10.0.0.0/30`) transporte jusqu'ici le trafic en clair. Un tunnel **WireGuard** le chiffre. WireGuard est léger, présent dans le noyau d'Alpine (module `wireguard`) et se configure avec un seul petit fichier par routeur.

**1. Plan du tunnel.**

| Élément | Siege-R1 | Agence-R2 |
|---|---|---|
| Adresse du tunnel (`wg0`) | `10.10.10.1/30` | `10.10.10.2/30` |
| Port d'écoute | UDP 51820 | UDP 51820 |
| Adresse de l'autre bout (`Endpoint`) | `10.0.0.2:51820` | `10.0.0.1:51820` |

**2. Choix de conception : tunnel complet pour l'agence.** Tout le trafic de l'agence (réseaux du siège et Internet) passe par le tunnel. Le lien `eth0` ne sert plus qu'à transporter le tunnel lui-même et l'OSPF. Ce choix évite un problème de chemin aller/retour rencontré lors des essais (voir la section 7) et empêche de contourner le chiffrement.

**3. Installation et clés.** Sur chaque routeur, `wireguard-tools` est installé puis une paire de clés est générée. La clé privée reste sur le routeur, seule la clé publique est copiée sur l'autre.

```
apk add wireguard-tools
mkdir -p /etc/wireguard
cd /etc/wireguard
umask 077
wg genkey | tee siege-r1.key | wg pubkey > siege-r1.pub
```

![Installation et clés de Siege-R1](captures/45-vpn-cles-siege-r1.png)

**4. Configuration.** Le fichier `/etc/wireguard/wg0.conf` est créé sur chaque routeur. La clé privée y est insérée par une commande (`$(cat siege-r1.key)`), sans jamais s'afficher à l'écran, et le fichier est protégé par `chmod 600`. Dans le dépôt, les fichiers `configs/*-wg0.conf` contiennent un texte à la place de la clé privée : **aucune clé privée n'est publiée**.

Siege-R1 :

```
[Interface]
Address = 10.10.10.1/30
ListenPort = 51820
PrivateKey = <clé privée de Siege-R1>

[Peer]
PublicKey = RSRUpwD54e6Bwg3QY3D/WpPQyeWZEBVHS9WQLctI+SE=
Endpoint = 10.0.0.2:51820
AllowedIPs = 10.10.10.2/32, 192.168.110.0/24, 192.168.120.0/24
```

Agence-R2 :

```
[Interface]
Address = 10.10.10.2/30
ListenPort = 51820
PrivateKey = <clé privée d'Agence-R2>
Table = off
PostUp = ip route add 192.168.10.0/24 dev wg0
PostUp = ip route add 192.168.20.0/24 dev wg0
PostUp = ip route add 192.168.30.0/24 dev wg0
PostUp = ip route add default dev wg0 metric 5

[Peer]
PublicKey = nS5KpW8shIctvyfG4UW4GjTf7HzDNUXjYbKGNQbonHU=
Endpoint = 10.0.0.1:51820
AllowedIPs = 0.0.0.0/0
```

- `AllowedIPs` indique quelles adresses sont acceptées depuis le tunnel et lui sont envoyées. Au siège, ce sont les réseaux de l'agence. À l'agence, c'est tout (`0.0.0.0/0`), puisque tout passe par le siège.
- `Table = off` : `wg-quick` n'ajoute pas ses propres routes, on les ajoute à la main avec les `PostUp`. La route par défaut via `wg0` a une métrique de 5, plus basse que celle de l'OSPF (20), donc elle est préférée. Le trafic vers `10.0.0.1` (le tunnel lui-même) reste sur `eth0`, car la route directe `10.0.0.0/30` est plus précise que la route par défaut.

![wg0.conf de Siege-R1 (sans la clé privée)](captures/46-vpn-wg0-conf-siege-r1.png)
![wg0.conf d'Agence-R2 (sans la clé privée)](captures/47-vpn-wg0-conf-agence-r2.png)

**5. Montée du tunnel.** `wg-quick up wg0` sur chaque routeur, puis `wg show`. La ligne `latest handshake` prouve que les deux routeurs se sont reconnus avec leurs clés, et `ip route get` vérifie le chemin emprunté : Internet part par `wg0`, le tunnel lui-même par `eth0`.

![Tunnel monté sur Siege-R1](captures/48-vpn-tunnel-siege-r1.png)
![Tunnel monté sur Agence-R2](captures/49-vpn-tunnel-agence-r2.png)

**6. Premier essai et diagnostic.** Avec une première version du tunnel (seulement les réseaux du siège dans le tunnel), les postes de l'agence n'atteignaient plus Internet. Les captures ci-dessous montrent le diagnostic, expliqué dans la section 7.

![Internet en timeout depuis PC-Agence1](captures/50-vpn-probleme-pc-agence1.png)
![Diagnostic sur Siege-R1](captures/51-vpn-diagnostic-siege-r1.png)
![Filtre de chemin inverse (rp_filter)](captures/52-vpn-diagnostic-rp-filter.png)

**7. Adaptation des ACL.** Le trafic de l'agence arrive maintenant par `wg0` : les règles de la section 5.11 sont remplacées. Deux changements : les règles `eth0` pour l'agence sont remplacées par des règles `wg0`, de sorte que l'accès aux serveurs ne passe plus jamais en clair, et le réseau du tunnel (`10.10.10.0/30`) est interdit aux invités.

Siege-R1 (10 règles) :

```
iptables -F FORWARD
iptables -A FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
iptables -A FORWARD -i eth1.10 -j ACCEPT
iptables -A FORWARD -i eth1.20 -d 192.168.30.0/24 -j ACCEPT
iptables -A FORWARD -i eth1.20 -o eth2 -j ACCEPT
iptables -A FORWARD -i eth1.30 -o eth2 -j ACCEPT
iptables -A FORWARD -i wg0 -s 10.10.10.2 -o eth2 -j ACCEPT
iptables -A FORWARD -i wg0 -s 192.168.110.0/24 -d 192.168.30.0/24 -j ACCEPT
iptables -A FORWARD -i wg0 -s 192.168.110.0/24 -o eth2 -j ACCEPT
iptables -A FORWARD -i wg0 -s 192.168.120.0/24 -o eth2 -j ACCEPT
iptables -A FORWARD -j DROP
```

Agence-R2 (8 règles) :

```
iptables -F FORWARD
iptables -A FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
iptables -A FORWARD -i eth1.20 -d 192.168.0.0/16 -j DROP
iptables -A FORWARD -i eth1.20 -d 10.0.0.0/30 -j DROP
iptables -A FORWARD -i eth1.20 -d 10.10.10.0/30 -j DROP
iptables -A FORWARD -i eth1.20 -o wg0 -j ACCEPT
iptables -A FORWARD -i eth1.10 -j ACCEPT
iptables -A FORWARD -i wg0 -j ACCEPT
iptables -A FORWARD -j DROP
```

![Règles de Siege-R1 avec le VPN](captures/53-vpn-acl-siege-r1.png)
![Règles d'Agence-R2 avec le VPN](captures/54-vpn-acl-agence-r2.png)

**8. Tests.** Les résultats sont résumés dans la section 6.

![PC-Direction vers PC-Agence1 et Internet](captures/55-vpn-test-pc-direction.png)
![PC-Agence1 : Internet et serveurs, Direction bloquée](captures/56-vpn-test-pc-agence1.png)
![PC-Invite : Internet](captures/57-vpn-test-pc-invite.png)

**9. Persistance.** Le tunnel est monté au démarrage par `/etc/local.d/vpn.start` (voir `configs/siege-r1-vpn.start` et `configs/agence-r2-vpn.start`). Les scripts de `local.d` s'exécutent dans l'ordre alphabétique, donc après `firewall.start` et `vlan.start`.

```
#!/bin/sh
modprobe wireguard
wg show wg0 > /dev/null 2>&1 || wg-quick up wg0
```

Après un redémarrage des deux routeurs, `wg0`, les règles et la route par défaut de l'agence sont rechargés, et le tunnel se rétablit dès que du trafic passe.

![Siege-R1 après redémarrage](captures/58-vpn-apres-redemarrage-siege-r1.png)
![Agence-R2 après redémarrage](captures/59-vpn-apres-redemarrage-agence-r2.png)
![Handshake et compteurs après redémarrage](captures/60-vpn-handshake-siege-r1.png)

## 6. Tests et validation

| Test | Résultat |
|---|---|
| Siege-R1 vers Agence-R2 (`10.0.0.2`) | OK, environ 2 ms |
| PC-Direction vers sa passerelle (`192.168.10.1`) | OK, TTL 64 |
| PC-Direction vers PC-Compta (`192.168.20.10`) | OK, TTL 63 |
| PC-Direction vers SRV-1 (`192.168.30.10`) | OK, TTL 63 |
| SRV-1 vers sa passerelle (`192.168.30.1`) | OK, TTL 64 |
| SRV-1 vers PC-Agence1 (`192.168.110.10`) | OK, TTL 62 |
| SRV-1 vers PC-Invite (`192.168.120.10`) | OK, TTL 62 |
| Voisin OSPF `2.2.2.2` depuis Siege-R1 | État `Full` |
| Siege-R1 vers `8.8.8.8` et `google.com` | OK (la résolution de nom fonctionne) |
| SRV-1 vers `8.8.8.8` | OK, TTL 60 |
| PC-Agence1 vers `8.8.8.8` | OK, TTL 58 |
| Route par défaut `0.0.0.0/0` sur Agence-R2 | Apprise en OSPF via `10.0.0.1` |
| Compteurs de la règle `MASQUERADE` | Augmentent à chaque ping des postes (siège et agence) |
| PC-Compta : `ip dhcp` puis `ping google.com` | Adresse `192.168.20.161`, DNS `192.168.20.1`, ping OK |
| PC-Agence1 : `ip dhcp` puis `ping google.com` | Adresse `192.168.110.163`, DNS `192.168.110.1`, ping OK |
| PC-Invite : `ip dhcp` puis `ping google.com` | Adresse `192.168.120.164`, DNS `192.168.120.1`, ping OK |
| DHCP et DNS sur les 4 postes après redémarrage des routeurs | OK |
| Tous les tests après redémarrage des routeurs | OK |
| ACL : PC-Direction vers `google.com`, SRV-1 et PC-Compta | OK, la Direction atteint tout |
| ACL : PC-Compta vers `google.com` et SRV-1 | OK |
| ACL : PC-Compta vers PC-Direction | Timeout, bloqué par Siege-R1 |
| ACL : SRV-1 vers `8.8.8.8` | OK |
| ACL : SRV-1 vers PC-Direction et PC-Compta | Timeout, bloqué par Siege-R1 |
| ACL : PC-Agence1 vers `google.com` et SRV-1 | OK, TTL 62 vers SRV-1 |
| ACL : PC-Agence1 vers PC-Direction et PC-Compta | Timeout, bloqué par Siege-R1 |
| ACL : PC-Invite vers `google.com` | OK |
| ACL : PC-Invite vers SRV-1, PC-Agence1 et PC-Direction | Timeout, bloqué par Agence-R2 |
| Compteurs des règles `DROP` | Siege-R1 : 20 paquets bloqués (règle 10). Agence-R2 : 30 paquets bloqués (règle 2) |
| Règles iptables après redémarrage des routeurs | Rechargées par `firewall.start` (10 règles sur Siege-R1, 7 sur Agence-R2) |
| VPN : `ping 10.10.10.1` depuis Agence-R2 | OK, handshake WireGuard établi |
| VPN : `ip route get` sur Agence-R2 | Internet par `wg0`, tunnel (`10.0.0.1`) par `eth0` |
| VPN : PC-Agence1 vers `google.com` et SRV-1 | OK, par le tunnel |
| VPN : PC-Agence1 vers PC-Direction | Timeout, bloqué par Siege-R1 |
| VPN : PC-Direction vers PC-Agence1 et `google.com` | OK, TTL 62 vers l'agence |
| VPN : PC-Compta vers PC-Agence1 | Timeout, bloqué par Siege-R1 |
| VPN : PC-Invite vers `google.com` | OK |
| VPN : redémarrage des deux routeurs | `wg0`, règles et route par défaut rechargés, handshake établi, tests OK |

Le TTL de 64 vers la passerelle puis de 63 vers un autre VLAN montre que les paquets traversent un routeur : le routage entre VLAN fonctionne. Le TTL de 62 vers l'agence montre qu'ils en traversent deux (Siege-R1 puis Agence-R2) : le routage entre les deux sites fonctionne.

![Pings de PC-Direction vers sa passerelle et les autres VLAN](captures/16-routage-inter-vlan.png)
![Ping du siège vers l'agence](captures/22-ping-siege-agence.png)

## 7. Problèmes rencontrés et solutions

| Problème | Cause | Solution |
|---|---|---|
| Les routeurs refusaient de démarrer (« KVM acceleration cannot be used ») | Pas d'accélération matérielle KVM dans la GNS3 VM | Ajout de `enable_kvm = False` dans la section `[Qemu]` de `/opt/gns3/server/gns3_server.conf`, puis redémarrage de la VM |
| Console de routeur vide ou sans réponse | Le client console par défaut ne s'ouvrait pas correctement | Activation du client Telnet de Windows et connexion avec `telnet 192.168.56.101 <port>` |
| GNS3 gelé, VM plantée (`soft lockup`) | Émulation sans KVM trop gourmande, avec plusieurs équipements démarrés en même temps | Passage de la VM à 4 vCPU, démarrage des routeurs un par un, fermeture des applications gourmandes sous Windows |
| Commande `start-shell` inconnue dans FRR | Cette version de l'appareil ne la fournit pas | Accès au shell Linux avec `exit` depuis vtysh, retour avec la commande `vtysh` |
| Configuration des routeurs perdue après la fermeture de GNS3 | Sous-interfaces VLAN non persistantes et configuration FRR non enregistrée | Scripts de démarrage `/etc/local.d/vlan.start` et `write memory` (voir 5.8) |
| `frr.conf` vide après un arrêt brutal de la GNS3 VM | Le fichier n'avait pas été écrit sur le disque avant le plantage | Restauration depuis la copie de secours `frr.conf.sav` créée par FRR, puis `write memory` et `sync` |
| « Address already in use » sur le port de console d'un routeur | Processus bloqué dans la GNS3 VM figée, qui gardait le port occupé | Arrêt propre de la GNS3 VM puis redémarrage, et démarrage des routeurs un par un |
| Console d'un routeur qui se ferme en boucle, port 5000 injoignable en `telnet` | Le serveur GNS3 ne relançait plus correctement la console du nœud | Fermeture puis relance de GNS3, qui a rétabli la console. Un `ping` de la GNS3 VM permet de vérifier qu'elle répond |
| Pas de résolution de noms sur Siege-R1 alors que le ping vers `8.8.8.8` fonctionnait | `/etc/resolv.conf` vide, donc dnsmasq n'avait aucun serveur DNS vers qui relayer | Ajout de `no-resolv` et `server=8.8.8.8` dans `dnsmasq.conf` : le DNS des clients ne dépend plus de `resolv.conf`. Après redémarrage, `udhcpc` remplit `resolv.conf` tout seul avec le DNS du nœud NAT |
| GNS3 VM figée (`rcu_preempt kthread starved`) puis un routeur en `kernel panic` au démarrage (« IO-APIC + timer doesn't work ») | Hôte saturé, le noyau n'obtenait plus assez de temps CPU pour initialiser son timer | Arrêt propre des nœuds et de la GNS3 VM, passage de la VM de 4 à 2 vCPU, redémarrage des nœuds un par un |
| Après la pose des ACL, PC-Direction ne résolvait pas `google.com` (DNS vide) et ses pings vers PC-Compta et SRV-1 étaient en timeout | Le poste avait perdu son bail DHCP, et PC-Compta (même problème) et SRV-1 n'étaient pas démarrés. Ce n'était pas l'ACL : la Direction a le droit de tout atteindre | `ip dhcp` sur les postes concernés, démarrage des machines manquantes, puis nouveaux tests |
| Premier `ping google.com` en échec sur PC-Invite (« Cannot resolve »), puis quelques timeouts passagers sur PC-Compta, qui disparaissent d'eux-mêmes | Pas une règle ACL, puisque les règles bloquent toujours de la même façon. Cause probable : requête DNS partie avant la résolution ARP de la passerelle, ou charge passagère de la GNS3 VM (non confirmé) | Nouvel essai du ping. Si le problème se répète, comparer le compteur du `DROP` avant et après pour savoir si une règle est en cause |
| Après la montée du tunnel, les postes de l'agence n'atteignaient plus Internet (`google.com` en timeout) | La requête partait en clair par `eth0`, mais Siege-R1 avait désormais une route plus prioritaire vers le réseau de l'agence par `wg0`. Le filtre de chemin inverse (`rp_filter = 1`, strict) rejetait les paquets arrivant par `eth0`, et la réponse serait de toute façon repartie par le tunnel, où elle aurait été refusée | Tunnel complet pour l'agence : `AllowedIPs = 0.0.0.0/0`, `Table = off` et routes ajoutées en `PostUp` sur Agence-R2, ACL en `-i wg0`. L'aller et le retour passent par le même chemin |
| `wg-quick up wg0` répond `'wg0' already exists` | Le tunnel était déjà monté avec l'ancienne configuration | `wg-quick down wg0` puis `wg-quick up wg0` |
| Voisin OSPF absent sur Agence-R2, route par défaut non reçue | Siege-R1 n'était pas démarré, il n'y avait donc personne avec qui échanger | Démarrage de Siege-R1 : voisin `Full` et route `0.0.0.0/0` reçue au bout de quelques minutes |

## 8. Limites connues

- L'absence de KVM ralentit fortement le démarrage des routeurs (plusieurs minutes chacun).
- Le nom d'hôte FRR repasse à `frr` après un redémarrage. C'est cosmétique et sans effet sur le réseau.
- Les scripts de démarrage doivent être créés sur chaque nouveau routeur.
- Les invités sont isolés pour les connexions qu'ils initient, mais rien n'empêche la Direction ou les utilisateurs de l'agence de les joindre.
- Les règles de filtrage sont écrites à la main dans `firewall.start` : si une plage d'adresses change, il faut mettre à jour le script de chaque routeur concerné.
- Les clés privées WireGuard n'existent que sur les routeurs (`/etc/wireguard/*.key`). Si un routeur est reconstruit, il faut regénérer sa paire de clés et mettre à jour la clé publique de l'autre côté.
- La route par défaut de l'agence passe par le tunnel : si le tunnel tombe, l'agence perd Internet et les réseaux du siège, sans bascule automatique sur `eth0`.
- Les arrêts brutaux de la GNS3 VM peuvent corrompre un fichier : il faut arrêter les nœuds avec **Stop**, enregistrer le projet (Ctrl+S), puis arrêter la VM proprement.

## 9. Suite du projet

Étapes réalisées :

- [x] Agence : sous-interfaces VLAN sur Agence-R2, configuration de Switch2 et des postes
- [x] Routage dynamique OSPF entre les deux sites
- [x] Configurations persistantes au démarrage
- [x] NAT vers un accès « Internet » simulé, avec route par défaut diffusée en OSPF
- [x] DHCP et DNS (dnsmasq sur chaque routeur)
- [x] Filtrage entre VLAN avec des règles iptables sur les deux routeurs
- [x] VPN site à site (WireGuard, tunnel complet pour l'agence)

Pistes d'évolution, non réalisées :

- [ ] Supervision des routeurs et des services (par exemple Zabbix ou Uptime Kuma)
- [ ] Sauvegarde automatisée des configurations (elles sont pour l'instant copiées à la main dans `configs/`)
