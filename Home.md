# Introduction
Cette documentation a pour objectif de guider l'utilisateur à travers les étapes d'installation et de configuration de Proxmox Virtual Environment, un hyperviseur de type "bare metal". Proxmox permet de créer, gérer, et administrer des machines virtuelles, ainsi que d'organiser des réseaux virtuels complets à l'aide de Linux Bridges et du système de fichiers ZFS.
# Table des matières
1. [Introduction](#introduction)
2. [Table des matières](#table-des-matières)
3. [Objectifs](#objectifs)
4. [Installation et Connexion à Proxmox](#installation-et-connexion-à-proxmox)
5. [Configuration du Réseau](#configuration-du-réseau)
   - [Création des ponts réseau (Linux Bridges)](#création-des-ponts-réseau-linux-bridges)
6. [Gestion des Disques avec ZFS](#gestion-des-disques-avec-zfs)
7. [Création des Machines Virtuelles](#création-des-machines-virtuelles)
   - [Configuration du Routeur Virtuel](#configuration-du-routeur-virtuel)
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

