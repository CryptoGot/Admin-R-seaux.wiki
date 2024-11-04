# Table des matières

1. [Introduction](#introduction)
2. [Objectifs](#objectifs)
3. [Installation et Configuration du Second Proxmox](#installation-et-configuration-du-second-proxmox)
4. [Préparation du Réseau](#préparation-du-réseau)
5. [Création du Cluster](#création-du-cluster)
6. [Configuration du SAN](#configuration-du-san)
7. [Validation du Cluster et Migration des VMs](#validation-du-cluster-et-migration-des-vms)
8. [Conclusion](#conclusion)

# Introduction: 

Dans cette documentation, je vais expliquer comment mettre en place un cluster avec deux hyperviseurs Proxmox et un SAN pour le stockage partagé. Ce TP vise à renforcer nos compétences en gestion de serveurs virtuels et à nous familiariser avec le clustering et la haute disponibilité. En suivant ce guide, vous apprendrez à configurer un environnement capable de migrer les machines virtuelles entre les serveurs pour assurer la continuité de service.

# Objectifs: 
L’objectif de ce TP est de mettre en place un cluster Proxmox avec un stockage partagé via un SAN. Cela permettra de configurer un environnement de haute disponibilité, où les machines virtuelles peuvent migrer entre les hyperviseurs pour assurer la continuité de service en cas de panne. En réalisant ce TP, nous développerons des compétences essentielles en clustering, en gestion de stockage partagé et en migration de VMs.

### Installation de Proxmox :
Installez Proxmox sur la seconde machine en suivant le même processus que pour le premier hyperviseur (voir Installation et Connexion à Proxmox dans le TP1 pour les détails).
### Configuration des repositories :
Comme pour le premier Proxmox, modifiez les repositories pour accéder aux mises à jour de sécurité sans souscription. Les instructions sont également disponibles dans le TP1.
### Configuration de l’adresse IP :
Attribuez à ce deuxième Proxmox une adresse IP légèrement modifiée par rapport à celle du premier. Par exemple, si l'IP initiale est 172.16.0.1, configurez 172.16.0.201 pour ce second Proxmox.
# Préparation du Réseau:
Pour permettre la communication et la migration entre nos deux hyperviseurs, je vais configurer plusieurs interfaces réseau et créer des bridges.
1. Bridge SAN :
Créez un bridge nommé san avec l'adresse IP 10.250.HYPID.GID/24.
Dans le champ Bridge ports, sélectionnez l’interface réseau physique connectée au réseau SAN (par exemple, enp6s20) pour que le bridge puisse accéder au réseau.
Avant de valider, modifiez le MTU de l'interface enp6s20 et configurez-le à 9000 pour optimiser le transfert de données.
Si vous avez besoin d'un rappel sur la création d'un bridge, reportez-vous au TP1.
2. Bridge Migration :
Créez un bridge appelé migration avec l'adresse IP 10.250.GID.GID/24. Ce bridge sera utilisé pour le réseau de migration des VMs.
Configurez-le de la même manière que le bridge SAN, mais avec l'IP spécifiée pour la migration.
Référez-vous au TP1 si nécessaire pour les étapes de configuration.
3. Bridge LAN :
Créez un bridge lan sans adresse IP, et activez l’option VLAN aware pour gérer les VLANs si nécessaire.
Connectez ce bridge au réseau principal (LAN) en utilisant l'interface réseau dédiée.
Ce bridge permettra aux VMs de communiquer sur le réseau local.
