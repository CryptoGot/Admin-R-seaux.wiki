# Introduction
Cette documentation a pour objectif de guider l'utilisateur à travers les étapes d'installation et de configuration de Proxmox Virtual Environment, un hyperviseur de type "bare metal". Proxmox permet de créer, gérer, et administrer des machines virtuelles, ainsi que d'organiser des réseaux virtuels complets à l'aide de Linux Bridges et du système de fichiers ZFS.
# Table des matières
1. [Introduction](#Introduction)
2. [Table des matières](#Table-des-matières)
3. [Pré-requis](#pré-requis)
4. [Installation et Connexion à Proxmox](#installation-et-connexion-à-proxmox)
5. [Configuration du Réseau](#configuration-du-réseau)
   - [Création des ponts réseau (Linux Bridges)](#création-des-ponts-réseau-linux-bridges)
6. [Gestion des Disques avec ZFS](#gestion-des-disques-avec-zfs)
7. [Création des Machines Virtuelles](#création-des-machines-virtuelles)
   - [Configuration du Routeur Virtuel](#configuration-du-routeur-virtuel)
8. [Mise en place des Firewalls](#mise-en-place-des-firewalls)
9. [Conclusion](#conclusion)