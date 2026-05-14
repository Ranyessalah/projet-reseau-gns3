\# Infrastructure réseau multiservice – TechSolutions SARL  

\## Département Supervision / IT (Monitoring)



Ce dépôt contient la topologie GNS3 et les configurations du département \*\*Monitoring\*\* du projet TechSolutions.  

L’objectif est de superviser l’ensemble du réseau et des serveurs via une solution \*\*Prometheus + Grafana + Node Exporter\*\*, le tout intégré dans une infrastructure sécurisée et dynamique (OSPF, NAT, VPN, DHCP).



\---



\## 📦 Contenu du dépôt



\- `Projet réseautuu.gns3` – Fichier principal de topologie GNS3.

\- `DocumentationProjetReseau.docx` – Rapport technique et cahier des charges.

\- `Script monitoring.docx` – Scripts de déploiement de la solution de supervision.

\- `.gitignore` – Exclusion des dossiers lourds (`images/`, `vmware/`, etc.).



> ⚠️ Les fichiers `.docx` sont des versions textuelles. Pour reproduire le projet, vous devez extraire ou recréer les configurations nécessaires.



\---



\## 🧱 Prérequis sur votre poste



\- \*\*GNS3\*\* (≥ 2.2) avec les appliances Cisco (IOSv, etc.)

\- \*\*VMware Workstation\*\* (Player / Pro)

\- \*\*Git\*\* (pour cloner le dépôt)



\---



\## 🚀 Reproduction du projet – étapes



\### 1. Cloner le dépôt

```bash

git clone https://github.com/Ranyessalah/projet-reseau-gns3.git

cd projet-reseau-gns3

