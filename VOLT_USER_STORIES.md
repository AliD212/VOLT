# VOLT / TRAINING — User Stories et critères d’acceptation

> Backlog fonctionnel de VOLT / TRAINING.  
> Version de travail : 28 décembre 2026.

## 1. Présentation du projet

VOLT est une application de fitness centrée sur le suivi et la motivation autour des pompes. L’application est prévue sous forme de PWA, installable depuis un navigateur sur Android et iOS.

### Principes retenus

- Interface principalement noire, texte clair et accent orange `#FFA800`.
- Utilisation de la caméra frontale du téléphone pour analyser les mouvements.
- Détection et comptage réalisés localement sur le téléphone.
- Une pompe n’est comptabilisée que si le mouvement complet et la posture respectent les règles de validation.
- Les vidéos ne sont pas envoyées au serveur dans le fonctionnement nominal.
- Le calendrier est présenté sous forme de grille, sans frise chronologique.
- Les jours avec une activité validée sont mis en évidence en orange.
- La bannière du profil est également utilisée en arrière-plan de la carte de classement.
- Les classements comprennent uniquement les onglets **Général** et **Ce mois-ci**.

### Acteurs

| Acteur | Description |
|---|---|
| Visiteur | Personne qui consulte l’application sans être connectée. |
| Utilisateur | Personne disposant d’un compte VOLT. |
| Service de détection | Composant local qui analyse les images et détecte les points corporels. |
| Système | Services qui enregistrent les séances, calculent les statistiques et alimentent les classements. |

---

## 2. Comptes et authentification

### US-01 — Créer un compte

**En tant que** visiteur,  
**je veux** créer un compte,  
**afin de** pouvoir utiliser VOLT et sauvegarder ma progression.

**Critères d’acceptation :**

- [ ] Étant donné que je suis sur l’écran d’inscription, lorsque je renseigne les champs obligatoires avec des informations valides et que je valide, alors mon compte est créé.
- [ ] Étant donné qu’un champ obligatoire est vide ou invalide, lorsque je valide le formulaire, alors un message explicite indique le problème et le compte n’est pas créé.
- [ ] Étant donné que l’adresse e-mail est déjà associée à un compte, lorsque je tente de m’inscrire, alors l’application m’indique que cette adresse est déjà utilisée.
- [ ] Étant donné que la création du compte réussit, lorsque le traitement se termine, alors je suis informé de la réussite et peux accéder à mon espace utilisateur.

**À préciser :** champs exacts, règles de mot de passe et éventuelle confirmation de l’adresse e-mail.

### US-02 — Se connecter

**En tant que** utilisateur inscrit,  
**je veux** me connecter,  
**afin de** accéder à mes données personnelles.

**Critères d’acceptation :**

- [ ] Étant donné que je suis sur l’écran de connexion, lorsque je saisis des identifiants valides, alors une session authentifiée est ouverte.
- [ ] Étant donné que les identifiants sont incorrects, lorsque je valide, alors l’accès est refusé et un message d’erreur est affiché.
- [ ] Étant donné que je suis connecté, lorsque j’ouvre une page réservée aux utilisateurs, alors je peux y accéder sans devoir me reconnecter à chaque navigation.

**À préciser :** durée de session et récupération du mot de passe.

### US-03 — Se déconnecter

**En tant que** utilisateur connecté,  
**je veux** me déconnecter,  
**afin de** protéger l’accès à mon compte.

**Critères d’acceptation :**

- [ ] Étant donné que je suis connecté, lorsque je déclenche la déconnexion, alors ma session est invalidée.
- [ ] Étant donné que je suis déconnecté, lorsque j’essaie d’accéder à une page protégée, alors je suis redirigé vers la connexion.

---

## 3. Entraînement et comptage automatique

### US-04 — Démarrer une séance

**En tant que** utilisateur connecté,  
**je veux** démarrer une séance,  
**afin de** compter mes pompes.

**Critères d’acceptation :**

- [ ] Étant donné que je suis sur l’écran d’entraînement, lorsque j’appuie sur « Commencer », alors l’application demande l’autorisation d’utiliser la caméra frontale si nécessaire.
- [ ] Étant donné que l’autorisation caméra est accordée et que la caméra est disponible, lorsque l’initialisation se termine, alors le flux vidéo et l’analyse de posture peuvent démarrer.
- [ ] Étant donné que l’autorisation est refusée ou que la caméra est indisponible, lorsque je tente de démarrer, alors la séance ne commence pas et une explication est affichée.
- [ ] Étant donné qu’une séance est en cours, lorsque je consulte l’écran, alors le compteur et l’état de détection sont visibles.

**À préciser :** consignes de placement du téléphone, pause et appareils pris en charge.

### US-05 — Détecter les articulations

**En tant que** utilisateur,  
**je veux** que l’application détecte les points clés de mon corps,  
**afin de** pouvoir analyser ma posture.

**Critères d’acceptation :**

- [ ] Étant donné que la caméra fonctionne, lorsque l’utilisateur entre dans le champ, alors le système tente d’identifier les points corporels nécessaires à l’analyse.
- [ ] Étant donné que les points nécessaires ne sont pas suffisamment visibles ou fiables, lorsque l’analyse est effectuée, alors aucune répétition n’est validée.
- [ ] Étant donné que le corps est correctement visible, lorsque les points sont détectés avec une fiabilité suffisante, alors les données de posture sont transmises au module de validation.

**À préciser :** modèle de détection, seuil de confiance, éclairage et points corporels requis.

### US-06 — Valider la posture

**En tant que** utilisateur,  
**je veux** que seules les pompes réalisées avec une posture correcte soient acceptées,  
**afin de** garantir la qualité du comptage.

**Critères d’acceptation :**

- [ ] Étant donné que l’utilisateur réalise une répétition, lorsque l’alignement du corps ne respecte pas les règles définies, alors la répétition est refusée.
- [ ] Étant donné que les données de pose sont insuffisantes ou ambiguës, lorsque le système ne peut pas vérifier la posture, alors la répétition n’est pas comptabilisée.
- [ ] Étant donné que la posture respecte les règles de validation, lorsque le mouvement est analysé, alors la répétition peut poursuivre le cycle de validation.
- [ ] Étant donné qu’une répétition est refusée, lorsque le refus est détecté, alors le compteur reste inchangé.

**À préciser :** règles biomécaniques, alignement, amplitude, angles et tolérances.

### US-07 — Compter une pompe complète

**En tant que** utilisateur,  
**je veux** que le compteur augmente uniquement après une pompe complète et valide,  
**afin de** disposer d’un résultat fiable.

**Critères d’acceptation :**

- [ ] Étant donné que l’utilisateur est en position haute valide, lorsqu’il descend vers une position basse conforme puis remonte vers une position haute conforme, alors une répétition est comptabilisée.
- [ ] Étant donné que l’utilisateur ne réalise qu’une descente ou une remontée incomplète, lorsque le mouvement s’arrête, alors aucune répétition n’est ajoutée.
- [ ] Étant donné qu’une pompe a déjà été comptabilisée, lorsque l’utilisateur reste en position haute ou basse, alors le même mouvement n’est pas compté plusieurs fois.
- [ ] Étant donné qu’une étape du cycle est invalide, lorsque le cycle se termine, alors le compteur n’augmente pas.

**Cycle de référence :** position haute → descente → position basse → remontée. Les seuils devront être calibrés par des tests.

### US-08 — Consulter le compteur en direct

**En tant que** utilisateur,  
**je veux** voir le nombre de pompes validées pendant ma séance,  
**afin de** suivre ma performance.

**Critères d’acceptation :**

- [ ] Étant donné qu’une séance est en cours, lorsqu’une pompe complète est validée, alors le compteur affiché augmente de 1.
- [ ] Étant donné qu’une répétition est refusée, lorsque le système la rejette, alors le compteur ne change pas.
- [ ] Étant donné que la détection perd temporairement le corps, lorsque les points corporels ne sont plus fiables, alors aucune répétition n’est ajoutée pendant cette période.

### US-09 — Terminer une séance

**En tant que** utilisateur,  
**je veux** terminer ma séance,  
**afin de** sauvegarder mon résultat.

**Critères d’acceptation :**

- [ ] Étant donné qu’une séance est en cours, lorsque je choisis de terminer, alors le comptage s’arrête.
- [ ] Étant donné que la séance est terminée, lorsque le récapitulatif s’affiche, alors il présente au minimum le nombre de répétitions validées.
- [ ] Étant donné que l’enregistrement réussit, lorsque la séance est sauvegardée, alors elle est disponible dans l’historique et prise en compte dans les statistiques.
- [ ] Étant donné que l’enregistrement échoue, lorsque le serveur ne confirme pas la sauvegarde, alors l’application indique que les données n’ont pas été enregistrées.

**À préciser :** autres données du récapitulatif (durée, date, objectif atteint, etc.).

### US-10 — Gérer une interruption de séance

**En tant que** utilisateur,  
**je veux** être informé si la caméra ou l’analyse est interrompue,  
**afin de** ne pas fausser mon résultat.

**Critères d’acceptation :**

- [ ] Étant donné qu’une séance est en cours, lorsque la caméra est interrompue ou que son accès est perdu, alors le comptage est suspendu.
- [ ] Étant donné que l’analyse reprend, lorsque les points corporels sont de nouveau fiables, alors le comptage peut reprendre selon les règles définies.
- [ ] Étant donné que la séance est interrompue, lorsque l’utilisateur est informé, alors l’interface indique clairement que le comptage est suspendu.

---

## 4. Accueil, objectifs et calendrier

### US-11 — Consulter l’accueil

**En tant que** utilisateur connecté,  
**je veux** voir un résumé de ma progression sur l’accueil,  
**afin de** connaître mon activité du jour.

**Critères d’acceptation :**

- [ ] Étant donné que je suis connecté, lorsque j’ouvre l’accueil, alors je vois mon objectif quotidien et ma progression du jour.
- [ ] Étant donné que j’ai réalisé des séances aujourd’hui, lorsque l’accueil charge mes données, alors la progression reflète les répétitions validées et enregistrées.
- [ ] Étant donné qu’aucune séance n’a encore été réalisée aujourd’hui, lorsque l’accueil s’affiche, alors la progression indique zéro.

**À préciser :** statistiques supplémentaires visibles sur l’accueil.

### US-12 — Consulter et suivre un objectif quotidien

**En tant que** utilisateur,  
**je veux** visualiser mon objectif quotidien de pompes,  
**afin de** suivre ma régularité.

**Critères d’acceptation :**

- [ ] Étant donné que l’objectif quotidien est défini, lorsque j’ouvre l’accueil, alors l’objectif et la progression sont affichés.
- [ ] Étant donné que j’enregistre des pompes valides, lorsque la progression est recalculée, alors seules les répétitions enregistrées sont prises en compte.
- [ ] Étant donné que la progression atteint ou dépasse l’objectif, lorsque l’accueil est actualisé, alors l’objectif est indiqué comme atteint.

**À préciser :** objectif fixe, personnalisable ou calculé automatiquement.

### US-13 — Consulter le calendrier d’activité

**En tant que** utilisateur,  
**je veux** consulter un calendrier,  
**afin de** visualiser les jours où j’ai réalisé mon activité.

**Critères d’acceptation :**

- [ ] Étant donné que j’ouvre le calendrier, lorsque les données sont chargées, alors une grille de jours du mois est affichée.
- [ ] Étant donné qu’au moins une séance validée est enregistrée pour une date, lorsque le calendrier s’affiche, alors le jour correspondant est mis en évidence en orange `#FFA800`.
- [ ] Étant donné qu’aucune séance n’est enregistrée pour une date, lorsque le calendrier s’affiche, alors le jour n’est pas marqué comme accompli.
- [ ] Étant donné que je change de mois, lorsque le nouveau mois est affiché, alors les jours et les activités correspondent au mois sélectionné.
- [ ] Le calendrier ne présente pas de frise chronologique ou de timeline.

### US-14 — Consulter le détail d’une journée

**En tant que** utilisateur,  
**je veux** consulter les informations d’un jour du calendrier,  
**afin de** connaître mon activité à cette date.

**Critères d’acceptation :**

- [ ] Étant donné qu’un jour comporte une activité enregistrée, lorsque je le sélectionne, alors l’application affiche les informations disponibles pour cette journée.
- [ ] Étant donné qu’un jour ne comporte aucune activité, lorsque je le sélectionne, alors l’application indique qu’aucune séance n’est enregistrée.

**À préciser :** informations exactes du détail quotidien.

---

## 5. Classements

### US-15 — Consulter le classement général

**En tant que** utilisateur,  
**je veux** consulter le classement général,  
**afin de** comparer ma progression à celle des autres utilisateurs.

**Critères d’acceptation :**

- [ ] Étant donné que j’ouvre la page Classements, lorsque l’onglet « Général » est sélectionné, alors le classement général est affiché.
- [ ] Étant donné que le classement est chargé, lorsque les résultats sont présentés, alors chaque entrée affiche les informations publiques prévues et le score correspondant.
- [ ] Étant donné que mon compte figure dans le classement, lorsque la liste est affichée, alors ma position est identifiable.

**À préciser :** métrique classée, égalités, période de calcul et règles anti-triche.

### US-16 — Consulter le classement du mois

**En tant que** utilisateur,  
**je veux** consulter le classement « Ce mois-ci »,  
**afin de** comparer les performances sur le mois en cours.

**Critères d’acceptation :**

- [ ] Étant donné que je suis sur la page Classements, lorsque je sélectionne « Ce mois-ci », alors seuls les résultats de la période mensuelle définie sont affichés.
- [ ] Étant donné que le mois change, lorsque le classement mensuel est recalculé, alors les résultats correspondent au nouveau mois.
- [ ] Étant donné que le classement mensuel est vide, lorsque je l’ouvre, alors un état vide explicite est affiché.

**À préciser :** fuseau horaire, dates de début et de fin, et métrique.

### US-17 — Consulter une carte de classement

**En tant que** utilisateur,  
**je veux** voir une carte de profil dans le classement,  
**afin de** reconnaître les autres participants.

**Critères d’acceptation :**

- [ ] Étant donné qu’un utilisateur apparaît dans le classement, lorsque sa carte est affichée, alors elle présente les informations publiques autorisées.
- [ ] Étant donné qu’un utilisateur possède une bannière, lorsque sa carte de classement est affichée, alors cette bannière est utilisée en arrière-plan.
- [ ] Étant donné qu’un utilisateur ne possède pas de bannière, lorsque sa carte est affichée, alors un arrière-plan par défaut est utilisé.
- [ ] Les onglets « Général » et « Ce mois-ci » sont disponibles.
- [ ] Aucun onglet « Mes amis » n’est proposé.

---

## 6. Profil et réussites

### US-18 — Consulter son profil

**En tant que** utilisateur,  
**je veux** consulter mon profil,  
**afin de** retrouver mes informations et ma progression.

**Critères d’acceptation :**

- [ ] Étant donné que je suis connecté, lorsque j’ouvre mon profil, alors ma photo, ma bannière et les informations de profil prévues sont affichées.
- [ ] Étant donné que mon profil ne possède pas de photo ou de bannière, lorsque celui-ci est affiché, alors des visuels par défaut sont utilisés.
- [ ] Aucun niveau utilisateur n’est présenté sur le profil.

### US-19 — Modifier sa photo de profil

**En tant que** utilisateur,  
**je veux** modifier ma photo de profil,  
**afin de** personnaliser mon compte.

**Critères d’acceptation :**

- [ ] Étant donné que je consulte mon profil, lorsque j’utilise l’action de modification sur la photo, alors je peux sélectionner une nouvelle image.
- [ ] Étant donné que le fichier sélectionné respecte les contraintes définies, lorsque l’envoi réussit, alors la nouvelle photo est affichée sur mon profil.
- [ ] Étant donné que le fichier est invalide ou que l’envoi échoue, lorsque je tente la modification, alors un message d’erreur est affiché et l’ancienne photo est conservée.

**À préciser :** formats, taille maximale et recadrage.

### US-20 — Modifier sa bannière

**En tant que** utilisateur,  
**je veux** modifier ma bannière,  
**afin de** personnaliser mon profil et ma carte de classement.

**Critères d’acceptation :**

- [ ] Étant donné que je consulte mon profil, lorsque j’utilise l’action de modification sur la bannière, alors je peux sélectionner une nouvelle image.
- [ ] Étant donné que la nouvelle bannière est acceptée et enregistrée, lorsque mon profil ou ma carte de classement est affiché, alors la nouvelle bannière apparaît aux deux endroits.
- [ ] Étant donné que l’envoi échoue, lorsque la modification est tentée, alors l’ancienne bannière reste utilisée.

**À préciser :** formats, taille maximale et dimensions recommandées.

### US-21 — Consulter ses réussites

**En tant que** utilisateur,  
**je veux** consulter mes réussites,  
**afin de** visualiser les objectifs ou étapes que j’ai accomplis.

**Critères d’acceptation :**

- [ ] Étant donné que j’ouvre la section « Mes réussites », lorsque les données sont chargées, alors les réussites obtenues sont affichées.
- [ ] Étant donné qu’une réussite n’a pas été obtenue, lorsque la section est affichée, alors son état non obtenu est distinguable si les réussites à débloquer sont présentées.
- [ ] Étant donné qu’aucune réussite n’est encore obtenue, lorsque j’ouvre la section, alors un état vide explicite est affiché.

**À préciser :** catalogue des réussites et conditions de déblocage.

---

## 7. Exigences transverses et qualité

### US-22 — Installer VOLT comme une PWA

**En tant que** visiteur,  
**je veux** installer VOLT depuis mon navigateur,  
**afin de** pouvoir y accéder comme à une application.

**Critères d’acceptation :**

- [ ] Étant donné que mon navigateur et mon appareil prennent en charge l’installation PWA, lorsque je suis les instructions d’installation, alors VOLT peut être ajoutée à l’écran d’accueil.
- [ ] Étant donné que VOLT est lancée depuis son icône installée, lorsque l’application s’ouvre, alors l’interface est adaptée à l’usage mobile.
- [ ] Étant donné que le navigateur ne prend pas en charge une fonction PWA, lorsque j’utilise VOLT, alors l’application reste accessible dans le navigateur.

**À préciser :** tester séparément Safari/iOS et Chrome/Android.

### US-23 — Protéger les données et les séances

**En tant que** utilisateur,  
**je veux** que mes données personnelles et mes résultats soient protégés,  
**afin que** seuls les accès autorisés puissent les consulter ou les modifier.

**Critères d’acceptation :**

- [ ] Étant donné qu’une requête concerne des données privées, lorsque elle est envoyée sans authentification valide, alors l’accès est refusé.
- [ ] Étant donné qu’un utilisateur connecté demande ses données privées, lorsque la requête est autorisée, alors seules les données auxquelles il a droit sont retournées.
- [ ] Étant donné qu’un client transmet un résultat de séance, lorsque le serveur le reçoit, alors les champs et la cohérence minimale des données sont vérifiés avant enregistrement.
- [ ] Dans le fonctionnement nominal, les images vidéo sont traitées localement et ne sont pas envoyées au serveur.

**À préciser :** politique de confidentialité, conservation des données et protections anti-triche.

### US-24 — Utiliser l’application sur mobile

**En tant que** utilisateur,  
**je veux** utiliser VOLT sur un écran mobile,  
**afin de** réaliser mes séances depuis mon téléphone.

**Critères d’acceptation :**

- [ ] Étant donné que j’ouvre VOLT sur un téléphone, lorsque une page s’affiche, alors les contenus et commandes restent lisibles et utilisables sans défilement horizontal involontaire.
- [ ] Étant donné que j’utilise les commandes principales, lorsque je les active, alors elles sont accessibles au toucher et leur état est visible.
- [ ] Étant donné que la caméra est nécessaire à une séance, alors l’application explique les conditions de permission et d’utilisation.

### US-25 — Gérer les erreurs de chargement et de réseau

**En tant que** utilisateur,  
**je veux** être informé lorsqu’une opération échoue,  
**afin de** comprendre la situation et de savoir quoi faire.

**Critères d’acceptation :**

- [ ] Étant donné qu’une donnée ne peut pas être chargée, lorsque l’échec est détecté, alors un message compréhensible est affiché.
- [ ] Étant donné qu’une action d’enregistrement échoue, lorsque l’échec survient, alors l’application ne confirme pas à tort que l’opération a réussi.
- [ ] Étant donné qu’un chargement est en cours, lorsque l’utilisateur attend le résultat, alors un indicateur de chargement ou un état équivalent est présenté.

---

## 8. Règles métier à formaliser

| Domaine | Règle |
|---|---|
| Comptage | Une pompe doit suivre le cycle complet position haute → descente → position basse → remontée. Une répétition incomplète, ambiguë ou réalisée avec une posture invalide ne doit pas augmenter le compteur. |
| Détection | La caméra frontale est utilisée. Le téléphone doit être positionné de façon à rendre le corps suffisamment visible, idéalement avec une vue latérale permettant d’évaluer l’alignement et l’amplitude. |
| Données | Les séances enregistrées et validées alimentent l’accueil, le calendrier, les statistiques et les classements. |
| Classement | Deux vues sont prévues : Général et Ce mois-ci. La métrique, les règles d’égalité et la prévention des scores frauduleux restent à définir. |
| Profil | La bannière du profil est réutilisée comme arrière-plan de la carte de classement. La photo et la bannière se modifient directement depuis leurs visuels. |
| Interface | Palette principale noire, texte clair et accent `#FFA800`. Le calendrier est une grille sans timeline. |

---

## 9. Points à décider avant le développement complet

- [ ] Quels champs sont obligatoires à l’inscription ? L’adresse e-mail doit-elle être vérifiée ?
- [ ] Quelle est la règle de mot de passe et comment fonctionne la récupération du compte ?
- [ ] L’objectif quotidien est-il fixe, personnalisable par l’utilisateur ou calculé automatiquement ?
- [ ] Quelles statistiques doivent apparaître sur l’accueil et dans le récapitulatif d’une séance ?
- [ ] Quels critères biomécaniques précis rendent une pompe valide (angles, alignement, amplitude, tolérances) ?
- [ ] Quel seuil de confiance MediaPipe est requis et que faire en cas de perte momentanée de détection ?
- [ ] Quelle métrique détermine le classement : total de pompes, meilleur score, régularité ou autre ?
- [ ] Comment traiter les égalités et les changements de mois dans les classements ?
- [ ] Quelles réussites existent et quelles sont leurs conditions de déblocage ?
- [ ] Quelles limites de taille et quels formats d’image sont autorisés pour la photo et la bannière ?
- [ ] Quelles données de séance sont conservées et pendant combien de temps ?
- [ ] Quels appareils et navigateurs minimums sont officiellement pris en charge ?

---

## 10. Périmètre non inclus ou non confirmé

- L’onglet « Mes amis » dans les classements est exclu du périmètre défini.
- Les badges ou rangs « Légende » ne sont pas retenus.
- L’affichage d’un niveau utilisateur n’est pas retenu.
- La frise chronologique dans le calendrier n’est pas retenue.
- L’envoi systématique des vidéos au serveur n’est pas prévu ; le traitement est local.
- Les fonctionnalités sociales, la messagerie, les abonnements, les paiements et l’administration avancée ne sont pas spécifiés à ce stade.

---

## 11. Synthèse du backlog

| Épic | User stories | Contenu |
|---|---|---|
| Comptes | US-01 à US-03 | Inscription, connexion, déconnexion |
| Entraînement | US-04 à US-10 | Caméra, détection, posture, comptage, fin et interruptions |
| Accueil / calendrier | US-11 à US-14 | Progression, objectif quotidien, calendrier et détail d’un jour |
| Classements | US-15 à US-17 | Général, mensuel et cartes de classement |
| Profil | US-18 à US-21 | Profil, photo, bannière et réussites |
| Qualité / sécurité | US-22 à US-25 | PWA, protection des données, mobile et gestion des erreurs |
