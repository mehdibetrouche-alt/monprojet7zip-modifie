# Projet Logiciel Libre : Modification de 7-Zip (LZMA SDK)

- **Réalisé par:**  Betrouche Mehdi  
- **Enseignant:**  M. Bouzidi
- **Niveau d'étude:** L1 Informatique + sciences économiques
- **Section:** B
- **Groupe:** B6
## Présentation du projet
Dans le cadre du module *Fondements du logiciel libre*, ce dépôt applique les **4 libertés fondamentales du logiciel libre** (utiliser, étudier, modifier et redistribuer).

- **Logiciel libre choisi :** 7-Zip (LZMA SDK)
- **Licence :** Domaine public / GNU LGPL

## Modification effectuée
- **Fichier modifié :** `main.c` (code source `LzmaUtil.c` sous Code::Blocks)
- **Détail :** Ajout d'une condition affichant le message de confirmation `your operation is done with success !` lorsque l'opération de compression ou de décompression réussit (`res == SZ_OK`).

## Utilisation
Compiler le projet `monprojet7zip.cbp` avec **Code::Blocks**, puis lancer l'exécutable en ligne de commande :
```cmd
monprojet7zip.exe e fichier_entree.txt fichier_sortie.lzma
```
