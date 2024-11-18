# Table des matières

1. [Introduction](#introduction)  
2. [Objectifs](#objectifs)  
3. [Préparation de l’Environnement](#préparation-de-lenvironnement)  
4. [Installation de Windows Server et Configuration Initiale](#installation-de-windows-server-et-configuration-initiale)  
5. [Configuration du Contrôleur de Domaine](#configuration-du-contrôleur-de-domaine)  
6. [Gestion des Objets dans Active Directory](#gestion-des-objets-dans-active-directory)  
7. [Création et Application de GPO](#création-et-application-de-gpo)  
8. [Validation et Tests](#validation-et-tests)  
9. [Conclusion](#conclusion)  

---

# Introduction  

Dans ce TP, on va voir comment mettre en place un environnement Active Directory. L’idée est d’apprendre à configurer un domaine, gérer les utilisateurs et les groupes, et créer des GPO pour uniformiser les configurations. À la fin, on aura un système fonctionnel qui centralise la gestion des utilisateurs et des machines sur le réseau. Ce TP va nous permettre de mieux comprendre le fonctionnement d’Active Directory et de voir à quel point il est pratique dans une infrastructure réseau.

---

# Objectifs  

- Installer et configurer un serveur Active Directory sur Windows Server.  
- Configurer un domaine et un contrôleur de domaine.  
- Gérer les utilisateurs, groupes et machines dans Active Directory.  
- Créer des stratégies de groupe (GPO) pour appliquer des réglages au réseau.  
- Tester et valider la configuration.  

---

# Préparation de l’Environnement  

Pour commencer, on doit préparer l’environnement qui accueillera nos machines virtuelles. Voici les étapes :  

1. **Supprimer les anciens stockages**  
   Si vous avez encore des volumes ZFS des TP précédents, supprimez-les. Ensuite, créez un stockage de type *Directory* sur chaque hyperviseur pour y placer les fichiers ISO.  

2. **Télécharger les ISO nécessaires**  
   - Téléchargez l’ISO de Windows Server (version 2022 de préférence).  
   - Téléchargez aussi l’ISO des drivers *Virtio* si votre VM est basée sur du matériel virtuel.  

3. **Configurer les sous-réseaux**  
   Assurez-vous que les VMs (le serveur AD et le client) sont dans des sous-réseaux distincts. Si un routeur est configuré dans vos précédents TP, utilisez-le pour séparer les VLANs. Sinon, configurez un nouveau routeur Linux pour cette tâche.  

---

# Installation de Windows Server et Configuration Initiale  

### Étapes pour le serveur et le client :  
1. **Installer Windows Server**  
   Déployez Windows Server sur la VM qui jouera le rôle de contrôleur de domaine. Limitez la taille du disque virtuel à 50 Go.  

2. **Configurer une adresse IP fixe**  
   Attribuez une adresse IP statique à chaque machine (par exemple, `10.250.X.X`).  

3. **Changer les noms des machines**  
   Donnez un nom clair à chaque machine (par exemple, `AD-Server` et `Client01`).  

4. **Installer les drivers Virtio**  
   Montez l’ISO Virtio sur la VM et installez les drivers nécessaires.  

---

# Configuration du Contrôleur de Domaine  

1. **Installer le rôle Active Directory Domain Services (ADDS)**  
   Depuis le *Server Manager*, ajoutez le rôle ADDS. Pensez à inclure le DNS si ce n’est pas déjà fait.  

2. **Promouvoir la machine en contrôleur de domaine**  
   Une fois le rôle installé, cliquez sur *Promote this server to a domain controller* dans l’interface ADDS. Créez un nouveau domaine avec un TLD en `.lab` (par exemple, `test.lab`).  

3. **Valider l’installation**  
   Une fois le serveur redémarré, utilisez les commandes `dcdiag` et `dcdiag /test:DNS` pour vérifier que tout est en ordre.  

---

# Gestion des Objets dans Active Directory  

1. **Créer des OU**  
   Créez trois *Organizational Units* (OU) :  
   - `Utilisateurs`  
   - `Groupes`  
   - `Ordinateurs`  

2. **Ajouter des utilisateurs et des groupes**  
   - Créez un utilisateur (par exemple, votre nom) dans l’OU `Utilisateurs`.  
   - Créez un groupe `Étudiants` dans l’OU `Groupes` et ajoutez-y votre utilisateur.  

3. **Joindre le client au domaine**  
   - Configurez le client pour utiliser le serveur AD comme DNS.  
   - Ajoutez le client au domaine via les paramètres système avancés de Windows.  
   - Déplacez l’objet ordinateur dans l’OU `Ordinateurs`.  

---

# Création et Application de GPO  

1. **Créer des GPO**  
   - Créez une stratégie qui désactive la complexité des mots de passe pour simplifier la connexion des utilisateurs.  
   - Ajoutez une GPO pour autoriser les connexions RDP aux membres du groupe `Étudiants`.  

2. **Appliquer les GPO**  
   - Assurez-vous que les stratégies s’appliquent aux objets dans les OU correspondantes.  

3. **Tester les GPO**  
   Connectez-vous sur le client avec un utilisateur du groupe `Étudiants` et vérifiez que les stratégies sont appliquées.  

---

# Validation et Tests  

- **Vérifiez la connexion au domaine**  
   Connectez-vous au client avec un compte AD et vérifiez que tout fonctionne.  

- **Testez les GPO**  
   Vérifiez que les stratégies (comme l’autorisation RDP) fonctionnent correctement.  

---

# Conclusion  

Ce TP nous a permis de configurer un environnement Active Directory fonctionnel. On a appris à mettre en place un domaine, à gérer les utilisateurs et les groupes, et à utiliser des GPO pour uniformiser les configurations. Ce genre de configuration est essentiel dans une entreprise pour centraliser la gestion et garantir une sécurité réseau cohérente.

---

Vous pouvez copier-coller ce code directement dans une page de votre wiki GitHub. Il est formaté pour apparaître correctement avec les liens cliquables.
