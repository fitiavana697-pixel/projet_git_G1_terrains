# Gestion et résolution des conflits Git

Ce document décrit les conflits rencontrés lors du développement collaboratif du projet *projet_git_G1_terrains* et les étapes suivies pour les résoudre.

## Conflit lors de la fusion de la branche feature/Fitiavana-reservations-ventes

* *Auteur de la résolution :* nirinafyh88-ops (en collaboration avec fitiavana697-pixel)
* *Fichiers et dossiers impactés :* index.html, css/, pages/ et images/
* *Commit de résolution :* conflit resolue

### 1. Cause du conflit
Le conflit est survenu lors de la mise à jour de la branche feature/Fitiavana-reservations-ventes par rapport à la branche principale (main). Les deux membres de l'équipe avaient modifié simultanément les mêmes sections du code, notamment :
* La structure commune et les liens de navigation dans index.html et le dossier pages/.
* Les règles de mise en page et de style dans le dossier css/.
* L'ajout et l'organisation des ressources visuelles dans le dossier images/.

### 2. Étapes de résolution
1. *Identification des conflits :* Ouverture du projet dans *VS Code* afin de repérer les fichiers marqués en conflit et analyser les marqueurs Git (<<<<<<< HEAD, =======, >>>>>>>).
2. *Arbitrage et fusion manuelle du code :* 
   * Conservation des ajouts liés aux réservations et ventes tout en maintenant les mises à jour de la branche main.
   * Vérification de la cohérence des chemins relatifs vers les feuilles de style (css/) et les visuels (images/).
   * Suppression propre de tous les marqueurs de conflit Git.
3. *Tests et validation locale :* Lancement de l'application en local via *XAMPP* pour vérifier l'affichage de chaque page et s'assurer qu'aucun style ou lien n'était cassé.
4. *Enregistrement sur GitHub :* Validation de la résolution via les commandes git add et git commit -m "conflit resolue", suivie d'un git push.



