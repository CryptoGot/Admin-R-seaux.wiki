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
