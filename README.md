# Réinstallation propre de Windows 10 sur PC physique (Rufus)

## Description du projet
L'objectif de ce lab était de prendre un ancien PC, de monter une clé USB bootable avec Rufus et de refaire une installation complète à zéro (*Clean Install*) de Windows 10. 

Ce projet permet de valider les étapes de préparation d'un média de démarrage, la configuration du BIOS/UEFI pour booter sur USB et le nettoyage des partitions du disque dur.

---

### Matériel et outils
* **Média :** Clé USB de 16 Go
* **Logiciel :** Rufus (Dernière version)
* **Image :** ISO Windows 10 64 bits
* **Poste cible :** Ordinateur de bureau (matériel de récupération)

---

### Étapes de réalisation

#### 1. Création de la clé USB avec Rufus
* Téléchargement de l'ISO officielle de Windows 10.
* Configuration dans Rufus :
  * **Schéma de partition :** MBR (pour assurer la compatibilité avec le BIOS Legacy du vieux PC) ou GPT (si UEFI).
  * **Système de fichiers :** NTFS.
* Lancement du flash et création du média bootable.

#### 2. Démarrage sur la clé (BIOS/UEFI)
* Branchement de la clé sur le PC cible.
* Accès au BIOS avec la touche dédiée (`F2` / `DEL` / `F12` selon la carte mère).
* Modification de la séquence de démarrage (*Boot Order*) pour mettre la clé USB en première priorité.
* Sauvegarde des paramètres et redémarrage.

#### 3. Installation et gestion du disque
* Lancement de l'installateur Windows 10.
* Choix de l'option **Installation personnalisée (Avancé)**.
* **Nettoyage du disque :** Suppression de toutes les anciennes partitions existantes pour effacer l'ancien système et repartir sur un espace non alloué propre.
* Sélection de l'espace non alloué et lancement de l'installation.

#### 4. Post-installation
* Passage de la configuration initiale de Windows (OOBE) pour créer le compte utilisateur local.
* Vérification rapide dans le **Gestionnaire de périphériques** pour s'assurer que les pilotes de base sont fonctionnels.
* Lancement de Windows Update pour aller chercher les derniers drivers et mises à jour de sécurité.

---

### Résultat
Le PC a été complètement remis à neuf. Le système démarre sans problème, le disque dur est propre et la machine est de nouveau fonctionnelle pour du travail de bureau ou des tests.

![Preuve photo - Installation terminée](./images/Win10-Succes.png)
