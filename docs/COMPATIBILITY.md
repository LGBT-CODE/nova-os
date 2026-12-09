# Compatibilité matérielle

## Cible connue
Intel Celeron N2840, 2 Go de RAM, démarrage USB, clé USB 32 Go.

## Points à confirmer avant de choisir l'ISO
1. Le processeur est x86_64, mais le firmware peut être BIOS classique, UEFI 32 bits ou UEFI 64 bits.
2. Le BIOS indiquant « SATA None » ne permet pas de conclure à l'absence de stockage : un eMMC peut être présent.
3. Le modèle exact de la carte Wi-Fi reste inconnu.

## Image initiale
Le workflow produit une image Debian Live amd64 hybride (BIOS + UEFI 64 bits). Elle n'est pas garantie compatible avec un firmware UEFI 32 bits.

## Sécurité
Démarrer sur l'entrée USB Live uniquement. Ne pas lancer d'installateur. Sauvegarder les données importantes avant tout futur test d'installation.
