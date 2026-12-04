# 🛡️ Mini-SOC Home Lab : Détection & Analyse des Menaces avec Wazuh, Sysmon, Atomic Red Team et VirusTotal

![Wazuh](https://shields.io)
![Sysmon](https://shields.io)
![MITRE ATT&CK](https://shields.io)
![VirusTotal](https://shields.io)

Ce projet présente la conception, le déploiement et la validation d'un **laboratoire SOC (Security Operations Center)** complet dans un environnement virtualisé isolé. L'objectif est de simuler des techniques d'attaque réelles (Red Team), d'enrichir la télémétrie système et d'analyser les alertes corrélées selon le référentiel **MITRE ATT&CK** (Blue Team).

## 🏗️ Architecture du Laboratoire
Le laboratoire repose sur **3 machines virtuelles** sous VirtualBox interconnectées via un réseau privé hôte isolé (`192.168.56.0/24`) :

![Architecture du Lab](images/Architecture.jpeg)

## ⚙️ Déploiement & Télémétrie Avancée (Wazuh + Sysmon)
* **Enrôlement & Gestion Centralisée :** Intégration de l'agent Windows 10 sur le serveur Wazuh et organisation par groupes (`Sysmon`, `windows-malware-monitoring`) via `agent.conf`.
* **Visibilité Endpoint avec Sysmon :** Installation de Sysmon avec une configuration modulaire pour capturer la création de processus, les lignes de commande complètes et les connexions réseau, puis collecte du journal `Microsoft-Windows-Sysmon/Operational`.

![Déploiement Agent Wazuh](images/1.png)
![Intégration Sysmon dans Wazuh](images/Sysmon_Wazuh.png)


## 🎯 Étape 2 : Scénarios d'Attaque & Détections SOC
### 1️⃣ Force Brute RDP (`MITRE ATT&CK : T1110`)
* **Simulation offensive (Kali Linux) :** Lancement d'une attaque par dictionnaire sur le port RDP (`3389`) du poste Windows 10 avec **Hydra** :
  ```bash
  hydra -l Yaya -P /usr/share/wordlists/rockyou.txt rdp://192.168.56.4
  ```
* **Détection Blue Team (Wazuh) :** Collecte des échecs d'authentification Windows (`Event ID 4625`) et corrélation automatique en une alerte critique de **niveau 10** (*Multiple Windows Logon Failures*, règle `60204`) mappée sur **T1110**.




