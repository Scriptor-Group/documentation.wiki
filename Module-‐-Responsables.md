# Tutoriel : Gestion des Responsables dans une Affaire

![image](https://github.com/Scriptor-Group/documentation/assets/4999786/b1045423-1ec3-4f85-8777-2c8332efccc9)

Ce module permet de gérer les métiers et les personnes ayant la visibilité sur une affaire. Il est conçu pour s'assurer que les informations pertinentes sont accessibles uniquement aux personnes autorisées.

### Interface "Gestion des responsables du dossier"
![Capture d’écran 2024-05-27 à 08 02 35](https://github.com/Scriptor-Group/documentation/assets/4999786/3e0f0bfa-5df3-4966-b7c4-796a48797626)

### Interface "Modifier l'attribution du dossier"
![Capture d’écran 2024-05-27 à 08 02 45](https://github.com/Scriptor-Group/documentation/assets/4999786/02073cfe-c2b0-4d2f-97e7-0aee28d48827)


## 1. Accéder à la Gestion des Responsables

Sur la fiche affaire, la section "Responsables du dossier" affiche les métiers et les personnes ayant accès à l'affaire. 

## 2. Composants de la Section

1. **Métiers Actifs**
   - **Description** : Liste des métiers qui ont la visibilité sur l'affaire.
   - **Exemple** : Commercial, Visite technique, Administratif, Suivi de chantier, Urbanisme, Bureau d'étude.
   - **Utilisation** : Chaque métier représenté indique que les membres de ce métier ont accès à l'affaire.

2. **Personnes Attribuées**
   - **Description** : Liste des personnes rattachées à chaque métier et ayant la visibilité sur l'affaire.
   - **Exemple** : Marvin SANT en tant que Commercial.
   - **Utilisation** : Affiche les noms des personnes spécifiques responsables au sein de chaque métier.

3. **Bouton "Consulter les responsables"**
   - **Description** : Ouvre une popup permettant de visualiser les métiers actifs et les personnes attribuées.
   - **Utilisation** : Cliquez pour voir la liste détaillée des responsables par métier.

4. **Bouton "Modifier l'attribution du dossier"**
   - **Description** : Permet de changer les métiers attribués à l'affaire.
   - **Utilisation** : Cliquez pour ouvrir un popup avec un sélecteur de métiers et modifier les attributions.

## 3. Gestion des Visibilités

1. **Consulter les Responsables**
   - Cliquez sur "Consulter les responsables".
   - Une popup s'ouvrira affichant les métiers actifs et les personnes attribuées.
   - Utilisez cette vue pour vérifier qui a accès à l'affaire.

2. **Modifier l'Attribution du Dossier**
   - Cliquez sur "Modifier l'attribution du dossier".
   - Une popup avec un sélecteur de métiers s'ouvrira.
   - Sélectionnez ou désélectionnez les métiers à attribuer à l'affaire.
   - Confirmez pour sauvegarder les changements.

## Règles de Gestion

- **Visibilité par Métier** : Les métiers indiqués ont la visibilité sur l'affaire. Seuls les membres de ces métiers peuvent accéder aux informations de l'affaire.
- **Gestion des Membres** : Seuls les managers peuvent ajouter ou retirer des personnes de leurs métiers respectifs sur une affaire.
- **Modification des Attributions** : Les modifications des métiers attribués peuvent être effectuées via le bouton "Modifier l'attribution du dossier".

## Exemple de Procédure

1. **Vérifier les Responsables**
   - Accédez à la fiche affaire de Jean Dupont.
   - Cliquez sur "Consulter les responsables".
   - Vérifiez les métiers actifs et les personnes attribuées.

2. **Ajouter un Métier**
   - Cliquez sur "Modifier l'attribution du dossier".
   - Dans la popup, sélectionnez "Suivi de chantier".
   - Confirmez pour ajouter ce métier à l'affaire.

3. **Ajouter une Personne à un Métier (Manager uniquement)**
   - Un manager du métier "Suivi de chantier" peut ajouter des membres à ce métier.
   - Accédez à la gestion des membres via le module de l'ERP spécifique à la gestion des utilisateurs.

# Conclusion

La gestion des responsables dans une affaire permet une administration précise des accès et des responsabilités. En suivant ce tutoriel, vous pouvez efficacement gérer qui a la visibilité sur les informations d'une affaire, assurer une répartition claire des tâches et maintenir la sécurité des données au sein de votre ERP.