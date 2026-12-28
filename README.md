# Vigie — pilotage du contrôle interne

Vigie réunit tout le dispositif de contrôle interne en un seul outil : cartographie des risques et des risques majeurs, incidents, indicateurs clés de risque, référentiel de contrôles, plan de tests, auto-évaluation, séparation des tâches, plans d'action, **PCIF (plan de contrôle des filiales)**, score de conformité et son évolution, rapport au comité d'audit, tâches et organisation de l'équipe, formations interactives et veille réglementaire.

Cette version fonctionne **sans serveur et sans installation** :

- l'application (ce dépôt) est publiée sur **GitHub Pages** et s'installe comme une application depuis Microsoft Edge ;
- les données de l'équipe restent dans un **dossier SharePoint**, synchronisé sur chaque ordinateur par **OneDrive**.

Aucune donnée n'est envoyée à GitHub ni à un service tiers : GitHub ne sert qu'à distribuer le code de l'application.

---

## Comment fonctionne le travail en équipe

```
SharePoint  ──  dossier « Vigie » de l'équipe
                 ├─ vigie-claire-martin-x7k2.json     ← écrit uniquement par le poste de Claire
                 ├─ vigie-sophie-renaud-ab12.json     ← écrit uniquement par le poste de Sophie
                 └─ vigie-mony-assare-q9f1.json       ← écrit uniquement par votre poste
      ▲ synchronisé par OneDrive sur chaque PC
      │
Vigie (dans Edge) lit tous les fichiers vigie-*.json, les fusionne et affiche le résultat.
```

- Chaque ordinateur écrit **uniquement son propre fichier**. Personne n'écrit dans le fichier d'un autre, donc OneDrive ne crée jamais de « copies en conflit ».
- Pour chaque élément (un risque, une tâche, une actualité…), **la version modifiée le plus récemment l'emporte**. Une suppression est elle aussi datée et l'emporte sur les versions plus anciennes.
- Vigie relit le dossier **toutes les 15 secondes** et à chaque retour sur la fenêtre. Les modifications d'un collègue apparaissent dès qu'OneDrive a synchronisé son fichier, en général en quelques secondes.
- Chaque fiche indique qui l'a modifiée en dernier et quand.

---

## Mise en place (une seule fois)

### 1. Créer le dossier partagé dans SharePoint

1. Dans le site SharePoint de l'équipe, créez un dossier, par exemple **Contrôle interne › Vigie**.
2. Donnez l'accès en **modification** aux collègues qui utiliseront Vigie.

### 2. Publier l'application sur GitHub Pages

1. Créez un dépôt sur GitHub, par exemple `vigie`.
2. Déposez-y le contenu de ce dossier (bouton **Add file › Upload files**, ou `git push`). Le fichier indispensable est `index.html`, qui contient toute l'application ; les autres servent à l'installation comme application.
3. Dans le dépôt : **Settings › Pages › Build and deployment › Source : Deploy from a branch**, choisissez la branche `main` et le dossier `/ (root)`, puis **Save**.
4. Après une minute, l'adresse de l'application s'affiche, par exemple `https://votre-compte.github.io/vigie/`.

> Avec un compte GitHub gratuit, GitHub Pages impose un dépôt **public** : le code de l'application est visible, mais **aucune donnée** n'y figure (le fichier `.gitignore` empêche d'y publier un fichier de données par erreur). Si votre entreprise dispose de GitHub Enterprise, le dépôt peut rester privé.

### 3. Sur chaque ordinateur (vous et chaque collègue)

1. Dans SharePoint, ouvrez le dossier **Vigie** et cliquez sur **Ajouter un raccourci à Mes fichiers**. Le dossier apparaît dans l'Explorateur Windows sous **OneDrive - *votre entreprise***.
2. Conseillé : clic droit sur ce dossier dans l'Explorateur › **Toujours conserver sur cet appareil**, pour que les fichiers soient disponibles même hors connexion.
3. Ouvrez l'adresse de l'application dans **Microsoft Edge** (ou Google Chrome).
4. Installez-la comme une application : menu **…** › **Applications** › **Installer ce site en tant qu'application**. Vigie obtient alors son icône sur le bureau et dans le menu Démarrer, et s'ouvre dans sa propre fenêtre.
5. Au premier lancement, indiquez votre nom, puis cliquez sur **Choisir le dossier** et sélectionnez le dossier **Vigie** dans OneDrive. Acceptez l'autorisation de modification demandée par le navigateur.

La première personne trouve un dossier vide et choisit par quoi commencer : **données de départ** (exigences réglementaires, veille et un exemple de dispositif sur une entreprise fictive, facile à effacer), **sauvegarde** à importer, ou **dispositif vide**. Les suivantes retrouvent directement les données de l'équipe.

> À chaque ouverture, le navigateur peut vous demander de confirmer l'accès au dossier : un clic sur **Autoriser l'accès** suffit. Si le navigateur propose l'option **Autoriser à chaque visite**, choisissez-la pour ne plus avoir la question.

---

## Variante sans GitHub

Vous pouvez aussi déposer ce dossier d'application lui-même dans SharePoint, à côté du dossier de données. Chaque collègue lance alors **`Lancer Vigie.bat`** depuis l'Explorateur : Vigie s'ouvre dans une fenêtre Edge sans barre d'adresse. Les mises à jour de l'application se font en remplaçant les fichiers dans SharePoint.

`Lancer Vigie.bat` peut aussi ouvrir la version GitHub Pages : renseignez son adresse dans la ligne `ADRESSE_EN_LIGNE` du fichier.

---

## Les fonctions de pilotage

- **Présentation** : charte Égide (menu clair, une couleur par fonctionnalité), sélecteur **Jour / Nuit / Auto** en haut à droite, bouton **Retour** en haut de chaque page (ou Alt + ←).
- **Registre des risques opérationnels** : présenté **par type de processus**, avec filtres en pastilles (type de processus, impact, niveau de maîtrise) ; chaque risque se déplie en trois cartes : Processus, Risque, Dispositif de maîtrise, qui reprennent les rubriques de votre cartographie Excel.
- **Risques opérationnels** : bouton **Importer** pour reprendre une cartographie Excel existante (Vigie reconnaît les colonnes et vous laisse corriger la correspondance), bouton **Exporter** en Excel, Word ou PDF.
- **Risques majeurs** : **Regrouper par catégorie** crée un risque majeur par catégorie à partir des risques opérationnels ; vous renommez, fusionnez et réaffectez ensuite. Chaque risque majeur prend la cotation de son risque opérationnel le plus critique.
- **Incidents**, **Indicateurs de risque** (avec seuils d'alerte et valeurs mensuelles), **Auto-évaluation** des contrôles, **Séparation des tâches** (matrice des tâches incompatibles et détection des cumuls).
- **Évolution et journal** : un état est enregistré chaque trimestre, et chaque modification est tracée (qui, quoi, quand).
- **Rapport comité d'audit** (tableau de bord) en Word ou PDF, et **Relancer les retards** : un e-mail prêt à envoyer par responsable.
- **Preuves** : sur les tests et les plans d'action, collez les liens SharePoint des pièces justificatives.

## PCIF — plan de contrôle des filiales

1. Ouvrez **PCIF filiales** et cliquez sur **Importer le classeur PCIF**. Choisissez votre classeur Excel : Vigie lit les feuilles « PCIF » (code, question, critères S/A/M/I, pièces attendues, priorité, type de grille), « PCIF RGPD » et « PCIF GRILLE DE MATURITE », et reprend les **personnes en charge** et les commentaires des onglets par processus (Achats, RH, SI…). La feuille en anglais et le récapitulatif ne sont pas importés.
2. Indiquez l'exercice et la date limite, puis importez. Chaque point devient une fiche : critères d'évaluation, pièces attendues, résultat (S/A/M/I, Oui/Non ou taux), statut, justification et liens vers les pièces.
3. **Récapitulatif** reprend le tableau par processus de votre onglet « Récapitulatif » (clés, secondaires, total) avec l'avancement et le niveau de maîtrise. **Par personne** liste ce qu'il reste à chacun et prépare les e-mails de relance.
4. **Exporter** produit le PCIF rempli en Excel et une synthèse en PDF ou Word. **+ Exercice** reconduit le référentiel l'année suivante (personnes conservées, résultats remis à zéro).

Réimporter le classeur met à jour les libellés, critères et personnes **sans effacer** les résultats déjà saisis. Le classeur n'est jamais copié sur GitHub : son contenu est enregistré uniquement dans le dossier partagé de l'équipe.

## Réimporter un registre affiné ou remplacer le registre

L'import met à jour les risques présents dans le fichier (même référence ou même intitulé) et ajoute les nouveaux. Il ne supprime rien, sauf si vous cochez l'une de ces options :

- **Appliquer les regroupements**, proposée quand le fichier contient un onglet « Regroupés et retirés » (colonnes « Réf. d'origine », « Décision », « Regroupé dans (réf.) »). Pour chaque risque regroupé, Vigie reporte d'abord ses contrôles, plans d'action, incidents, indicateurs et procédures sur le risque qui le remplace, puis le supprime. Un risque retiré est supprimé, et ses éléments liés sont conservés sans rattachement.
- **Supprimer les risques absents de ce fichier**, pour remplacer complètement le registre. Les éléments liés aux risques supprimés sont conservés sans rattachement.

Après un nettoyage, relancez « Identifier les risques majeurs » avec la portée « Tout refaire ».

## Stratégie de traitement des risques

Dans la fiche d'un risque, le choix de la stratégie fait apparaître les informations qui lui sont propres :

- **Réduire** : mesures prévues, porteur et échéance (alerte dans Aujourd'hui en cas de retard).
- **Accepter** : qui accepte, date de la décision, justification, ce qui remettrait l'acceptation en cause et date de réexamen (alerte à cette date).
- **Transférer** : moyen (assurance, contrat, externalisation…), à qui, référence du contrat ou de la police, échéance (alerte 60 jours avant), couverture et ce qui reste à votre charge.
- **Éviter** : décision prise, qui l'a prise, date d'effet et conséquences de l'arrêt.

Ces informations s'affichent dans le registre (carte « Dispositif de maîtrise »), avec la mention « À documenter » quand l'essentiel manque, et dans la colonne « MODALITES DU TRAITEMENT » de l'export Excel.

## Le processus de contrôle

Vigie suit le processus de contrôle en cinq étapes. Il est affiché en haut des pages **Fiches de contrôle**, **Contrôles et tests réalisés** et **Plans d'action**.

1. **Fiche de contrôle.** Elle décrit le contrôle une fois pour toutes : objectif (« s'assurer que… »), procédure de référence, mode opératoire, points de contrôle, type, nature, fréquence, responsable, preuve attendue, échantillon recommandé et conduite à tenir en cas d'anomalie. Huit modèles prêts à adapter sont proposés : rapprochement bancaire, modification de RIB, habilitations, notes de frais, mise en concurrence, écritures manuelles, paie, sauvegardes.
2. **Planification.** Une réalisation est créée avec le résultat « Planifié ».
3. **Réalisation.** Deux natures existent :
   - un **contrôle** vérifie, sur des opérations réelles, que la procédure a été respectée ;
   - un **test** éprouve la robustesse de la procédure : conception, mise en œuvre, exécution, preuve, traitement des anomalies.

   La **grille d'évaluation** reprend les points de contrôle de la fiche, ou les critères de robustesse pour un test. Chaque point est noté *Conforme*, *Non conforme* ou *N/A*, et Vigie propose le résultat : Efficace, Partiellement efficace ou Inefficace.
4. **Constats.** Le champ « Constats » décrit ce qui a été observé. Un bouton y reporte les non-conformités de la grille. À l'enregistrement, Vigie crée automatiquement le constat et son plan d'action dans « Plans d'action », relié au contrôle, avec un responsable et une échéance. Cette création automatique peut être désactivée.
5. **Suivi.** Le plan d'action est suivi jusqu'à sa clôture, sur preuve.

**Codes processus.** Le type de processus se choisit dans une liste déroulante. « + Nouveau type de processus… » permet d'en ajouter un. Le code processus est attribué automatiquement : un préfixe par type (ACH pour Achats, VEN pour Ventes, SI pour Systèmes d'information…), puis un numéro par processus (ACH-01, ACH-02…). Les codes déjà saisis sont conservés. Le point d'attention « sans code processus » attribue en un clic les codes manquants.

**Grille de cotation des risques.** Sous chaque échelle de probabilité et d'impact s'affiche la définition du niveau choisi, par exemple « 4 · Plusieurs fois par an ». Une mini-matrice situe le risque. Les seuils financiers proposés pour l'impact sont indicatifs : adaptez-les à votre organisation.

## Itération 11 : toutes les pages sur le modèle d'Égide

- **Fil d'Ariane** « Accueil › rubrique › page » avec un bouton retour rond.
- **En-tête** : grande icône, titre avec « ? » d'aide, nombre de fiches en sous-titre ; « Exporter », « Plus d'actions » (qui regroupe aussi les raccourcis Réaliser un contrôle, Réaliser un test, Automatiser…) et le bouton principal.
- **Carte de synthèse** : les chiffres clés et les points d'attention à gauche, **« À faire maintenant »** à droite avec le conseil de l'assistant et son bouton.
- **Bloc de filtres** : grande recherche, **pastilles comptées** par statut (Tous, En retard, En cours, Efficace…), liste des processus en pilule et nombre de résultats.
- **Tableaux en carte**, en-têtes discrets, lignes plus aérées.

## Itération 10 : risques élémentaires sur le modèle du registre des traitements

- **En-tête** : grande icône, titre avec « ? » d'aide, nombre de risques et lien « sans propriétaire » ; « Exporter », « Plus d'actions » et « Nouveau risque ».
- **Barre « Niveaux résiduels »** colorée, avec une légende cliquable qui filtre par niveau.
- **Bloc de filtres** : grande recherche, pastilles par maîtrise (À évaluer, Insuffisant, Moyen, Maîtrisé), listes domaines, directions, niveaux et propriétaires, nombre de résultats et « Tout effacer ».
- **Tri** : « Trier par » et bouton pour inverser l'ordre.
- **Une ligne par risque** : anneau de criticité résiduelle, intitulé, référence, domaine et propriétaire, criticité brute, couverture (« Couvert », « Contrôle décrit » ou « Sans contrôle ») et niveau de maîtrise. Le clic ouvre toujours la fiche à droite, « Tout voir » la fiche complète.

## Itération 9 : risques élémentaires en liste aérée, fiche à droite

- **Bandeau compact** : titre, chiffres clés sur une ligne et points d'attention ; à droite « Outils » (suggérer, compléter la cartographie, importer, exporter, vue par direction), « Aide » et « Nouveau risque ».
- **Domaines en onglets** (les 8 principaux, les autres dans « + autres »), recherche, tri et bouton « Filtres » (niveau, maîtrise, propriétaire, direction).
- **Une ligne par risque**, espacée : intitulé, puis référence, domaine et propriétaire ; à droite la criticité brute → résiduelle et le niveau de maîtrise.
- **Un clic ouvre la fiche à droite** (risque, dispositif de maîtrise, processus, risque majeur) avec « Ajouter un contrôle », « Modifier » et « Tout voir », qui affiche la fiche complète. Échap ou la croix la referme.

## Itération 8 : risques majeurs épurés, cartes qui se retournent

- **Cartes réduites** : référence, catégorie, score, titre et niveau. **Un clic retourne la carte** : cotation P × I, tendance, description, risques rattachés, couverture, actions, incidents, propriétaire, « Voir les risques » et « Ouvrir la fiche ».
- **Haut de page allégé** : chiffres clés sur une ligne (un zéro s'affiche en gris), barre d'outils et filtres par niveau plus discrets.

## Itération 6 : dispositif de maîtrise modifiable dans le registre

- **Bouton « Modifier » dans le bloc « Dispositif de maîtrise »** d'un risque déplié : contrôles de niveau 1 et 2 (un par ligne), niveau de maîtrise, stratégie de traitement, procédures citées, objectifs, risque majeur de rattachement et référence du plan de contrôle se modifient sur place, sans ouvrir toute la fiche. « Enregistrer » ne modifie que les champs changés et les inscrit dans l'historique.

## Itération 5 : import d'un registre consolidé

- **L'import choisit le bon onglet.** Dans un classeur qui contient aussi un onglet « Regroupements », « Lisez-moi » ou « Risques majeurs », Vigie lit l'onglet des risques et non le plus long. Les regroupements sont appliqués : les risques regroupés sont retirés après le report de leurs contrôles, plans d'action et incidents sur le risque conservé.

## Itération 4 : registre affiné, directions à part, écriture uniforme

- **Référentiel de 26 domaines**, dont RGPD et protection des données, cybersécurité, lutte contre la corruption, fiscalité, contrôle de gestion, continuité d'activité. Ils sont proposés dans la fiche de risque, en plus de vos domaines.
- **Les directions ne sont plus des domaines.** « Affiner le registre » repère les directions utilisées comme domaines, les place dans « Directions concernées » et donne à chaque risque le domaine qui correspond à son contenu (Claude en ligne pour les cas ambigus). Les domaines fourre-tout (« Opérationnel », « Sécurité »…) peuvent être répartis dans le référentiel, risque par risque.
- **Écriture uniforme** : une majuscule au début, les sigles en capitales (RH, RGPD, SI), partout dans le registre ; l'affinage réécrit aussi les processus et sous-processus saisis en capitales.
- **Domaines associés** et **directions concernées** dans chaque fiche de risque ; la direction porteuse est celle du propriétaire, les autres sont contributrices. Le filtre par domaine inclut les domaines associés ; nouveau filtre par direction.
- **Doublons** : un même risque saisi dans plusieurs domaines est signalé dans « À faire » ; la fusion garde un seul risque avec des domaines associés et relie contrôles, actions et incidents au risque conservé (annulable).
- **Directions citées** : si un risque mentionne une direction, Vigie propose de l'ajouter aux directions concernées.
- **Vue par direction** : matrice risques × directions (porteur, contributeur, criticité), avec un résumé par direction.

## Itération 3 : domaines, filtres, cartographie complétée, cotation expliquée

- « Type de processus » devient **« Domaine »** : Domaine › Processus › Sous-processus. L'import reconnaît les colonnes « Type de processus » comme « Domaine ».
- **Filtres du registre** : quatre listes déroulantes compactes (domaine, impact, niveau de maîtrise, procédure) avec recherche, compteurs et barres, au lieu de quatre rangées de pastilles. Les libellés en capitales s'affichent proprement (« OPERATIONNEL » → « Opérationnel », « RH » reste « RH ») ; l'impact est trié du plus fort au plus faible ; « Non renseigné » remplace le second « À évaluer ».
- **Harmoniser les domaines** : Vigie regroupe les doublons (RH et Paie & RH, Juridique et Conformité & juridique…), corrige capitales et accents et donne un domaine aux risques qui n'en ont pas ; vous choisissez le nom à garder ; tout s'annule.
- **Compléter la cartographie** : activités, tâches, causes et scénarios, conséquences et niveaux de processus proposés pour tous les risques incomplets, à relire avant application (Claude dans la version en ligne, bibliothèque de 20 sous-processus dans la version locale).
- **Cotation expliquée** dans chaque fiche de risque (calcul, seuils, brute et résiduelle en direct) et **aide à la cotation** : trois questions, une proposition d'impact et de probabilité justifiée. L'assistant sait aussi l'expliquer.

## Itération 2 : risques élémentaires et processus remplis automatiquement

- « Risques opérationnels » devient **« Risques élémentaires »** partout dans l'application ; le champ « Risques détaillés » devient **« Causes et scénarios »**.
- Les niveaux de processus ne se répètent plus : **Type de processus › Processus › Sous-processus** (anciennement « # Processus » et « Processus »). L'import de votre cartographie Excel reconnaît toujours les colonnes « # Processus » et « Processus ».
- **Remplissage automatique** : dans une fiche de risque, les valeurs déjà utilisées sont proposées en liste ; choisir un processus complète le type de processus, le processus de référence Vigie et le code. Le bouton « Compléter les champs vides avec Argos » propose les niveaux de processus, les acteurs et, dans la version en ligne, les activités, tâches, conséquences et causes. Rien n'est enregistré avant votre validation.
- Une nouvelle règle « Compléter les niveaux de processus manquants » repère les fiches incomplètes et les propose dans « À faire ».

## Itération 1 : pages épurées, suggestions de risques, robot d'Égide

- Le haut de chaque page tient en un encadré : chiffres cliquables (les étapes du processus sur les pages de contrôle), alertes en pastilles et boutons d'action. Roue, panorama et explications passent sous « Vue d'ensemble », à la demande.
- Le conseil d'Argos s'affiche sous le titre de chaque page, avec un bouton pour agir.
- Tableaux plus calmes ; termes du métier expliqués au survol (pointillés).
- Fiche de risque simplifiée : l'essentiel d'abord, les champs complémentaires en un clic.
- **Suggestions de risques** : décrivez votre entreprise (secteur, effectif, activité, particularités) et Vigie propose des risques majeurs et leurs risques élémentaires ; vous cochez ce qui vous concerne. Bibliothèque intégrée de 18 risques majeurs ; dans la version en ligne, propositions rédigées par Claude.
- Le robot Argos reprend le dessin de celui d'Égide.

## Nouveautés de la version 8.3 : l'accueil sur le modèle d'Égide

- La barre de recherche est dans le menu de gauche, au-dessus d'Accueil, comme dans Égide (sur petit écran, elle reste en haut de page).

- Colonne centrée plus étroite que les autres pages, comme dans Égide.
- Bandeau du score : anneau sur 100, « Bonjour … », titre qui dit l'évolution du mois (« Votre score de conformité a gagné N points ce mois-ci »), boutons « Commencer », « Voir le détail du score » (le détail des piliers s'ouvre juste en dessous) et « Ajouter… », ligne « Premiers pas : n sur 5 », courbe d'évolution relevée chaque jour.
- « Vigie a fait N mises à jour pour vous cette semaine », avec son journal ; propositions d'Argos en attente.
- « Aujourd'hui » : les trois actions les plus urgentes en cartes, et « Voir les N actions ».
- Quatre chiffres clés avec barre de progression, puis « Ma semaine » en frise de sept jours.

## Nouveautés de la version 8.2 : Argos exécute vos demandes

- **Demander à Argos** : cliquez sur le robot et écrivez ce que vous voulez, par exemple « planifie les contrôles clés non testés », « reporte les actions en retard », « crée une action relancer les fournisseurs pour Karim Benali avant le 31 janvier », « attribue C-003 à Julie Moreau », « reporte C-002 de 2 semaines », « marque C-004 réalisée », « enregistre l'état du trimestre », « va aux incidents ». Argos montre ce qu'il va faire ; rien n'est modifié avant « Exécuter », et tout s'annule en un clic. Dans la version en ligne, les demandes formulées librement sont comprises grâce à Claude.
- L'assistant passe la main à Argos quand une question est en fait une demande d'action.
- **Affichage centré**, avec de l'air à gauche et à droite, comme dans Égide RGPD.
- **Le coin en bas à droite** : corbeille, Argos et assistant ont la même taille et restent toujours au même endroit, même quand une fiche est ouverte (ses boutons se décalent pour ne jamais passer dessous).

## Nouveautés de la version 8.1 : un menu épuré et un coin d'aide

- **Menu épuré** : Accueil, À faire, puis « Mes modules » (6 par défaut) et un bouton « Tous les modules ». Dans ce dernier, épinglez ou retirez les modules du menu et changez leur ordre. La page ouverte apparaît dans le menu même si elle n'est pas épinglée ; une pastille rouge signale les alertes des modules non épinglés.
- **Le coin en bas à droite** réunit l'assistant, la corbeille et Argos, sans jamais déborder de l'écran ; il passe à gauche quand une fiche est ouverte.
- **Assistant** : posez une question (« que dois-je faire ? », « quels risques n'ont pas de contrôle ? », « comment créer une fiche ? »). Il répond à partir de vos données et de l'aide, avec des liens directs vers les fiches.
- **Corbeille** : tout ce qui est supprimé depuis une fiche y reste 30 jours sur cet ordinateur, et se restaure en un clic.
- **Argos redessiné** : il cligne des yeux, vous suit du regard, sourit quand une fiche est complète, et son antenne s'allume quand il a quelque chose à dire. Il vous accompagne sur chaque page avec un conseil court (une fois par jour et par page, 12 au plus par jour), et sur chaque nouvelle fiche. « Moins de conseils » arrête l'accompagnement page par page.
- **Plan libre de l'équipe** (page Équipe) : placez chaque personne où vous voulez ; déposée sur une autre personne, elle lui est rattachée ; déposée dans un cadre, elle rejoint ce pôle. Regroupement par direction ou par position dans les trois lignes, création de pôles, disposition automatique, zoom, flèches du clavier. Tout est partagé avec l'équipe et annulable.

## Nouveautés de la version 8.0 : la refonte « Égide » et Argos

- **Nouvel habillage** sur le modèle d'Égide : bandeaux en dégradé bleu ciel vers rose, cartes blanches à filet de couleur, menu clair dont les groupes se replient (le groupe de la page ouverte reste déplié, et une pastille rouge signale les alertes d'un groupe replié).
- **Accueil** : bloc « Aujourd'hui » (les trois choses les plus urgentes), rappel du moment avec « Plus tard » (3 jours), grille « Vos modules », progression du niveau de maîtrise sur la semaine.
- **Nouvelle page « À faire »** : actions, contrôles à réaliser, tâches et points à revoir réunis, avec filtres (en retard, cette semaine, points à revoir, proposé par Argos), tris, et actions directes depuis la liste (corriger, marquer réalisé, terminer) avec « Annuler ».
- **Points à revoir** : 16 règles lisibles détectent les écarts (plan de remédiation manquant, action résolue à clôturer, contrôle clé non testé, risque critique sans contrôle, résiduel supérieur au brut, incidents répétés, revue de procédure en retard, cumuls de tâches…). En tête de chaque fiche : anneau de complétude, liste des points, bouton « Corriger automatiquement ». Un point qui ne s'applique pas s'écarte avec un motif obligatoire, conservé dans la fiche comme preuve.
- **Automatismes** : corrections sûres (plan de remédiation, clôture des actions résolues, codes processus, cohérence de cotation, échéance manquante) en mode « me proposer d'abord » (par défaut) ou « appliquer automatiquement », chaque automatisme pouvant être désactivé. Tout est annulable et tracé dans un journal.
- **Argos**, l'assistant (robot en bas à droite) : il annonce ce qu'il a fait, conseille juste après un enregistrement, et explique ce sur quoi on le fait glisser (un champ, une fiche, un menu). Il reste silencieux pendant la saisie ou quand une fenêtre est ouverte, propose au plus une bulle toutes les 90 secondes et 8 par jour, et ses conseils restent dans son carnet. Réglages : niveau de conseils, mode discret, automatismes.
- **Score** : une pastille « +N pts » apparaît quand le score bouge, avec une célébration aux paliers 70, 80 et 90.
- **Palette de commandes** (Ctrl+K ou /) avec un groupe « Commandes » ; touche N pour créer une fiche dans la page ouverte.

## Nouveautés de la version 7.8 : le bouton Aide

Chaque page a un bouton **Aide** dans son bandeau (ou la touche « ? » du clavier). Il ne s'ouvre que si vous cliquez, et explique la page : à quoi elle sert, comment faire, les mots à connaître, le conseil du contrôleur et la page suivante du dispositif. La touche Échap ou la croix le referment.

## Nouveautés de la version 7.7 : un habillage coloré

Chaque page prend sa couleur (incidents en rouge, indicateurs en orange, conformité en vert, risques majeurs en violet…) :

- **l'en-tête de page** devient un bandeau teinté, avec un grand titre et une étiquette colorée ;
- **les indicateurs chiffrés** sont des cartes colorées : vert quand tout va bien, rouge quand il faut agir, sinon la couleur de la page ;
- **les titres de panneaux** portent une pastille de couleur et sont séparés du contenu ;
- **les étapes, boutons de raccourci et étiquettes** reprennent la couleur de la page ;
- **les tableaux** ont un en-tête à la couleur de la page ;
- **les pages vides** affichent une pastille illustrée et un bouton à la couleur de la page.

Le mode Nuit adapte automatiquement toutes ces teintes.

## Nouveautés de la version 7.6

- **Cotation plus fluide** : en cliquant un niveau de probabilité ou d'impact (inhérent ou résiduel), la fiche ne « rejoue » plus son animation d'ouverture et reste à la même position. Au survol d'un niveau, sa définition s'affiche sous l'échelle.
- **Modifier l'équipe et l'organisation** :
  - bouton **Modifier l'organisation** : un tableau où l'on change d'un coup noms, fonctions, directions, rattachements, positions et rôles, où l'on ajoute des lignes et retire des personnes (leurs collaborateurs sont alors rattachés au niveau supérieur) ;
  - **glisser-déposer** dans l'organigramme : déposez une personne sur une autre pour la rattacher, ou dans la zone en pointillés pour la détacher ; dans la vue « Trois lignes », déposez-la dans une colonne pour changer sa position ;
  - un nom modifié reste reconnu dans les risques et contrôles déjà attribués (l'ancien nom est gardé comme intitulé reconnu).
- **Mise en forme** : aperçus plus aérés, étapes numérotées pour démarrer, colonnes de tâches et des trois lignes repères colorés, organigramme et cartes qui réagissent au survol, états vides illustrés.

## Nouveautés de la version 7.5 : un aperçu en tête de chaque page

Tâches, Équipe, Procédures et politiques, Auto-évaluation, Séparation des tâches, Évolution et journal et Actualités s'ouvrent sur un **aperçu** : une roue de répartition, quelques phrases qui lisent les données à votre place, et l'action utile en un clic. Le lien « Masquer » le replie.

- **Tâches** : statut et priorité, retards, tâches sans responsable, personne la plus sollicitée.
- **Équipe** : position dans les trois lignes et charge de chacun. Le bouton **Ajouter les responsables cités** crée en un clic les personnes déjà nommées comme propriétaires ou responsables dans vos risques, contrôles et actions (les mentions composées comme « Conformité + RH » sont laissées de côté).
- **Procédures** : type et statut des documents, couverture des risques, risques critiques sans procédure, revues en retard.
- **Auto-évaluation** : lancement d'une campagne sur vos contrôles clés en un clic, puis taux de réponse et évaluations.
- **Séparation des tâches** : cumuls incompatibles par processus et personne qui cumule le plus.
- **Évolution et journal** : l'activité des 30 derniers jours et un rappel pour enregistrer l'état du trimestre.
- **Actualités** : la veille par thème et les actions de veille en attente.

## Nouveautés de la version 7.4

- **La roue dans les documents** : les exports PDF et Word des risques majeurs (complets ou « risques majeurs seuls ») et le rapport au comité d'audit contiennent la roue de répartition, avec la liste des risques majeurs par niveau.
- **Aujourd'hui** : un bloc « Votre dispositif en un coup d'œil » (roue des risques majeurs et quatre jauges : risques couverts, contrôles clés testés, actions dans les délais, contrôles prévus ce mois-ci). Sous les 7 prochains jours, la liste des échéances suivantes ; les jours vides sont marqués « Libre ».
- **Tableau de bord** : tant qu'aucun indicateur de risque n'est suivi, la carte vide laisse place à la roue des risques majeurs.
- **Score de conformité** : la rose des piliers montre d'un coup d'œil le pilier qui tire le score vers le bas.
- **Indicateurs de risque** : Vigie propose des indicateurs usuels pour vos risques les plus critiques, avec seuils et mode de calcul ; un clic les ajoute.
- **Incidents** : un guide de démarrage et des boutons pour déclarer un incident par type.

## La roue des risques majeurs et les panoramas

La page **Risques majeurs** s'ouvre sur un bandeau « En un coup d'œil » :

- **La roue** : l'anneau intérieur montre la répartition par niveau de criticité (ou par catégorie, au choix) ; l'anneau extérieur montre chaque risque majeur, d'autant plus large qu'il regroupe de risques opérationnels. Survolez un segment pour le lire, cliquez pour ouvrir le risque ou filtrer la page.
- **Les trois priorités** de la direction, puis quatre jauges : risques rattachés, risques cotés, risques couverts par un contrôle, propriétaires désignés.
- **Attribuer les propriétaires** : un seul écran pour désigner le propriétaire de chaque risque majeur, avec une suggestion tirée des risques rattachés.

Le bouton **Majeurs seuls** affiche uniquement les risques majeurs, sans les risques opérationnels rattachés. Le menu **Exporter** propose les mêmes extractions « risques majeurs seuls » en Excel, PDF et Word ; elles respectent les filtres en cours.

Les pages Risques opérationnels, Fiches de contrôle, Contrôles et tests réalisés et Plans d'action ont un **panorama** : une roue de répartition, trois phrases de lecture et une légende cliquable qui filtre la liste. Le lien « Masquer » le replie.

## Automatiser le contrôle

Dans **Fiches de contrôle** ou **Contrôles et tests réalisés**, le bouton **⚡ Automatiser** ouvre trois outils :

1. **Ce qu'il faut surveiller en priorité** : les 10 risques au score de surveillance le plus élevé. Le score part de la criticité résiduelle et ajoute des points pour un impact maximal (+ 4), une maîtrise insuffisante ou l'absence de contrôle (+ 3), un dernier contrôle inefficace (+ 3) ou avec écarts (+ 2), des actions en retard (+ 2) et la fraude (+ 1). Il se met à jour tout seul à chaque contrôle réalisé.
2. **Créer les fiches de contrôle manquantes** : une fiche pour chaque risque qui n'en a pas, rédigée à partir du contrôle déclaré dans le registre et d'un modèle adapté à la catégorie du risque. On peut aussi **importer des fiches depuis Excel** : Vigie reconnaît un classeur de fiches (colonnes « Intitulé du contrôle » et « Points de contrôle ») et relie chaque fiche à son risque par la référence.
3. **Générer le plan de contrôle des 12 prochains mois** : chaque trimestre pour les contrôles clés et les risques prioritaires (dont un test de robustesse par an), chaque semestre pour les risques élevés, une fois par an pour les autres, sans dépasser la fréquence propre du contrôle. La charge est répartie mois par mois et les réalisations déjà planifiées sont conservées.

Rien n'est créé sans clic de votre part, et tout reste modifiable.

## Points d'attention

En haut des pages Risques majeurs, Risques opérationnels, Incidents, Indicateurs, Fiches de contrôle, Contrôles et tests réalisés, Plans d'action et Tâches, Vigie signale ce qui demande une action : risques critiques sans contrôle, risques non cotés, contrôles jamais testés, tests en retard, actions en retard ou sans responsable, indicateurs en alerte… **Voir** liste les éléments concernés, et un clic ouvre leur fiche. **Masquer** replie le bandeau (le choix est mémorisé page par page).

## Risques majeurs
La page présente quatre indicateurs (nombre, part des risques rattachés, part des risques majeurs cotés, propriétaires) et trois vues : **Cartes**, **Carte** (matrice probabilité × impact) et **Tableau**. Vous pouvez filtrer par niveau ou par catégorie, chercher, y compris dans les risques rattachés, et trier. Chaque carte montre la répartition des risques rattachés par niveau, leur couverture par des contrôles, les actions et incidents, et la **prochaine étape** recommandée.


Dans « Risques majeurs », le bouton **Identifier les risques majeurs** analyse vos risques opérationnels : intitulé, description, conséquences, processus et catégorie. Il les rapproche d'un référentiel d'une trentaine de risques majeurs types : fraude externe, fraude interne, corruption, achats, fournisseurs, cyberattaque, habilitations, continuité informatique, données personnelles, information financière, trésorerie, recouvrement, fiscalité, paie, compétences, santé-sécurité, climat social, conformité, litiges, continuité d'activité, qualité, stocks, environnement, réputation, stratégie, gouvernance et projets.

La proposition s'affiche avant toute modification. Pour chaque risque majeur, vous voyez le nombre de risques, la cotation et les mots qui ont permis le rapprochement. Vous pouvez renommer ou décocher chaque risque majeur. Les réglages disponibles :

- **Méthode** : par thème (recommandé), par processus ou par catégorie.
- **Taille minimale** d'un risque majeur, et finesse du **rapprochement** (large, équilibré, strict).
- **Portée** : « Compléter l'existant » ne rattache que les risques encore libres, en réutilisant vos risques majeurs actuels. « Tout refaire » recalcule la cartographie.

Un risque majeur « Non coté » signifie qu'aucun des risques rattachés n'a encore de probabilité ni d'impact.

## Procédures et politiques

Le référentiel documentaire regroupe vos procédures, politiques, chartes et modes opératoires.

**Deux façons de rattacher un fichier, cumulables sur une même fiche :**

- **Copie dans le dossier Vigie.** Cliquez sur **Charger des documents**, ou glissez des fichiers Word ou PDF sur la page. Vigie les copie dans le sous-dossier **Documents** du dossier partagé, sous le nom `AAAA-MM-JJ nom du fichier`. Toute l'équipe les retrouve donc via OneDrive.
- **Lien.** Collez l'adresse SharePoint ou Teams du document dans le champ **Lien** de la fiche. Le fichier reste à son emplacement d'origine.

Le texte des fichiers Word et PDF est extrait au chargement. Vous retrouvez ainsi un document par un mot de son contenu, dans la recherche de la page ou avec Ctrl+K.

Pour ajouter une nouvelle version, ouvrez la fiche et déposez le nouveau fichier. Les versions précédentes restent consultables dans la fiche.

**Liens avec le reste de Vigie :**

- **Risques.** Une procédure peut couvrir plusieurs risques, et un risque peut avoir plusieurs procédures. Le lien se fait depuis la fiche du document ou depuis la fiche du risque, et il est visible des deux côtés.
- **Registre des risques.** Les procédures apparaissent sur chaque risque. Le filtre **Procédure : sans** liste les risques non couverts.
- **Contrôles, tests et PCIF.** Un contrôle, un test ou un point PCIF peut citer ses procédures justificatives. Depuis la page d'un document, vous voyez les contrôles qui s'y rattachent et les tests déjà menés.

**Revue des documents :**

- La date de prochaine revue est calculée à partir de la date d'approbation et de la périodicité.
- Les documents à réviser remontent dans **Aujourd'hui**.
- **Relancer les propriétaires** prépare les e-mails de relance.

**Autres fonctions de la page :**

- **Reprendre l'existant** transforme le texte libre « Procédure(s) » de vos risques en fiches, déjà rattachées aux risques concernés.
- **Exporter** produit le référentiel en Excel, avec une feuille des documents et une feuille des liens avec les risques.

Dans la version en ligne (claude.ai), seuls les PDF et les liens sont acceptés : les fichiers Word ne peuvent pas y être déposés.

## Si vos données semblent avoir disparu

Vos données ne sont jamais stockées dans le navigateur : elles sont dans le dossier partagé, dans le fichier `vigie-votre-nom-xxxx.json`.

1. **Ne modifiez rien dans Vigie** tant que vous n'avez pas retrouvé vos données.
2. **Connectez vous-même votre fichier.** Ouvrez l'adresse de Vigie suivie de `#connexion` (par exemple `https://votre-compte.github.io/Vigie/#connexion`). Vous pouvez aussi passer par le panneau « Dossier partagé », bouton **Connexion des données**. La page liste les fichiers `vigie-….json` du dossier, avec leur auteur, leur date et leur contenu. Cliquez sur **C'est mon fichier**, ou sur **Choisir mon fichier vigie-….json** pour le sélectionner dans l'Explorateur.
3. **Vérifiez le mode.** Si l'indicateur en bas du menu affiche « Mode démonstration », ou un autre dossier que celui de l'équipe, cliquez dessus et reconnectez le bon dossier.
4. **Vérifiez OneDrive.** L'icône OneDrive doit afficher « À jour ». Faites un clic droit sur le dossier partagé, puis **Toujours conserver sur cet appareil**.
5. **Si votre fichier a été écrasé** (fichier récent et petit), ouvrez le dossier dans SharePoint, faites un clic droit sur le fichier, choisissez **Historique des versions**, puis restaurez la version d'avant le problème.

Depuis la version 6.6 :

- Vigie n'écrit jamais dans le dossier tant que votre fichier n'a pas été lu. Si OneDrive ne répond pas dans les 20 secondes, ou si la lecture échoue, il affiche « Vos données ne peuvent pas être lues pour l'instant », avec un bouton **Réessayer**.
- Si les données du navigateur ont été effacées, Vigie retrouve votre fichier dès que vous saisissez le même nom.
- Une copie de sécurité de votre fichier est faite chaque jour dans le sous-dossier **Sauvegardes**. Les 30 dernières sont conservées.

## Sauvegardes

- Cliquez sur l'état de synchronisation, en bas de la barre latérale, puis **Exporter une sauvegarde** : vous obtenez un fichier `sauvegarde-vigie-AAAA-MM-JJ.json` contenant toutes les données de l'équipe. **Importer une sauvegarde** permet de les recharger.
- SharePoint conserve en plus l'historique des versions de chaque fichier.

## Mettre à jour l'application

Remplacez les fichiers sur GitHub. Chaque utilisateur reçoit la nouvelle version à l'ouverture suivante. Les données, elles, ne sont pas touchées.

## Ce qu'il faut savoir

- **Navigateur** : Microsoft Edge ou Google Chrome sur ordinateur. Firefox et Safari ne permettent pas encore à une application web d'écrire dans un dossier ; ils ouvrent Vigie en mode démonstration.
- **Même fiche modifiée au même moment** par deux personnes : la dernière enregistrée l'emporte. Les fiches différentes ne se gênent jamais.
- **Progression en formation, prénom affiché et préférences** : enregistrés sur chaque ordinateur, pas dans le dossier partagé.
- **Actions de la veille** : saisissez-les dans la fiche de l'actualité (bouton **Modifier**), une par ligne : `15/01/2027 ; Haute ; Mettre à jour la cartographie ; Contrôleur interne`. Le plan d'action de la veille s'imprime ou s'enregistre en PDF avec le bouton **Imprimer ou PDF**.
- **Hors connexion** : Vigie s'ouvre et enregistre sur l'ordinateur ; OneDrive envoie les modifications au retour du réseau.

## Contenu du dépôt

| Fichier | Rôle |
|---|---|
| `index.html` | **Toute l'application** en un seul fichier : pages, styles, formations, stockage partagé, données de départ et bibliothèques d'export et de lecture (SheetJS, jsPDF, pdf.js) |
| `manifest.webmanifest`, `sw.js`, `icon.svg`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | Installation comme application et ouverture hors connexion |
| `Lancer Vigie.bat` | Lanceur Windows (fenêtre Edge sans barre d'adresse) |
