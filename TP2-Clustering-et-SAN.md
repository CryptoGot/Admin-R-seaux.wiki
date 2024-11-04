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
![image](https://github.com/user-attachments/assets/6bd99201-ffad-4100-b993-59f412241b34)
2. Bridge Migration :
Créez un bridge appelé migration avec l'adresse IP 10.250.GID.GID/24. Ce bridge sera utilisé pour le réseau de migration des VMs.
Configurez-le de la même manière que le bridge SAN, mais avec l'IP spécifiée pour la migration.
Référez-vous au TP1 si nécessaire pour les étapes de configuration.
![image](https://github.com/user-attachments/assets/85e0bac1-f3fc-4079-b4e9-2fa99497c0ab)
3. Bridge LAN :
Créez un bridge lan sans adresse IP, et activez l’option VLAN aware pour gérer les VLANs si nécessaire.
Connectez ce bridge au réseau principal (LAN) en utilisant l'interface réseau dédiée.
Ce bridge permettra aux VMs de communiquer sur le réseau local.
![image](https://github.com/user-attachments/assets/c213730b-1a28-4557-aa3e-a8c8937b9983)
# Création du Cluster:
Pour établir un cluster entre nos deux hyperviseurs, suivez les étapes ci-dessous. Cela permettra la gestion centralisée et la migration des VMs entre les deux nœuds.
1. Création du Cluster sur le Premier Hyperviseur :
Cluster > Create Cluster dans l'interface Proxmox du premier hyperviseur.
Choisissez un nom pour le cluster, par exemple cluster-GID.
Sélectionnez le bridge migration comme Cluster Network pour utiliser le réseau de migration lors des déplacements de VMs entre les hyperviseurs.
Validez la création du cluster.
![image](https://github.com/user-attachments/assets/720a5a7d-1330-439f-94bf-9a73f51b643e)

2. Ajout du Second Hyperviseur au Cluster :
Sur le premier hyperviseur, allez dans Datacenter > Cluster et cliquez sur Join Information pour obtenir la commande d'invitation.
Connectez-vous ensuite au second hyperviseur et accédez à Datacenter > Cluster.
Utilisez la commande d'invitation pour rejoindre le cluster. Cela permettra au second hyperviseur de se connecter au cluster créé sur le premier.
![image](https://github.com/user-attachments/assets/69dbd96d-81ef-4cd3-a891-b16624377835)

3. Configuration des Paramètres de Migration :
Une fois le cluster créé, allez dans Datacenter > Options > Migration Settings.
Configurez l’utilisation du réseau migration pour les migrations de VMs afin de garantir une utilisation optimale du réseau dédié.  
![image](https://github.com/user-attachments/assets/dd3208e4-08d3-4116-a1e5-6d81945a265f)
![image](https://github.com/user-attachments/assets/1aaea67c-7920-4a7f-a255-47e829b637fc)

# Configuration du SAN:
Pour partager un espace de stockage entre les hyperviseurs de notre cluster, nous allons configurer un SAN (Storage Area Network) en utilisant un stockage iSCSI et un volume LVM partagé.
### Étapes pour configurer le SAN: 
1. Ajout du Stockage iSCSI:
Accédez à Datacenter > Storage > Add > iSCSI depuis l'interface Proxmox.
Donnez un nom au stockage, par exemple SAN.
Entrez l'adresse Portal du SAN, qui doit correspondre à l'adresse IP du serveur SAN, par exemple 10.250.HYPID.1.
Assurez-vous que l'option Nodes est configurée sur All pour que tous les nœuds du cluster aient accès au stockage iSCSI.
Cliquez sur Add pour ajouter le stockage.
2. Création d'un Volume LVM Partagé:
Une fois le stockage iSCSI ajouté, retournez dans Datacenter > Storage > Add > LVM.
Sélectionnez le disque iSCSI que vous venez de créer comme Base Volume.
Donnez un nom au volume LVM (par exemple, Shared-LVM).
Cochez l'option Shared pour permettre le partage de ce volume entre les hyperviseurs du cluster.
Cliquez sur Add pour finaliser la création du volume LVM.
![image](https://github.com/user-attachments/assets/be01785b-f68c-4e97-a5ab-b38acfe7c210)

3. Vérification de la Configuration:
Une fois le SAN configuré, allez dans la section Storage pour vérifier que le stockage iSCSI et le volume LVM partagé apparaissent bien sur chaque nœud du cluster.
Assurez-vous que le SAN est accessible depuis chaque hyperviseur, ce qui est essentiel pour la migration des VMs et la gestion des ressources de stockage.
# Validation du Cluster et Migration des VMs:
Une fois le SAN configuré et le cluster établi, nous pouvons procéder à la migration des VMs entre les hyperviseurs. Cette fonctionnalité permet de déplacer des VMs d’un nœud à un autre au sein du cluster, tout en maintenant leur état.
![image](https://github.com/user-attachments/assets/40e5e803-c5f2-44a8-b2c2-ece6fe156956)

### Étapes pour Migrer une VM:
1. Accédez à la VM à Migrer :
Dans l’interface Proxmox, sélectionnez la VM que vous souhaitez migrer.
Assurez-vous que cette VM est stockée sur le SAN ou un volume partagé, pour faciliter la migration entre les hyperviseurs.
2. Lancer la Migration :
Une fois la VM sélectionnée, cliquez sur More > Migrate dans le menu supérieur.
Une fenêtre de migration s’affiche. Choisissez le nœud de destination (l’autre hyperviseur) dans le champ Target Node.
Assurez-vous que l’option Online Migration est cochée si vous souhaitez migrer la VM sans interruption de service (cette option est possible si la VM est compatible).
Cliquez sur Migrate pour lancer le processus.
3. Surveillance de la Migration:
Suivez la progression de la migration dans l’interface Proxmox. La migration peut prendre quelques minutes, en fonction de la taille et de l’activité de la VM.
Une fois la migration terminée, vérifiez que la VM fonctionne correctement sur le nœud de destination.
### Points à Vérifier avant une Migration
Configuration du Réseau : Assurez-vous que les réseaux utilisés par la VM (LAN, SAN, migration) sont bien configurés sur le nœud de destination pour éviter des interruptions de connexion.
Stockage Partagé : La VM doit être sur un stockage partagé (comme le SAN) pour que la migration soit possible entre les nœuds.
Ressources Disponibles : Vérifiez que le nœud de destination dispose de suffisamment de ressources (CPU, RAM) pour accueillir la VM.
# Conclusion:

Cette documentation a permis de voir comment installer et configurer un cluster Proxmox avec un réseau bien structuré, des bridges pour la communication entre hyperviseurs, et un SAN partagé pour le stockage centralisé. Grâce à cette configuration, on peut répartir les charges, migrer les VMs sans interruption, et optimiser l’efficacité de l’infrastructure. Ces bases offrent un environnement virtualisé solide et adaptable, prêt pour des améliorations futures.












