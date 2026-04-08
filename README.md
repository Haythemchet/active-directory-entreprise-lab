:::xriting{variant="standard"id="41827"}
Ce projet présente la mise en place d’une petite infrastructure d’entreprise à l’aide de machines virtuelles.

L’objectif était de :

déployer un serveur Windows Server

installer Active Directory

créer des utilisateurs et des groupes

appliquer des stratégies de sécurité (GPO)

mettre en place un partage réseau

intégrer un poste client Windows au domaine

Environnement utilisé
Windows Server 2025

Windows 11 Professionnel

Oracle VirtualBox

Architecture réseau
Serveur : 192.168.1.10

Client : 192.168.1.20

Réseau interne : entreprise-net

Domaine
Domaine utilisé : entreorise.local

Éléments mis en place
Active Directory Domain Services

Groupes : IT, RH

Utilisateurs de test

GPO de sécurité

Dossier partagé avec droits différents selon les groupes

Intégration du client au domaine

Tests réalisés
Ping entre le client et le serveur

Résolution DNS du domaine

Connexion au domaine

Accès au partage réseau
Captures
Les captures d’écran du projet sont disponibles dans le dossier images.
Auteur
Haythem Chetouani
