# TP DHCP - Déploiement d'un serveur Kea

## Objectif du TP

L'objectif de ce TP est de mettre en place un serveur DHCP avec Kea, de vérifier l'attribution automatique des adresses IP et de stocker les baux DHCP dans une base de données MySQL.

## Environnement de travail

- Serveur : Ubuntu
- Client : Lubuntu
- Virtualisation : VirtualBox
- Serveur DHCP : Kea 3.0.3
- Réseau local : 192.168.56.0/24
- Adresse IP du serveur : 192.168.56.101

## 1. Installation et configuration de Kea

Sur Ubuntu, nous avons installé le serveur DHCP avec les commandes suivantes :

```bash
sudo apt update
sudo apt install kea-dhcp4-server -y
```

Nous avons désactivé le serveur DHCP de VirtualBox pour éviter les conflits avec Kea.

Nous avons ensuite configuré le fichier `/etc/kea/kea-dhcp4.conf` avec les paramètres suivants :

- Interface réseau : enp0s8
- Sous-réseau : 192.168.56.0/24
- Pool : 192.168.56.110 - 192.168.56.200
- Adresse MAC du client : 08:00:27:be:91:1b
- Adresse IP réservée : 192.168.56.50
- Durée du bail : 3600 secondes

![Configuration de Kea](captures/capture_01_configuration_kea.png)

## 2. Validation et redémarrage du service

Nous avons vérifié la syntaxe du fichier de configuration avec la commande :

```bash
sudo -u _kea kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
```

La commande `echo $?` retourne 0, ce qui confirme que la configuration est valide.

![Validation de la syntaxe](captures/capture_02_validation_syntaxe.png)

Nous avons ensuite redémarré le service et vérifié son état.

```bash
sudo systemctl restart kea-dhcp4-server
systemctl status kea-dhcp4-server --no-pager
```

Le service est actif.

![Etat du service Kea](captures/capture_03_etat_service_kea.png)

## 3. Observation du cycle DORA

Nous avons installé Wireshark sur Lubuntu et lancé une capture sur l'interface enp0s8 avec le filtre dhcp.

Après avoir supprimé l'ancien bail local et reconnecté l'interface réseau, nous avons observé les quatre messages du cycle DORA :

- Discover : le client recherche un serveur DHCP.
- Offer : le serveur propose une adresse IP.
- Request : le client demande l'adresse proposée.
- ACK : le serveur confirme l'attribution de l'adresse.

![Cycle DORA](captures/capture_04_cycle_DORA.png)

## 4. Vérification de la réservation MAC

Nous avons vérifié l'adresse IP du client avant et après la reconnexion de son interface réseau.

```bash
ip -4 a show enp0s8
sudo nmcli device disconnect enp0s8
sudo nmcli device connect enp0s8
ip -4 a show enp0s8
```

Le client reçoit toujours l'adresse 192.168.56.50. La réservation par adresse MAC fonctionne donc correctement.

![Verification de la reservation MAC](captures/capture_05_verification_reservation_MAC.png)

## 5. Configuration du backend MySQL et de l'API REST

### 5.1. Installation et initialisation de MySQL

Nous avons installé MySQL et kea-admin.

```bash
sudo apt install kea-admin mysql-server -y
```

Nous avons créé une base de données nommée kea et un utilisateur disposant des privilèges nécessaires.

La base a ensuite été initialisée avec la commande kea-admin db-init mysql.

![Initialisation MySQL](captures/capture_06-a_initialisation_mysql.png)

![Tables de la base de donnees](captures/capture_06-b_initialisation_mysql.png)

### 5.2. Configuration du backend MySQL

Nous avons remplacé le backend memfile par MySQL dans le fichier de configuration de Kea.

Nous avons également chargé les extensions libdhcp_mysql.so et libdhcp_lease_cmds.so.

Après le redémarrage du service, les journaux confirment que Kea utilise MySQL.

![Backend MySQL](captures/capture_07_backend_mysql.png)

### 5.3. Vérification des baux dans MySQL

Nous avons interrogé la table lease4 pour vérifier que le bail du client est enregistré dans la base de données.

```sql
SELECT INET_NTOA(address) AS adresse_ip,
       HEX(hwaddr) AS adresse_mac,
       hostname
FROM kea.lease4;
```

![Bail DHCP dans MySQL](captures/capture_08_bail_mysql.png)

### 5.4. Interrogation des baux via l'API REST

Avec Kea 3.0.3, nous avons configuré directement une interface HTTP sur l'adresse 127.0.0.1 et le port 8000.

Nous avons ensuite exécuté la commande suivante :

```bash
curl -X POST -H "Content-Type: application/json" \
-d '{"command":"lease4-get-all"}' \
http://127.0.0.1:8000
```

La commande retourne le bail du client avec son adresse IP, son adresse MAC et son nom.

![Interrogation des baux via API REST](captures/capture_09_api_rest_lease4_get_all.png)

## Conclusion

Ce TP nous a permis de mettre en place un serveur DHCP avec Kea, d'observer le cycle DORA, de vérifier la réservation d'une adresse IP par adresse MAC et de stocker les baux dans MySQL. Nous avons également réussi à consulter les baux DHCP à partir de l'API REST.
