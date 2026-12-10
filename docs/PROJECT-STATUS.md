# NOVA OS — état du projet

Le dépôt est accessible en lecture et en écriture via la connexion actuelle.

## Configuration cible
- Base envisagée : Debian Live
- Bureau : XFCE
- Langue : français
- Matériel cible connu : Intel Celeron N2840, 2 Go de RAM

## Vérifications indispensables avant une image démarrable
- Identifier si le firmware est UEFI 32 bits ou 64 bits (ou BIOS classique).
- Identifier le stockage interne réellement présent.
- Identifier la carte Wi-Fi et confirmer le paquet de firmware nécessaire.
- Tester le démarrage Live USB sans lancer d'installation ni effacer de données.

## Dernier test matériel (10 décembre 2026)
- La clé USB démarre : le noyau et Debian se lancent jusqu'à l'invite `login:` en console texte.
- Le bureau graphique (LightDM/XFCE) ne démarre pas : cause à diagnostiquer.
- Connexion Live par défaut : utilisateur `user`, mot de passe `live` (rien ne s'affiche à la frappe).
- Étape suivante : lancer `nova-diag` sur le PC et relever le mode de démarrage (BIOS/UEFI), la carte graphique et les erreurs LightDM/Xorg.

Ce dépôt est en phase de préparation ; aucune image ISO n'est déclarée prête ou testée à ce stade.
