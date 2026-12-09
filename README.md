# NOVA OS

NOVA OS est un projet de système Linux Live USB léger, en français, avec une interface XFCE personnalisée bleu nuit et violet.

## Objectif

Fournir une image ISO démarrable depuis une clé USB, sans installation automatique sur le PC. Le système doit pouvoir être essayé en mode Live avant toute décision d'installation.

## Matériel cible connu

- Processeur : Intel Celeron N2840 (architecture CPU 64 bits)
- Mémoire : 2 Go de RAM
- Démarrage USB : pris en charge
- Clé USB de test : 32 Go
- Type et capacité du stockage interne : à identifier
- Type de firmware : à identifier (BIOS classique, UEFI 32 bits ou UEFI 64 bits)

## Choix techniques

- Base : Debian 12 (Bookworm) Live
- Architecture construite : amd64
- Bureau : XFCE
- Langue et clavier par défaut : français
- Démarrage visé pour la première image : BIOS/Legacy (Syslinux). La compatibilité UEFI n'est pas encore validée.
- Réseau : NetworkManager et firmwares courants

## Limites de compatibilité connues

Un processeur 64 bits ne garantit pas que le firmware UEFI soit lui aussi 64 bits. Si ce PC possède un UEFI 32 bits, cette image amd64 pourrait ne pas démarrer en mode UEFI. Il faudra alors confirmer le mode de démarrage avant de choisir une image adaptée.

Le stockage interne n'est pas encore identifié. Le mode Live est donc la première cible : ne pas lancer d'installation sur disque.

## Construction

Le workflow GitHub Actions construit l'ISO et la publie comme artefact téléchargeable lorsque la construction réussit.

## État

Projet en préparation et en cours de validation. Une ISO ne doit être considérée prête qu'après réussite du workflow et tests de démarrage sur le matériel cible.
