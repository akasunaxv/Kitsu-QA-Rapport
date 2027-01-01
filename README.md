# Audit communautaire KITSU.GAMES

### Rapport indépendant — 31 décembre 2026

L'objectif de ce dossier est de signaler les anomalies et d'aider l'équipe Kitsu à améliorer le jeu. Les résultats distinguent les anomalies observées sur le site en direct, les reproductions hors ligne et les risques restant à vérifier.

> Les simulations locales ne permettent pas de certifier le comportement du serveur officiel. Aucun paiement, échange, invocation, réclamation de récompense ou autre manipulation de l'économie n'a été exécuté dans le cadre de cet audit.

## Complément du 1er janvier 2027 — deux nouveaux signalements

**[Ouvrir le rapport HTML interactif en ligne](https://akasunaxv.github.io/Kitsu-QA-Rapport/Kitsu-QA-Nouveaux-Signalements.html)** — liste consultable des cartes, noms, raretés et identifiants. [Télécharger le fichier HTML](Kitsu-QA-Nouveaux-Signalements.html) si nécessaire.

- **Dégâts de zone incorrects après un K.O.** : 543 cartes de base (1 086 fiches avec variantes), reproduit hors ligne sur le moteur du 31 décembre. Exemple : Rock Lee SR, une technique qui tue la cible centrale oublie le voisin droit.
- **Illustration de Son Goku (Super Saiyan Blue) UR et UR-X** : la source référencée renvoyait HTTP 404. L’affichage final reste à confirmer en jeu.

Ces deux signalements complètent le rapport historique ci-dessous ; les six dossiers déjà signalés ne sont pas répétés dans le fichier HTML. Aucun bug critique confirmé sur le serveur officiel.

## Synthèse

| Catégorie | Observation | Statut |
|---|---|---|
| Bug (nouveau) | Dégâts de zone incorrects après un K.O. — Rock Lee et 543 cartes de base | Reproduit hors ligne |
| Visual (nouveau) | Son Goku Super Saiyan Blue UR/UR-X — source image HTTP 404 | À confirmer en jeu |
| Website | Avertissement de sauvegarde trop volumineuse | Observé en direct ; conséquences à vérifier en ticket |
| Bug | Durée de certains buffs et malus | Reproduit hors ligne |
| Bug | Diavolo : bonus de la prochaine attaque | Reproduit hors ligne |
| Bug | Zeref : calendrier du passif | Reproduit hors ligne |
| Crash | Erreur de décision de l'IA d'arène | Reproduit hors ligne |
| Bug | Cohérence des collectifs et conservation des EX | À vérifier |
| Bug | Combats très prolongés avec Volcanica | Cas expérimental, non confirmé en jeu |
| Visual | 13 illustrations de basse résolution | Observé sur les fiches publiques |
| Visual | Classement de puissance #0 | Observé en direct |
| Website | Raretés, passifs et informations commerciales obsolètes | Observé sur le site public |

## 1. Sauvegarde

Une tentative de sauvegarde en ligne a signalé un fichier trop volumineux dans la console du navigateur lors d'une consultation normale. Ce constat est à traiter en ticket avec l'équipe Kitsu afin de déterminer sa cause et de vérifier la bonne persistance des données. Aucune perte de progression n'a été confirmée.

## 2. Bugs de combat

### Diavolo LR, LR-X et Souverain du Destin

La technique doit renforcer la prochaine attaque de 25 %. Sur l'archive du moteur du 29 décembre, le bonus disparaît avant la prochaine action : 96 observations sur 96 essais.

Sources : [Diavolo](https://kitsu.games/cartes/jojos-bizarre-adventure/diavolo) et [Souverain du Destin](https://kitsu.games/cartes/jojos-bizarre-adventure/diavolo-souverain-du-destin).

### Durée des bonus d'équipe

97 compétences sur les 106 étudiées présentent un raccourcissement du bonus d'ATK prévu pour deux tours, soit 776 reproductions hors ligne. Exemples : [Muzan](https://kitsu.games/cartes/demon-slayer/muzan-kibutsuji-roi-des-demons), [Kanki](https://kitsu.games/cartes/kingdom/kanki-general-brigand) et [Griffith](https://kitsu.games/cartes/berserk/griffith). Il faut clarifier la convention souhaitée pour compter les tours des alliés.

### Malus d'ATK et Scellé

Certaines réductions d'ATK d'un tour, par exemple celles de [Jiren](https://kitsu.games/cartes/dragon-ball-z/jiren-full-power) ou [Zamasu](https://kitsu.games/cartes/dragon-ball-z/zamasu-fusionne-forme-corrompue), peuvent disparaître avant la riposte de la cible. Des sceaux d'un tour et certains auto-bonus sont touchés par un problème apparent de durée similaire. Il est recommandé de vérifier les effets censés couvrir une action complète.

### Zeref LR/LR-X

Le [passif sur la fiche officielle](https://kitsu.games/cartes/fairy-tail/zeref) annonce un déclenchement aux tours personnels 3, 6 et 9. Dans les tests hors ligne du moteur du 31 décembre, il se déclenche aux tours 1, 4 et 7. À revalider en jeu.

### Volcanica

Des essais artificiellement prolongés ont montré une croissance importante des PV maximums et des combats sans issue dans la limite du banc de test. Il ne s'agit pas d'une faille confirmée dans la Tour ou l'arène officielle. La limite et la règle de cumul méritent une vérification.

## 3. Crash et blocages

Des erreurs de décision de l'IA locale d'arène ont été observées dans des scénarios incluant Zeke UR et Yuuichirou Kurono UR. L'erreur apparente concerne une prévision après la fin d'un combat projeté. Cela ne démontre pas que jouer ces cartes provoque systématiquement un crash sur le serveur.

La correction expérimentale du contrôle de fin de branche a permis de terminer les 64 reprises ciblées. Les preuves techniques sont réservées à l'équipe de développement.

## 4. Collectifs et Transcendance

- Des entrées homonymes de collectifs présentant des membres communs sont présentes dans les données publiques. Le moteur archivé peut comptabiliser plusieurs bonus de ce type. L'intention et la cohérence du cumul sont à confirmer par l'équipe.
- Le badge EX et la règle de conservation automatique annoncée à la Transcendance prêtent à confusion. Dans l'aperçu étudié, certaines exclusivités nécessitent une sélection manuelle. L'interface devrait identifier sans ambiguïté les cartes conservées ou perdues. Aucune perte définitive n'a été testée.

Aucun bug de duplication de cartes, de gemmes infinies ou de Transcendance illimitée n'a été confirmé. Les vérifications nécessitant un accès serveur doivent rester dans le cadre autorisé par le développeur.

## 5. Visual — illustrations basse résolution

L'inspection des 45 galeries publiques a couvert 4 363 affichages chargés, incluant des cartes présentées plusieurs fois. Treize illustrations de basse résolution ont été repérées. Les visuels DBZ de 144 × 256 pixels sont particulièrement visibles en agrandissement.

| Carte | Série | Dimensions intrinsèques | Lien |
|---|---|---:|---|
| C-17 | Dragon Ball Z | 144 × 256 | [Fiche](https://kitsu.games/cartes/dragon-ball-z/c-17) |
| Majin Buu | Dragon Ball Z | 144 × 256 | [Fiche](https://kitsu.games/cartes/dragon-ball-z/majin-buu) |
| Gotenks | Dragon Ball Z | 144 × 256 | [Fiche](https://kitsu.games/cartes/dragon-ball-z/gotenks) |
| Bojack | Dragon Ball Z | 144 × 256 | [Fiche](https://kitsu.games/cartes/dragon-ball-z/bojack) |
| Kale | Dragon Ball Z | 144 × 256 | [Fiche](https://kitsu.games/cartes/dragon-ball-z/kale) |
| Baby | Dragon Ball Z | 144 × 256 | [Fiche](https://kitsu.games/cartes/dragon-ball-z/baby) |
| Gamma 1 (à venir) | Dragon Ball Z | 144 × 256 | [Fiche](https://kitsu.games/cartes/dragon-ball-z/gamma-1) |
| Gamma 2 (à venir) | Dragon Ball Z | 144 × 256 | [Fiche](https://kitsu.games/cartes/dragon-ball-z/gamma-2) |
| Maris-Stella | Tokyo Ghoul | 230 × 167 | [Fiche](https://kitsu.games/cartes/tokyo-ghoul/maris-stella) |
| Karl Neumann | Monster | 225 × 169 | [Fiche](https://kitsu.games/cartes/monster/karl-neumann) |
| Lotte Frank | Monster | 225 × 169 | [Fiche](https://kitsu.games/cartes/monster/lotte-frank) |
| Hawk Mama | Seven Deadly Sins | 230 × 129 | [Fiche](https://kitsu.games/cartes/seven-deadly-sins/hawk-mama) |
| Carrie McCuring | Inazuma Eleven | 225 × 169 | [Fiche](https://kitsu.games/cartes/inazuma-eleven/carrie-mccuring) |

Les fiches agrandissent certaines de ces images à environ 308 × 352 pixels. Le recadrage des images horizontales de très faible hauteur peut aggraver la perte de netteté. Des images de meilleure résolution permettraient de corriger ce problème.

## 6. Visual / Website — cohérence des informations

- [Pixie-Bob SSR éveillée](https://kitsu.games/#card/59830041) affiche un classement de puissance #0 sur 4 242.
- Le [catalogue](https://kitsu.games/cartes) annonce six raretés et n'identifie pas correctement les MR : [Muzan Roi des démons](https://kitsu.games/cartes/demon-slayer/muzan-kibutsuji-roi-des-demons) apparaît comme LR sur sa fiche publique alors qu'il est MR en jeu.
- La [fiche Ymir SSR](https://kitsu.games/cartes/l-attaque-des-titans/ymir) indique que seules les LR ont un passif, alors que la [fiche Dr Marcoh SSR](https://kitsu.games/cartes/fullmetal-alchemist/dr-marcoh) décrit bien un passif.
- Les [CGV](https://kitsu.games/cgv), section 2, affichent sept offres à « 0 gemme » pour des montants payants, dont une à 299,99 €. Il ne s'agit pas d'une preuve qu'un achat ne livre rien. La section 11 omet aussi les MR du tableau des taux.
- Les coordonnées de contact des [mentions légales](https://kitsu.games/mentions-legales), des CGV et de la [politique de confidentialité](https://kitsu.games/confidentialite) sont encore à compléter.

## 7. Couverture des vérifications indépendantes

| Périmètre | Contrôles |
|---|---:|
| Cartes de base | 4 242 |
| Variantes internes | 4 241 |
| Combats locaux : campagne, Cauchemar, Tour, arène | 67 864 |
| États intermédiaires examinés | 1 899 402 |
| Contrôles des états d'unités | 9 513 610 |
| Combats résolus dans la limite | 67 854 |
| Duels atteignant la borne de 300 actions | 10 |
| Statistiques de modules | 585 |
| Galeries du catalogue public | 45 |
| Affichages chargés | 4 363 |

La passe indépendante ci-dessus repose sur l'archive du 29 décembre ; les constats de l'audit initial du 31 décembre sont également résumés lorsque pertinents. Aucun nouvel état de combat invalide n'a été détecté dans cette passe archivée. Ces chiffres ne garantissent pas l'absence de bugs dans toutes les combinaisons ni sur le serveur actuel.

Les détails de sécurité, les données privées et les tests nécessitant un environnement de recette ne sont pas publiés. Merci à l'équipe Kitsu pour la possibilité de remonter ces anomalies.

## 8. Vérification défensive complémentaire

512 relectures hors ligne de combats contenant uniquement des actions légales ont produit le même résultat, le même nombre de tours et le même nombre de survivants que les exécutions initiales (512/512). Ce test vérifie la reproductibilité du moteur archivé, **pas** l'efficacité du système anti-triche déployé. Aucun contournement de protection, automatisme de jeu en production ou test sur les sanctions n’a été réalisé. L'évaluation du dispositif anti-triche et de ses faux positifs nécessite la coopération du développeur dans un environnement autorisé.
