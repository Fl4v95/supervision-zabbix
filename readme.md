# VirtualBox Lab : Routeur Linux, Supervision Zabbix 7.0 LTS & Services Web

Ce dépôt documente la mise en place pas à pas d'un **laboratoire d'infrastructure réseau virtualisé et isolé** sous VirtualBox, simulant un environnement d'entreprise réel avec un routeur Linux fait maison, un serveur de supervision Zabbix 7.0 LTS, des machines clientes supervisées et un suivi applicatif.

---

## 🏗️ Architecture du Laboratoire

Le laboratoire repose sur un réseau interne complètement isolé du monde extérieur, relié à Internet par l'intermédiaire d'une **passerelle (routeur) Linux dédiée**.

```text
[ Internet ] 
     │ (NAT: 10.0.2.x)
┌────┴──────────────────────────┐
│       VM Routeur Linux        │
│   (Debian 12 - Core / Router) │
│   - IP WAN : 10.0.2.15        │
│   - IP LAN : 20.0.0.10        │
└────┬──────────────────────────┘
     │ (Réseau Interne : 20.0.0.0/24)
     ├──────────────────────────┬──────────────────────────┐
┌────┴──────────────┐   ┌───────┴──────────┐   ┌───────────┴──────────┐
│  VM Serveur Zabbix│   │ VM Admin Windows │   │  VM Client Debian    │
│  (Debian 12)      │   │ (Windows Server) │   │  (Debian 12 - Core)  │
│  - IP: 20.0.0.20  │   │ - IP: 20.0.0.30  │   │  - IP: 20.0.0.40     │
└───────────────────┘   └───────────────────┘   └──────────────────────┘
```

---

## 📋 Plan d'adressage IP

| Équipement | Rôle | Interface | Mode VirtualBox | Adresse IP | Passerelle (Gateway) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **VM Routeur** | Passerelle & NAT | `enp0s3` <br> `enp0s8` | NAT <br> Réseau Interne | `10.0.2.15` (DHCP) <br> `20.0.0.10` | - <br> - |
| **VM Zabbix** | Serveur de supervision | `eth0` | Réseau Interne | `20.0.0.20` | `20.0.0.10` |
| **VM Admin** | Console Web / Test | `Ethernet` | Réseau Interne | `20.0.0.30` | `20.0.0.10` |
| **VM Client** | Machine supervisée & Web | `enp0s3` | Réseau Interne | `20.0.0.40` | `20.0.0.10` |

---

## 🚀 Guide d'Installation & Configuration Étape par Étape

### 1. Configuration du Routeur Linux (Debian 12)
Sur la machine routeur disposant de deux cartes réseau (`enp0s3` pour le NAT et `enp0s8` pour le réseau interne en `20.0.0.10`) :

* **Activer le routage IP (IP Forwarding) :**
  ```bash
  sudo sysctl -w net.ipv4.ip_forward=1
  echo "net.ipv4.ip_forward=1" | sudo tee -a /etc/sysctl.conf
  ```

* **Configurer la traduction d'adresse (NAT / Masquerading) via iptables :**
  ```bash
  sudo iptables -t nat -A POSTROUTING -o enp0s3 -j MASQUERADE
  sudo iptables -A FORWARD -i enp0s3 -o enp0s8 -m state --state RELATED,ESTABLISHED -j ACCEPT
  sudo iptables -A FORWARD -i enp0s8 -o enp0s3 -j ACCEPT
  ```

* **Rendre les règles persistantes après redémarrage :**
  ```bash
  sudo apt update && sudo apt install -y iptables-persistent
  # Répondre 'Oui' lors de l'installation pour sauvegarder les règles IPv4
  ```

---

### 2. Installation de Zabbix 7.0 LTS (Serveur)
Sur la VM Serveur Zabbix (`20.0.0.20`) :

* **Ajout du dépôt officiel Zabbix (en forçant IPv4 avec `-4`) :**
  ```bash
  wget -4 https://repo.zabbix.com/zabbix/7.0/debian/pool/main/z/zabbix-release/zabbix-release_latest_7.0+debian12_all.deb
  sudo dpkg -i zabbix-release_latest_7.0+debian12_all.deb
  sudo apt update
  ```

* **Installation de MariaDB et création de la base de données :**
  ```bash
  sudo apt install mariadb-server -y
  sudo mysql -u root
  ```
  *(Exécuter dans la console SQL :)*
  ```sql
  CREATE DATABASE zabbix CHARACTER SET utf8mb4 COLLATE utf8mb4_bin;
  CREATE USER 'zabbix'@'localhost' IDENTIFIED BY 'votre_mot_de_passe';
  GRANT ALL PRIVILEGES ON zabbix.* TO 'zabbix'@'localhost';
  SET GLOBAL log_bin_trust_function_creators = 1;
  FLUSH PRIVILEGES;
  EXIT;
  ```

* **Installation des composants Zabbix (Serveur, Agent, Frontend Web) :**
  ```bash
  sudo apt install zabbix-server-mysql zabbix-frontend-php zabbix-apache-conf zabbix-sql-scripts zabbix-agent -y
  ```

* **Importation du schéma initial et configuration :**
  ```bash
  zcat /usr/share/zabbix-sql-scripts/mysql/server.sql.gz | mysql -uzabbix -p zabbix
  sudo mysql -u root -e "SET GLOBAL log_bin_trust_function_creators = 0;"
  ```
  Éditer `/etc/zabbix/zabbix_server.conf` pour renseigner `DBPassword=votre_mot_de_passe`, puis démarrer les services :
  ```bash
  sudo systemctl restart zabbix-server zabbix-agent apache2
  sudo systemctl enable zabbix-server zabbix-agent apache2
  ```

---

### 3. Déploiement de l'Agent Zabbix & Supervision d'un Client Debian
Sur la machine cliente `Debian-Client-01` (`20.0.0.40`) :

* **Installation de l'agent Zabbix (avec l'option `-4`) :**
  ```bash
  wget -4 https://repo.zabbix.com/zabbix/7.0/debian/pool/main/z/zabbix-release/zabbix-release_latest_7.0+debian12_all.deb
  sudo dpkg -i zabbix-release_latest_7.0+debian12_all.deb
  sudo apt update
  sudo apt install zabbix-agent -y
  ```

* **Configuration de l'agent (`/etc/zabbix/zabbix_agentd.conf`) :**
  ```text
  Server=20.0.0.20
  ServerActive=20.0.0.20
  Hostname=Debian-Client-01
  ```

* **Démarrage et activation du service :**
  ```bash
  sudo systemctl restart zabbix-agent
  sudo systemctl enable zabbix-agent
  ```

---

### 4. Supervision Applicative (Serveur Web Apache2)
Pour superviser un service web sur la machine cliente :

* **Installation et activation d'Apache2 :**
  ```bash
  sudo apt update && sudo apt install apache2 -y
  sudo a2enmod status
  sudo systemctl restart apache2
  ```

* **Association du template dans Zabbix :**
  Dans l'interface web Zabbix (`Data collection` > `Hosts` > `Debian-Client-01`), ajouter le template **`Apache by Zabbix agent`**. Les métriques d'accès, de trafic et d'état du serveur web remontent automatiquement dans *Latest data*.

---

### 5. Tableaux de Bord & Alertes
* **Tableaux de bord personnalisés :** Création de widgets graphiques dédiés pour suivre en temps réel la charge CPU, la mémoire RAM et les performances web.
* **Gestion des alertes & pannes :** Simulation de coupures d'agent (`sudo systemctl stop zabbix-agent`) pour valider les déclencheurs (*triggers*) et l'affichage des problèmes critiques dans `Monitoring` > `Problems`.
* **Notifications par e-mail :** Configuration des médias et des actions de notification dans Zabbix pour l'envoi d'alertes en cas d'incident critique.

---

## 🔑 Accès & Identifiants par défaut

* **Interface Web Zabbix :** `http://20.0.0.20/zabbix` (depuis la VM Windows d'administration)
* **Identifiant par défaut :** `Admin` *(Attention à la majuscule !)*
* **Mot de passe par défaut :** `zabbix`