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
📘 Documentation : Déploiement d'un Contrôleur de Domaine Active Directory
1. Introduction
Ce document détaille la mise en œuvre d'une infrastructure Active Directory (AD) sous Windows Server. L'objectif est de déployer un Contrôleur de Domaine, de configurer les services DNS et de structurer l'annuaire (OU, Utilisateurs, Groupes).

Environnement : Virtualisation sur Proxmox.

Système d'exploitation : Windows Server.

Réseau : IP Statique.

2. Environnement de Virtualisation (Proxmox)
La machine virtuelle (VM) hébergeant Windows Server a été identifiée et démarrée depuis l'hyperviseur Proxmox (hyp-03).

<img width="1400" alt="Vue d'ensemble Proxmox" src="https://github.com/user-attachments/assets/fb17f97f-34e0-4130-a592-0d8dce1d4231" />

Accès à la console de la VM pour débuter la configuration : <img width="1400" alt="Console Proxmox" src="https://github.com/user-attachments/assets/c73a82a7-200e-4680-a345-1c3e4905b1db" />

3. Préparation du Serveur
Avant d'installer les rôles, le serveur doit être correctement identifié et adressé sur le réseau.

3.1 Configuration IP Statique
Un Contrôleur de Domaine nécessite impérativement une adresse IP fixe pour assurer la résolution DNS stable pour les clients.

IP : 10.14.0.240

<img width="1288" alt="Configuration IP Serveur Local" src="https://github.com/user-attachments/assets/667a73a2-908b-4c1b-b1be-9f85a5cde32c" />

3.2 Renommage du Serveur
Le serveur a été renommé SRV-AD pour respecter les conventions de nommage, remplaçant le nom généré aléatoirement par Windows.

<img width="414" alt="Changement nom ordinateur" src="https://github.com/user-attachments/assets/24d02755-386e-4b51-adc3-c50e68b4972a" />

Vérification des propriétés système avant redémarrage : <img width="435" alt="Propriétés Système" src="https://github.com/user-attachments/assets/b3b513ea-eb49-407e-9c68-27bc3000ae40" />

4. Installation du Rôle AD DS
Via le Gestionnaire de Serveur, nous avons ajouté le rôle Active Directory Domain Services.

Sélection du rôle dans l'assistant : <img width="1345" alt="Ajout Rôle AD DS" src="https://github.com/user-attachments/assets/9760c90a-7f4e-456a-a4d7-4ff72c155052" />

Confirmation et installation des fonctionnalités requises : <img width="1442" alt="Confirmation installation" src="https://github.com/user-attachments/assets/51c3bfcb-3d04-4929-a5bc-a056cdf847f0" />

Une fois l'installation terminée, une notification (drapeau jaune) apparaît pour signaler qu'une configuration supplémentaire est requise.

<img width="1353" alt="Notification Post-Déploiement" src="https://github.com/user-attachments/assets/879f5328-7e15-4784-9a33-b76dfc7afdb0" />

5. Promotion du Serveur (Dcpromo)
Cette étape configure le serveur en tant que Contrôleur de Domaine.

5.1 Création de la Forêt
S'agissant du premier serveur, nous choisissons l'option "Add a new forest".

Nom de domaine racine : mycompany.local

<img width="1400" alt="Création nouvelle forêt" src="https://github.com/user-attachments/assets/debcc453-e220-4d2e-9597-d260de148396" />

5.2 Options DNS et NetBIOS
L'assistant configure le serveur DNS. Un avertissement concernant la délégation DNS apparaît (comportement normal pour une zone racine).

<img width="1370" alt="Options DNS" src="https://github.com/user-attachments/assets/cd8e9edd-9d64-4ee1-ad51-a905b208a566" />

Le nom NetBIOS (nom court) est généré automatiquement : MYCOMPANY.

<img width="1432" alt="Options NetBIOS" src="https://github.com/user-attachments/assets/cb2869f2-c59c-4e43-b456-a6737db5aaa9" />

5.3 Validation
Vérification des prérequis avant l'installation finale et le redémarrage automatique.

<img width="777" alt="Vérification prérequis" src="https://github.com/user-attachments/assets/1c792e08-73b5-442f-bc4f-26905f301704" />

6. Gestion des Objets (Utilisateurs et Groupes)
Après redémarrage, l'administration s'effectue via la console Active Directory Users and Computers (ADUC).

6.1 Création d'un Utilisateur
Création de l'utilisateur Groupe 14 dans une Unité Organisationnelle (OU) dédiée (testOU).

UPN : groupe14@mycompany.local

<img width="1356" alt="Création Utilisateur" src="https://github.com/user-attachments/assets/075d5ac7-d65f-4ded-ba8a-88bfd8630277" />

6.2 Structuration Finale
Mise en place des bonnes pratiques : création d'un groupe de sécurité (groupeTest) et organisation dans l'OU.

<img width="1365" alt="Console ADUC Finale" src="https://github.com/user-attachments/assets/0140b07d-4c11-4a8d-818f-75429d8e39c3" />

7. Validation Finale
Le serveur est opérationnel. Le gestionnaire de serveur confirme que les services AD DS et DNS sont actifs (en vert).

<img width="1366" alt="Dashboard Final" src="https://github.com/user-attachments/assets/a7739960-eaef-44f4-ac04-ddcfada0b64d" />

