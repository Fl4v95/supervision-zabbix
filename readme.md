# VirtualBox Lab : Routeur Linux & Supervision Zabbix 7.0 LTS

Ce dépôt documente la mise en place pas à pas d'un **laboratoire d'infrastructure réseau virtualisé et isolé** sous VirtualBox, simulant un environnement d'entreprise réel avec un routeur Linux fait maison, un serveur de supervision Zabbix et des machines clientes surveillées.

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
| **VM Client** | Machine supervisée | `enp0s3` | Réseau Interne | `20.0.0.40` | `20.0.0.10` |

---

## 🚀 Guide d'Installation Étape par Étape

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

* **Ajout du dépôt officiel Zabbix :**
  ```bash
  wget https://repo.zabbix.com/zabbix/7.0/debian/pool/main/z/zabbix-release/zabbix-release_latest_7.0+debian12_all.deb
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

### 3. Installation de l'Agent Zabbix sur les Clients
Sur chaque machine à surveiller (ex: `Debian-Client-01` sur l'IP `20.0.0.40`) :

* **Installer le dépôt et l'agent :**
  ```bash
  wget https://repo.zabbix.com/zabbix/7.0/debian/pool/main/z/zabbix-release/zabbix-release_latest_7.0+debian12_all.deb
  sudo dpkg -i zabbix-release_latest_7.0+debian12_all.deb
  sudo apt update
  sudo apt install zabbix-agent -y
  ```

* **Configurer l'agent (`/etc/zabbix/zabbix_agentd.conf`) :**
  ```text
  Server=20.0.0.20
  ServerActive=20.0.0.20
  Hostname=Debian-Client-01
  ```

* **Démarrer l'agent :**
  ```bash
  sudo systemctl restart zabbix-agent
  sudo systemctl enable zabbix-agent
  ```

---

## 🔑 Accès & Identifiants par défaut

* **Interface Web Zabbix :** `http://20.0.0.20/zabbix` (depuis la VM Windows)
* **Identifiant par défaut :** `Admin` *(Attention à la majuscule !)*
* **Mot de passe par défaut :** `zabbix`