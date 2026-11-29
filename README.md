# AutoDiag Clio IV — V5 atelier (prototype local)

Application web autonome ciblant la Renault Clio IV Estate Intens 1.5 dCi 90 de 2018, boîte manuelle 5 rapports.

## Démarrer
Ouvrir `index.html` dans un navigateur moderne (Chrome, Edge, Firefox, Safari). Pas de serveur ni de dépendance requis pour l'utilisation locale.

## Fonctions
- Diagnostic général guidé : bruit, voyant, démarrage, puissance, fumée/fuite, train roulant, embrayage/boîte.
- Module FAP : relevés de pression différentielle (moteur arrêté, ralenti, régime stabilisé), charge de suie/cendres, températures, historique et état de régénération, inspection des durites, analyse prudente.
- Module injection Common Rail : pression rail demandée/mesurée, régime de lancement, corrections injecteurs, test de retours, filtre gazole, prise d'air, tension batterie.
- Bibliothèque initiale de codes SAE P0xxx, plus DF101 documenté comme code constructeur rapporté sur Clio IV pour le circuit capteur pression différentielle FAP. La table DF Renault complète n'est pas incluse.
- Schémas pédagogiques SVG (FAP, injection, suralimentation, train avant).
- Onglet « Tutos » : 9 fiches pas à pas (huile, vidange, filtres, durites ΔP du FAP, niveaux, pneus/freins, batterie, train avant), avec recherche, filtre par catégorie et ajout à l'historique.
- Plan de contrôle entretien, historique structuré, export/import JSON, impression PDF navigateur.

## Données et confidentialité
Les informations sont conservées dans `localStorage` du navigateur, sans serveur. Exporter régulièrement une sauvegarde JSON. Ne pas mettre VIN, immatriculation ou données personnelles dans un dépôt public.

## Publier sur GitHub Pages
Créer un dépôt, déposer `index.html` et `README.md` à la racine, puis Settings > Pages > Deploy from a branch > `main` > `/ (root)`.

## Limites techniques et sécurité
- Prototype d'aide au prédiagnostic, non homologué, non connecté au calculateur, sans Bluetooth/ELM327.
- K9K 628/38 est une piste documentaire et non un code moteur confirmé par VIN.
- Pas de seuils génériques imposés pour pression différentielle FAP, charge suie/cendres, pression rail ou corrections injecteurs : ces valeurs doivent être comparées aux spécifications exactes du calculateur et de la variante.
- Les codes P sont génériques; les codes DF sont spécifiques constructeur et leur interprétation complète exige outil/documentation Renault adaptés.
- Aucun déclenchement de régénération forcée, aucune commande d'actionneur, aucune procédure de desserrage haute pression.
- Les schémas sont pédagogiques et ne remplacent pas les plans constructeur.

## Mode diagnostic sans matériel (V3)

Un onglet « Sans matériel » propose des parcours guidés pour le FAP, l'injection diesel, le turbo, l'EGR, le démarrage, les fumées/fuites, les bruits et le freinage/direction/transmission. Il s'appuie sur les observations et contrôles visuels accessibles sans valise ni démontage. Les résultats distinguent les causes possibles des éléments qui ne peuvent pas être confirmés sans mesures. Les contrôles cochés et les observations peuvent être enregistrés dans l'historique local.

Le mode ne lit pas les calculateurs et ne remplace pas un diagnostic professionnel. Respecter les consignes de sécurité affichées, notamment en cas de fuite de carburant, voyant STOP, surchauffe, défaut de freinage ou de direction.


## Diagnostic approfondi du train avant (ajout V4)

Dans le diagnostic général, choisir « Bruit anormal », puis « Claquement » et une zone « Avant gauche » ou « Avant droite » pour afficher automatiquement un niveau 2. Il demande dans quelles circonstances le bruit survient (bosses, virage, freinage, accélération/décélération, braquage à l'arrêt), son rythme, le côté perçu, les interventions récentes et les signes de sécurité. Les pistes sont ensuite affinées : biellettes/silentblocs de barre stabilisatrice, triangle/rotule, coupelle/roulement supérieur, freinage, cardan/transmission ou supports moteur/boîte. Les réponses non renseignées ne sont pas interprétées comme des symptômes présents.

Le niveau 2 ne remplace pas un contrôle physique du train avant. En cas de vibration forte, roue semblant inclinée, jeu, direction instable ou claquement violent/soudain, immobiliser le véhicule en sécurité et faire contrôler avant de reprendre la route. Ne pas se glisser sous un véhicule non sécurisé et ne pas provoquer volontairement le bruit.


## Fiches tutos (ajout V5)

L'onglet « Tutos » regroupe des fiches de contrôle et d'entretien courant, avec niveau de difficulté, outillage, étapes, points de vigilance et conditions d'arrêt. Les fiches ne donnent pas de couples de serrage ni de normes d'huile : ces valeurs sont à relever dans la documentation Renault du VIN. Aucune fiche ne concerne le circuit d'injection haute pression. Pour en ajouter, compléter le tableau `tutos` à la fin du script de `index.html`.

## Améliorations V5.1

- Onglet Entretien : suivi des échéances (dernière date/km, intervalles saisis par l'utilisateur, reste en km et en jours, alerte « bientôt » / « dépassé »). Aucun intervalle par défaut : à relever dans le carnet Renault du VIN.
- Tutos : cases à cocher sur chaque étape pour suivre l'avancement.
- Robustesse : lecture du stockage local protégée, message si le stockage est indisponible, import JSON complété avec les champs manquants.

## Tutos illustrés (V5.2)

Les textes et photos des sites Oscaro, Autodoc & co sont protégés : ils ne sont pas recopiés dans ce dépôt. Les fiches Vidange et Filtre à air affichent des liens vers leurs tutoriels pas à pas (à vérifier : motorisation et version).

**Photos personnelles pas à pas.** Chaque étape affiche automatiquement une photo si le fichier existe, sinon rien. Déposer les images dans un dossier `img/` à côté de `index.html`, nommées `tuto<N>-etape<M>.jpg` (N = numéro de la fiche, M = numéro de l'étape, à partir de 1). Exemple : `img/tuto2-etape4.jpg` pour la 4e étape de la vidange. Pense à les redimensionner (≈ 1200 px de large) avant de les publier.

| N | Fiche |
|---|-------|
| 1 | Niveau d'huile |
| 2 | Vidange + filtre à huile |
| 3 | Filtre à air |
| 4 | Filtre d'habitacle |
| 5 | Durites capteur ΔP du FAP |
| 6 | Niveaux refroidissement / frein |
| 7 | Pneus et usure des freins |
| 8 | Batterie et charge |
| 9 | Train avant (contrôle visuel) |

Si l'ordre des fiches dans le tableau `tutos` change, renommer les images en conséquence.

**Liens (V5.3).** Chaque fiche renvoie vers le catalogue Oscaro Clio IV et le guide Autodoc Club Clio Grandtour IV (carrosserie Estate). Les fiches vidange, filtre à air, filtre d'habitacle, freins et train avant ont en plus un lien direct vers le tutoriel Oscaro correspondant. Pour en ajouter, compléter `tutoLinks` (clé = titre exact de la fiche).

## Codes défauts enrichis (V5.4)

- Bibliothèque portée d'une quarantaine à une centaine de codes génériques SAE (suralimentation, EGR, débitmètre, capteurs de température, FAP, températures d'échappement, rail et injecteurs, ratés de combustion, préchauffage, tension, freins, bus CAN). Chaque entrée affiche le **défaut associé** (libellé normalisé) et **ce qu'il faut vérifier**.
- Boutons de renvoi depuis chaque code vers l'onglet de diagnostic ou la fiche tuto pertinente.
- **Ma liste de codes** : ajout de codes lus à la valise / CLIP (DF Renault compris) avec le libellé exact et des notes ; stockage local, inclus dans l'export JSON.
- Les codes DF Renault ne sont volontairement pas listés en masse : un même numéro peut désigner des défauts différents selon le calculateur. Seul DF101 reste documenté, avec ses réserves.

## Codes DF (V5.5)

- Recherche tolérante : `DF101`, `DF 101`, `df-101` ou `DF53` (zéros omis) retrouvent le même code.
- Un code absent affiche une carte explicative avec un bouton « Ajouter à ma liste » qui préremplit le formulaire (code + libellé de la valise / CLIP).
- Les champs « code défaut » des onglets FAP et Injection acceptent le même format et affichent le **défaut associé** quand le code est dans la bibliothèque ou dans ta liste.
- Aucune table DF n'est intégrée : les sources se contredisent selon le calculateur (DF101 ou DF053 n'ont pas le même sens partout). Tes propres relevés font foi.
