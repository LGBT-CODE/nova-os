# NOVA OS

NOVA OS est un système Linux Debian léger, en français, avec une interface XFCE personnalisée bleu nuit et violet. L'image démarre en mode Live et propose aussi l'installation complète sur un disque choisi par l'utilisateur.

## Objectif

Fournir une image ISO démarrable depuis une clé USB, utilisable en mode Live sans modifier les disques. L'image inclut l'installateur Debian Live : l'utilisateur peut installer le système complet sur un disque choisi, avec un système de fichiers normal. Les documents et logiciels installés sont alors conservés après redémarrage ; l'espace disque est utilisé au fur et à mesure, sans réserve fixe de plusieurs centaines de Go.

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

Le stockage interne n'est pas encore identifié. Pendant l'installation, choisir explicitement le disque externe destiné à NOVA OS et vérifier son modèle/capacité avant de valider le partitionnement : le disque choisi sera formaté et son contenu effacé. Ne pas sélectionner le disque interne du PC.

## Construction

Le workflow GitHub Actions construit l'ISO et la publie comme artefact téléchargeable lorsque la construction réussit.

## État

Projet en préparation et en cours de validation. Une ISO ne doit être considérée prête qu'après réussite du workflow et tests de démarrage sur le matériel cible.
