# AutoDiag Clio IV — V4 atelier (prototype local)

Application web autonome ciblant la Renault Clio IV Estate Intens 1.5 dCi 90 de 2018, boîte manuelle 5 rapports.

## Démarrer
Ouvrir `index.html` dans un navigateur moderne (Chrome, Edge, Firefox, Safari). Pas de serveur ni de dépendance requis pour l'utilisation locale.

## Fonctions
- Diagnostic général guidé : bruit, voyant, démarrage, puissance, fumée/fuite, train roulant, embrayage/boîte.
- Module FAP : relevés de pression différentielle (moteur arrêté, ralenti, régime stabilisé), charge de suie/cendres, températures, historique et état de régénération, inspection des durites, analyse prudente.
- Module injection Common Rail : pression rail demandée/mesurée, régime de lancement, corrections injecteurs, test de retours, filtre gazole, prise d'air, tension batterie.
- Bibliothèque initiale de codes SAE P0xxx, plus DF101 documenté comme code constructeur rapporté sur Clio IV pour le circuit capteur pression différentielle FAP. La table DF Renault complète n'est pas incluse.
- Schémas pédagogiques SVG (FAP, injection, suralimentation, train avant).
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
