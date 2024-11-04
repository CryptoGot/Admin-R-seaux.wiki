# Table des matières

1. [Introduction](#introduction)
2. [Objectifs](#objectifs)
3. [Prérequis](#prérequis)
4. [Installation et Configuration du Second Proxmox](#installation-et-configuration-du-second-proxmox)
5. [Préparation du Réseau](#préparation-du-réseau)
   - [Création des Linux Bridges](#création-des-linux-bridges)
6. [Création du Cluster](#création-du-cluster)
7. [Configuration du SAN](#configuration-du-san)
8. [Validation du Cluster et Migration des VMs](#validation-du-cluster-et-migration-des-vms)
9. [Conclusion](#conclusion)

# Introduction: 

Dans cette documentation, je vais expliquer comment mettre en place un cluster avec deux hyperviseurs Proxmox et un SAN pour le stockage partagé. Ce TP vise à renforcer nos compétences en gestion de serveurs virtuels et à nous familiariser avec le clustering et la haute disponibilité. En suivant ce guide, vous apprendrez à configurer un environnement capable de migrer les machines virtuelles entre les serveurs pour assurer la continuité de service.

# Objectifs: 
L’objectif de ce TP est de mettre en place un cluster Proxmox avec un stockage partagé via un SAN. Cela permettra de configurer un environnement de haute disponibilité, où les machines virtuelles peuvent migrer entre les hyperviseurs pour assurer la continuité de service en cas de panne. En réalisant ce TP, nous développerons des compétences essentielles en clustering, en gestion de stockage partagé et en migration de VMs.