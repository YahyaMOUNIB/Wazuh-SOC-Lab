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

![Attaque Hydra](images/Attaque_Hydra.png)
![Preuve Brute Force Wazuh](images/preuve_Brute_force.png)


### 2️⃣ Persistance : Création de Compte Local (`MITRE ATT&CK : T1136.001`)
* **Émulation offensive (Atomic Red Team) :** Exécution d'un test de création d'utilisateur local sur Windows 10 :
  ```powershell
  Invoke-AtomicTest T1136.001 -TestNumbers 4
  ```
* **Détection Blue Team (Sysmon + Wazuh) :** Reconstitution complète de l'arbre d'exécution des processus (`powershell.exe` ➡️ `cmd.exe` ➡️ `net.exe` ➡️ `net1.exe`) déclenchant une alerte critique de **niveau 12** (*net1.exe executed a user creation command*, règle `92040`).

![Détection Atomic Red Team](images/ART3.png)


### 3️⃣ Surveillance d'Intégrité (FIM) & Threat Intelligence (`VirusTotal`)
* **Configuration FIM temps réel (`agent.conf`) :**
  ```xml
  <agent_config os="Windows">
    <syscheck>
      <disabled>no</disabled>
      <directories check_all="yes" realtime="yes" report_changes="yes">C:\Wazuh-FIM-Lab</directories>
    </syscheck>
  </agent_config>
  ```
* **Intégration API VirusTotal (`ossec.conf`) :**
  ```xml
  <integration>
    <name>virustotal</name>
    <api_key>VOTRE_CLE_API</api_key>
    <group>syscheck</group>
    <alert_format>json</alert_format>
  </integration>
  ```
* **Résultat :** Dépôt du fichier test standard **EICAR** dans `C:\Wazuh-FIM-Lab`, analysé automatiquement via son empreinte `SHA256` et détecté par **65 moteurs antivirus** (alerte critique **niveau 12**, règle `87105`).

![Détection FIM et VirusTotal](images/FIM4.png)


## 💡 Ce que j'ai retenu

* Les logs seuls ne suffisent pas : la corrélation des événements est essentielle pour transformer le bruit en alertes actionnables.
* **Sysmon** apporte une visibilité indispensable sur l'enchaînement des processus et les lignes de commande.
* Penser comme un attaquant (approche Purple Team) permet de valider concrètement l'efficacité des détections.

---

## 👤 Auteur

**Yahya MOUNIB** — Étudiant en Master **Intelligence Artificielle et Cybersécurité**
