# Audit Paie — installations et mises à jour

Ce dépôt contient uniquement les **versions publiées** d'Audit Paie (rubrique *Releases*) :
les installations pour Windows et Mac et les mises à jour des référentiels (conventions collectives, grilles de
minima, SMIC, plafond de la Sécurité sociale).

Chaque publication est **signée** par l'éditeur : l'application vérifie la signature et l'empreinte de chaque
fichier avant de l'utiliser, et refuse tout fichier qui ne vient pas de l'éditeur ou qui a été modifié.

Aucune donnée de paie ne transite par ici : les bulletins et les dossiers restent chiffrés sur l'ordinateur de
chaque utilisateur. Ce dépôt ne contient pas le code source.

## Installer

Téléchargez la dernière version dans **Releases** (à droite de cette page) :

**Windows** : `AuditPaie-<version>-windows.zip`
1. Clic droit sur le fichier › *Extraire tout…*
2. Dans le dossier extrait, double-cliquez sur **Installer Audit Paie.bat**.
   Si Windows affiche « Windows a protégé votre ordinateur » : *Informations complémentaires* › *Exécuter quand même*.
3. Audit Paie s'ouvre ; un raccourci est créé sur le Bureau et dans le menu Démarrer.

**Mac** (processeurs Apple M1 et suivants, macOS 15 ou plus récent) : `AuditPaie-<version>-mac.zip`
1. Double-cliquez sur le fichier pour le décompresser, puis glissez **Audit Paie** dans **Applications**.
2. Au premier lancement, si le Mac refuse d'ouvrir l'application : *Réglages Système* › *Confidentialité et
   sécurité* › en bas, *Ouvrir quand même* à côté de « Audit Paie ».

## Mises à jour

Elles sont **automatiques** : à chaque ouverture (une fois par jour), Audit Paie récupère les nouveaux
référentiels publiés et prépare les nouvelles versions du logiciel, qui s'installent au démarrage suivant
(l'ancienne version est conservée en sauvegarde). Vos dossiers sont conservés.
