# Introduction
Cette documentation a pour objectif de guider l'utilisateur à travers les étapes d'installation et de configuration de Proxmox Virtual Environment, un hyperviseur de type "bare metal". Proxmox permet de créer, gérer, et administrer des machines virtuelles, ainsi que d'organiser des réseaux virtuels complets à l'aide de Linux Bridges et du système de fichiers ZFS.
# Table des matières
1. [Introduction](#introduction)
2. [Table des matières](#table-des-matières)
3. [Objectifs](#objectifs)
4. [Installation et Connexion à Proxmox](#installation-et-connexion-à-proxmox)
5. [Configuration du Réseau](#configuration-du-réseau)
6. [Gestion des Disques avec ZFS](#gestion-des-disques-avec-zfs)
   - [Téléchargement de l'image Debian](#téléchargement-de-limage-debian)
7. [Création des Machines Virtuelles](#création-des-machines-virtuelles)
8. [Mise en place des Firewalls](#mise-en-place-des-firewalls)
9. [Conclusion](#conclusion)
# Objectifs:
- **Installer et configurer l'hyperviseur Proxmox** sur un serveur dédié.
- **Configurer le réseau virtuel** en créant des ponts (Linux Bridges) pour permettre la communication entre les machines virtuelles
- **Gérer le stockage avec ZFS**, en créant un système de fichiers pour une meilleure gestion et redondance des données.
- **Créer et configurer des machines virtuelles (VMs)** avec des paramètres réseau spécifiques.
- **Mettre en place des firewalls** pour sécuriser les échanges entre vos VMs.
# Installation et Connexion à Proxmox: 
1. **Connectez vous via une interface web à** [ce lien](https://hyp-01.lssystem.be)
2. Une fois sur le site, **entrez vos identifiants de connexion** : nom d’utilisateur **stuGID** et mot de passe **Test1234**. Remplacez GID par le numéro de votre groupe. Vous pourrez changer votre mot de passe une fois connecté.
3. **Lancez l’installation de Proxmox** sur le serveur en sélectionnant l'option Install Proxmox VE (graphical).
4. **Sur la page Administration Password and Email Address :**
Lisez attentivement les instructions écrites sur la page, définissez le mot de passe administrateur, puis appuyez sur Next.ss:
5. **Sur la page Management Network Configuration :**
- Management Interface : Sélectionnez l'interface réseau correspondant à l'adresse MAC de votre bridge LAN (vous trouverez cette adresse MAC dans la section Hardware, au niveau des Network).
![3_1](https://github.com/user-attachments/assets/be7a7d06-1192-412f-8ab6-7ea4f2ebb47c)
- Hostname (FQDN) : Définissez le nom d'hôte (**hyp-stu-GID1.ephec.lab**).
- IP Address (CIDR) : Attribuez une adresse IP (**172.16.0.GID/24**).
- Gateway : Saisissez l'adresse IP de la passerelle (**172.16.0.1**).
- DNS Server : Indiquez l'adresse du serveur DNS (**1.1.1.1**).
![2_1](https://github.com/user-attachments/assets/4c794b7b-333e-4bf2-9a04-4919ad98c208)
Une fois les informations bien vérifiées, appuyez sur le bouton Next.
6. **Sur la page Summary :** Vérifiez que toutes les informations sont correctes (disque sélectionné, pays, fuseau horaire, disposition du clavier, interface réseau, IP, passerelle et DNS).
Vous pouvez appuyer sur le bouton Install
![5_1](https://github.com/user-attachments/assets/77b8ea37-2451-4db3-8850-2ad0ebc86f2d)
Vous pouvez ignorer l’avertissement d’espace faible.
Ensuite, attendez que l’installation de Proxmox se termine.
# Configuration du Réseau: 
Une fois Proxmox installé, il est nécessaire de se connecter à distance sur une machine du réseau local (LAN) du laboratoire. Suivez les étapes ci-dessous
1. Depuis une machine EPHEC, **ouvrez l'application Bureau à distance**:
Appuyez sur les touches Windows + R pour ouvrir la boîte de dialogue Exécuter.
Tapez **mstsc** et appuyez sur Entrée.
![7](https://github.com/user-attachments/assets/c4da44a5-5860-4b99-92fd-30d616ecb851)
2. **Accès à Proxmox via le navigateur :**
- Depuis la machine à distance sur laquelle vous vous êtes connecté, ouvrez un navigateur web.
- Entrez l'URL suivante pour accéder à l'interface de gestion de Proxmox : https://172.16.0.41:8006.
- Connectez-vous à l'interface avec les identifiants suivants :
Login : root
Mot de passe : Test1234 (ou le mot de passe que vous avez défini précédemment).
3. **Accès à la console Proxmox :**
- Une fois connecté à l'interface web de Proxmox, accédez à l'onglet Console de votre serveur.
- Dans la console, connectez-vous avec les mêmes identifiants :
Login : root
Mot de passe : Test1234.
![8](https://github.com/user-attachments/assets/401abf75-dfa3-426d-b2a0-d8dcbee3143f)
4. **Création des Linux Bridges :**
Une fois connecté à Proxmox, vous devrez configurer un Linux Bridge pour permettre la gestion réseau des machines virtuelles :
- Allez dans System > Network dans le menu latéral.
- Cliquez sur Create et sélectionnez Linux Bridge.
- Associez le bridge à l'interface réseau principale.
- Appliquez la configuration.
5. **Vérification de la configuration du bridge :**
- Après avoir créé le bridge, vérifiez qu'il est bien actif et configuré avec l'adresse IP correcte
![10](https://github.com/user-attachments/assets/20d18991-1abe-4456-8dd8-5759e5a7bc69)
# Gestion des Disques avec ZFS:
Pour configurer le stockage de vos VMs en utilisant ZFS 
1. **Allez dans l'onglet "Disks" -> "ZFS" :**
- Sélectionnez l'onglet ZFS dans l'interface Proxmox.
- Cliquez sur Create pour créer un volume ZFS.
2. **Configurer le RAID 1 :**
- Sélectionnez les deux disques disponibles (comme dans l'image) pour créer un volume en miroir.
- Laissez les options de compression par défaut sur On et configurez l'ashift à 12.
- Donnez un nom à votre volume ZFS.
3. **Valider la création :**
- Cliquez sur Create.
![12](https://github.com/user-attachments/assets/cbb02841-614a-4f71-966f-2b9fa140f748)
## Téléchargement de l'image Debian: 
1. **Allez dans l'onglet ISO Images**
2. **Télécharger une image Linux :**
- Cliquez sur Download from URL et entrez l'URL suivante (https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-12.7.0-amd64-netinst.iso)
![13](https://github.com/user-attachments/assets/b8433641-9b7a-4e12-9466-930d1be12f29)
3. Une fois l'URL entrée, **cliquez sur Download**
![14](https://github.com/user-attachments/assets/21e014d2-581c-4c85-a99a-d6d5b505515d)
# Création des Machines Virtuelles: 
Nous allons créer trois machines virtuelles (VMs), chacune avec des configurations spécifiques pour se connecter à différents réseaux.
## **Création des trois VMs:**
- Accédez à l'onglet "Create VM"
1. **VM1 :**
- Taille du disque : **5 Go**
- Connexion au réseau : **vmbr1** 
2. **VM2 :**
- Taille du disque : **5 Go**
- Connexion au réseau : **vmbr2**
3. **VM3 (Router) :**
- Taille du disque : **4.5 Go**
- Connexion aux réseaux : **vmbr1 et vmbr2**
![15](https://github.com/user-attachments/assets/056c0c1e-8e6c-4e88-a203-88007e636170)

## **Configuration des interfaces réseau :**
Une fois les VMs créées, vous devez configurer leurs interfaces réseau :
1. **VM1 :**
- Accédez à l'onglet Hardware de la **VM1.**
- Ajoutez un adaptateur réseau et connectez le **à vmbr1.**
2. **VM2 :**
- Accédez à l'onglet Hardware de la **VM2.**
- Ajoutez un adaptateur réseau et connectez le **à vmbr2.**
3. **VM3 (Router) :**
- Accédez à l'onglet Hardware de la **VM3.**
- Ajoutez deux adaptateurs réseau : **le vmbr1 et le vmbr2**
![16](https://github.com/user-attachments/assets/be119f1f-de68-46d5-891a-289931b28902)
# Mise en place des Firewalls:
1. **Activer le firewall pour une VM spécifique :**
- Sélectionnez la VM dans l'interface de Proxmox.
- Allez dans l'onglet Options.
- Activez l'option Firewall pour la VM.
![17](https://github.com/user-attachments/assets/b8689e37-2dce-4177-b73c-17eb0316d45f)
# Conclusion:
Dans cette documentation, nous avons détaillé les étapes nécessaires à l'installation et à la configuration de Proxmox. Les points principaux abordés incluent :
1. L'installation et la connexion à Proxmox via une interface web.
2. La configuration du réseau avec la création de Linux Bridges, permettant aux machines virtuelles de communiquer.
3. La gestion des disques avec ZFS, en configurant un système de stockage en RAID 1 pour assurer la redondance et la sécurité des données.
4. La création et la configuration de machines virtuelles.
5. La mise en place des firewalls.  
Cette documentation vous a guidé à travers la mise en place d'une infrastructure virtuelle fonctionnelle et sécurisée