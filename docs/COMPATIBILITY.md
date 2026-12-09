# Compatibilité matérielle

## Cible connue
Intel Celeron N2840, 2 Go de RAM, démarrage USB, clé USB 32 Go.

## Points à confirmer avant de choisir l'ISO
1. Le processeur est x86_64, mais le firmware peut être BIOS classique, UEFI 32 bits ou UEFI 64 bits.
2. Le BIOS indiquant « SATA None » ne permet pas de conclure à l'absence de stockage : un eMMC peut être présent.
3. Le modèle exact de la carte Wi-Fi reste inconnu.

## Image initiale
La configuration actuelle utilise Syslinux : elle vise le démarrage BIOS/Legacy. La prise en charge UEFI (32 ou 64 bits) n'est pas encore intégrée ni validée. Ne pas supposer que le choix « UEFI OS » fonctionnera avec cette première image.

## Sécurité
Démarrer sur l'entrée USB Live uniquement. Ne pas lancer d'installateur. Sauvegarder les données importantes avant tout futur test d'installation.
