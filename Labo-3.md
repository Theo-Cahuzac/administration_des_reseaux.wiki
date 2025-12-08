Team members : 
- Théo Cahuzac
- Bastien Eloin
- Nathan Brico
- Robin Clarembaux

### Preriquisite 
before installing a windows server, we need to make some space in the storage. In order to do that we will wipe the ZFS disk and create a directory in the hyps1401 and the datacenter

<img width="379" height="265" alt="Capture d&#39;écran 2025-11-25 135532" src="https://github.com/user-attachments/assets/da7a9067-9b59-42d0-891f-c6924cc2d7b4" />


<img width="1366" height="852" alt="image" src="https://github.com/user-attachments/assets/aeb9f25a-4a0a-4a32-b3f3-a837f4eed169" />


Installation
# 📘 Documentation : Déploiement d'un Contrôleur de Domaine Active Directory

## 1. Introduction
Ce document détaille la procédure technique pour installer et configurer un Contrôleur de Domaine (DC) sous Windows Server, hébergé dans un environnement virtualisé Proxmox.

* **Objectif :** Mettre en place un domaine Active Directory fonctionnel.
* **Infrastructure :** Virtualisation (Proxmox).
* **OS :** Windows Server 2025.
* **Réseau :** IP Statique.

---

## 2. Environnement de Virtualisation
La machine virtuelle (VM) cible a été identifiée dans l'infrastructure Proxmox.

**Vue d'ensemble du Datacenter :**
<img width="100%" alt="Proxmox Datacenter" src="https://github.com/user-attachments/assets/fb17f97f-34e0-4130-a592-0d8dce1d4231" />

**Démarrage de la Machine Virtuelle :**
<img width="100%" alt="Console Proxmox" src="https://github.com/user-attachments/assets/c73a82a7-200e-4680-a345-1c3e4905b1db" />

---

## 3. Préparation du Serveur
Avant d'installer les services Active Directory, le serveur doit être correctement configuré pour assurer sa stabilité.

### 3.1 Configuration Réseau
Un Contrôleur de Domaine doit impérativement avoir une **Adresse IP Fixe**.
* **IP configurée :** `10.14.0.240`

<img width="800" alt="IP Config Server Manager" src="https://github.com/user-attachments/assets/667a73a2-908b-4c1b-b1be-9f85a5cde32c" />

### 3.2 Nommage du Serveur
Le nom de la machine a été modifié pour respecter les conventions de nommage (`SRV-AD` ou `server0101` selon le contexte).

*Vérification des propriétés système :*
<img width="600" alt="System Properties" src="https://github.com/user-attachments/assets/b3b513ea-eb49-407e-9c68-27bc3000ae40" />

*Modification du nom NetBIOS de l'ordinateur :*
<img width="600" alt="Rename Dialog" src="https://github.com/user-attachments/assets/24d02755-386e-4b51-adc3-c50e68b4972a" />

---

## 4. Installation du Rôle AD DS
L'installation se fait via le **Gestionnaire de Serveur** (Server Manager).

**Étape 1 : Sélection du type d'installation**
<img width="800" alt="Install Type" src="https://github.com/user-attachments/assets/71acb769-ff0d-4da3-92fb-c4ca403e9b81" />

**Étape 2 : Sélection du rôle "Active Directory Domain Services"**
<img width="800" alt="Select Role" src="https://github.com/user-attachments/assets/9760c90a-7f4e-456a-a4d7-4ff72c155052" />

**Étape 3 : Confirmation et Installation**
<img width="800" alt="Confirm Install" src="https://github.com/user-attachments/assets/51c3bfcb-3d04-4929-a5bc-a056cdf847f0" />

Une fois l'installation terminée, une notification apparaît pour signaler qu'une configuration est requise.
<img width="800" alt="Post-Deployment Notification" src="https://github.com/user-attachments/assets/879f5328-7e15-4784-9a33-b76dfc7afdb0" />

---

## 5. Promotion du Serveur (Dcpromo)
Configuration du serveur en tant que Contrôleur de Domaine.

**5.1 Création de la Forêt**
Choix de l'option "Add a new forest" avec le nom de racine `mycompany.local`.
<img width="800" alt="New Forest" src="https://github.com/user-attachments/assets/debcc453-e220-4d2e-9597-d260de148396" />

**5.2 Options DNS**
Un avertissement de délégation DNS apparaît (normal pour une nouvelle forêt racine).
<img width="800" alt="DNS Warning" src="https://github.com/user-attachments/assets/cd8e9edd-9d64-4ee1-ad51-a905b208a566" />

**5.3 Options NetBIOS**
Le nom court du domaine est généré automatiquement : `MYCOMPANY`.
<img width="800" alt="NetBIOS" src="https://github.com/user-attachments/assets/cb2869f2-c59c-4e43-b456-a6737db5aaa9" />

**5.4 Vérification des prérequis**
Tous les tests sont validés avec succès.
<img width="800" alt="Prerequisites Check" src="https://github.com/user-attachments/assets/1c792e08-73b5-442f-bc4f-26905f301704" />

---

## 6. Gestion des Utilisateurs et Groupes
Après redémarrage, l'administration se fait via la console **ADUC**.

**Création d'un Utilisateur :**
Configuration de l'utilisateur `Groupe 14` avec l'identifiant `groupe14@mycompany.local`.
<img width="800" alt="Create User" src="https://github.com/user-attachments/assets/075d5ac7-d65f-4ded-ba8a-88bfd8630277" />

**Structure Finale (OU, Groupes, Utilisateurs) :**
Vue de la console montrant l'OU `testOU`, le groupe de sécurité et l'utilisateur créés.
<img width="800" alt="ADUC Final View" src="https://github.com/user-attachments/assets/0140b07d-4c11-4a8d-818f-75429d8e39c3" />

---

## 7. Validation Finale
Le tableau de bord du Gestionnaire de Serveur confirme que tous les services (AD DS, DNS, File Services) sont actifs et sains (en vert).

<img width="100%" alt="Final Dashboard" src="https://github.com/user-attachments/assets/a7739960-eaef-44f4-ac04-ddcfada0b64d" />