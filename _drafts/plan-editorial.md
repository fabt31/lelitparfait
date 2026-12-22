# Plan éditorial — lelitparfait.fr

Fichier de travail (dossier `_drafts`, non publié par GitHub Pages). Tenu à jour par la tâche hebdomadaire de contenu.
Règle : semaine ISO paire = nouvel article ; semaine ISO impaire = remise à jour approfondie d'une page existante.
Rien n'est publié sans le « publie » de Fabien.

## Pages publiées (d'après sitemap.xml au 21/12/2026)

| URL | Rubrique | Dernière mise à jour (lastmod) |
|---|---|---|
| / | Accueil | 2026-12-08 |
| /matelas/ | Matelas (hub) | 2026-12-08 |
| /matelas/meilleurs-matelas-2026/ | Matelas | 2026-12-08 |
| /matelas/mousse-ou-ressorts/ | Matelas | 2026-12-08 |
| /matelas/mal-de-dos/ | Matelas | 2026-12-08 |
| /matelas/pas-cher/ | Matelas | 2026-12-08 |
| /matelas/surmatelas/ | Matelas | 2026-12-08 |
| /acheter-un-matelas/ | Acheter (hub) | 2026-11-15 |
| /oreillers/ | Oreillers (hub) | 2026-11-15 |
| /oreillers/cervicales/ | Oreillers | 2026-12-22 |
| /couettes/ | Couettes (hub) | 2026-11-15 |
| /couettes/hiver-grammage/ | Couettes | 2026-12-08 |
| /entretien/ | Entretien (hub) | 2026-11-15 |
| /entretien/protege-matelas-alese/ | Entretien | 2026-12-14 |
| /entretien/nettoyer-un-matelas/ | Entretien | 2026-11-15 |
| /a-propos/ | À propos | 2026-09-11 |

## Remises à jour

| Date | Page | Statut | Pourquoi |
|---|---|---|---|
| 2026-12-22 (S52) | /oreillers/cervicales/ | Publié le 22/12/2026 (« ok » de Fabien) : section « Quel oreiller conseillent les kinés ? », nouveau titre et nouvelle description. Fourchettes non revérifiées | Requête « oreiller conseillé par les kinés » : 168 impressions, 0 clic, position 29,1 sur 3 mois. Bilan à faire fin janvier 2027 |
| 2026-12-14 (S51) | /entretien/protege-matelas-alese/ | Publié le 14/12/2026 sans correction (« publie » de Fabien). Fourchettes du registre conservées avec la date du dernier relevé (05/12) : amazon.fr refusé par le navigateur intégré le 14/12, prix et fiches produits non revérifiés. Aucun nouveau produit au registre. | Candidate désignée au S49 et page la plus faible des rubriques : chiffres non sourcés (« 2 millions d'acariens », « 1 litre de transpiration par nuit », « doublez la durée de vie »), référence ANSES non vérifiable (la recommandation 60 °C vient de santé.fr/HCSP et de Test-Achats), erreur sur les tailles (« queen = 160×200 »), liens courts amzn.to, allégations « anti-acariens » contredites par les revues Cochrane, ni FAQ, ni tableau, ni ItemList/FAQPage, métadonnées Open Graph/Twitter incomplètes. Vraies questions d'internautes : fils du forum Que Choisir (« Alèse / protège-matelas : vrais avantages et inconvénients », « Bien choisir son protège-matelas »), page explicative d'IKEA sur la différence alèse / protège-matelas, nombreux comparatifs. Ajouts : définitions sourcées, tableau des formes, garantie (Epeda, IKEA), acariens (santé.fr, CHUV, Cochrane), OEKO-TEX, bonnet, entretien de la membrane, remplacement, FAQ de 7 questions. |
| 2026-11-30 (S49) | /oreillers/cervicales/ | Publié le 08/12/2026 (précision sur le test Test-Achats, nuance INSV / Que Choisir, photos des fiches revues ; fourchettes du 30/11 non revérifiées, Amazon bloqué) | Page la plus faible parmi les plus anciennes (15/11) : un seul produit en lien court amzn.to vendu par un revendeur tiers (63 avis), allégations santé non sourcées (« recommandé par les kinés », durées de vie chiffrées sans source), pas de FAQ ni de tableau comparatif, classes CSS non définies (encadrés et boutons sans style), une balise `</div>` en trop, image produit et og:image peu adaptées, title de 61 caractères. Intention de recherche commerciale forte (« meilleur oreiller cervical », « quel oreiller pour les cervicales » : nombreux comparatifs et guides francophones, questions récurrentes sur le forum Que Choisir). |

Pistes pour les prochaines remises à jour :
- **S53 (lundi 28/12/2026) : /matelas/mal-de-dos/, page choisie par Fabien le 22/12/2026.** Elle passe avant /entretien/nettoyer-un-matelas/.
  - Pourquoi (Search Console, 3 mois au 22/12) : 346 impressions, 1 clic ; requête « meilleur matelas pour le dos » : 28 impressions, 0 clic, position 28,6.
  - Intention visée : « meilleur matelas pour le dos » (choisir un modèle). Le title et l'introduction ne parlent aujourd'hui que du mal de dos au réveil. Une réponse courte dès le début, sans prétendre qu'un matelas soigne.
  - Affirmations de santé sans source, à sourcer ou à retirer : « consensus médical » pour une fermeté de 5 à 7 sur 10, 2 à 4 semaines d'adaptation, hernie discale et matelas plus ferme, test du matin et test de l'hôtel, lattes à moins de 6 cm, oreiller « plus de différence qu'un changement de matelas ».
  - Manquent : tableau comparatif, FAQ (et FAQPage), ItemList. Un seul modèle détaillé (SIMPUR Magestic) ; Bedshire Hybrid cité sans fiche ni lien. N'utiliser que des modèles du registre si Amazon est toujours refusé.
  - Les deux boutons Amazon mènent à la même fiche, alors que le second annonce « les matelas pour le mal de dos » : à corriger.
  - Ne pas empiéter sur /matelas/meilleurs-matelas-2026/ (sélection générale).
- ~~/entretien/protege-matelas-alese/~~ → publié le 14/12/2026 (S51). Correctif du 14/12 après-midi, d'après la fiche Amazon du Dreamzie (B073P3PFQ7) relevée par Fabien : tissu 80 % coton / 20 % polyester (et non microfibre), OEKO-TEX Standard 100 annoncé, hauteur de bonnet non précisée (le « 35 cm » n'avait pas de source) ; corrigé sur protège-matelas, surmatelas et la mention OEKO-TEX de nettoyer-un-matelas (qui était juste sur le fond). La fiche Ôhm (B0DY873BTG) n'a pas été revérifiée.
- /entretien/nettoyer-un-matelas/ (lastmod 15/11, la plus ancienne des pages d'article) : chiffres non sourcés (« 25 litres de transpiration par an », « plusieurs millions d'acariens », « 70 à 80 % des acariens »), effet des UV et huiles essentielles présentés sans source, liens Amazon à vérifier. Candidate pour la prochaine semaine impaire après S53.
- /matelas/ (hub, contenu du 15/11) : affirmations non sourcées repérées le 21/12 en préparant S52 (« 26 ans de notre vie » passés à dormir, durées de vie par matière, fermeté « 5 à 7 sur 10 » selon le poids, « les hybrides dominent le haut de gamme depuis 2020 », tableau des budgets). À reprendre lors d'une prochaine remise à jour.
- Image `assets/img/matelas-entretien-slaap.webp` : vérifiée le 21/12, elle montre un couple en train de cuisiner, sans literie. Elle n'est utilisée que sur la page Crédits photos ; ne pas l'employer pour illustrer un article de literie.

## Nouveaux articles

| Date | Sujet | Statut | Pourquoi |
|---|---|---|---|
| 2026-12-21 (S52) | Dimensions de matelas : quelle taille choisir ? — /matelas/dimensions/ | Publié le 21/12/2026 à /matelas/dimensions/ (ligne 160 × 190 ajoutée à la relecture, d'après Que Choisir) | Sujet absent du site (seuls des renvois ponctuels aux tailles : bonnet du protège-matelas, tailles de couette sur /couettes/), nœud `dimensions-matelas` prévu dans graph.yaml. Vraies questions d'internautes : nombreux guides francophones dédiés (Conforama, Presse-citron, Futura, Matelas Experience, « 140x190 ou 160x200 ») et questions récurrentes (« quelle taille pour deux adultes ? », « faut-il plus de 190 cm ? », « changer de format oblige-t-il à tout racheter ? »). Sujet stable, utile toute l'année et qui ne dépend pas d'Amazon (bloqué les 07/12 et 14/12) : aucun nouveau produit, seuls les deux protège-matelas du registre sont repris avec leur fourchette du 05/12, plus des boutons de recherche Amazon par taille. Sources : INSV (carnet n°2, 2026), UFC-Que Choisir (guide matelas, tolérances, guide matelas bébé), Test-Achats, santé.fr, IKEA, La Maison Saint-Gobain. |
| 2026-12-07 (S50) | Surmatelas : quand il est utile et comment le choisir — /matelas/surmatelas/ | Publié le 08/12/2026 à /matelas/surmatelas/ (avec boutons de recherche Amazon par matière, sans sélection de produits : Amazon bloqué) | Sujet absent du site (aucune mention de « surmatelas » dans les pages publiées), nœud `surmatelas` prévu dans graph.yaml et appelé par la page mal de dos. Vraies questions d'internautes : nombreux fils du forum Que Choisir (« conseils surmatelas mémoire de forme », « conseil surmatelas sur matelas ferme », matelas trop dur), guides et réponses d'expert dédiés chez Test-Achats. Moment opportun : couchages d'appoint pendant les fêtes, mémoire de forme qui durcit dans une chambre froide. Guide sans sélection de surmatelas : amazon.fr refusé par le navigateur intégré le 07/12 (« safety restrictions »), donc aucun produit nouveau vérifié ; seuls les deux protège-matelas du registre sont repris. |

## Idées en réserve (nœuds « planned » de graph.yaml, à vérifier par recherche avant de les proposer)

- Sommier : lattes, tapissier ou ressorts (/sommiers/)
- ~~Surmatelas (/surmatelas/)~~ → publié le 08/12/2026 sous /matelas/surmatelas/ (sélection de surmatelas à ajouter quand Amazon sera lisible)
- ~~Tailles et dimensions de matelas (/matelas/dimensions/)~~ → publié le 21/12/2026 (S52)
- Matelas enfant (/matelas/enfant/)
- Matelas pour couple / dormir à deux (/matelas/couple/)
- Couette 4 saisons (/couettes/4-saisons/)
- Oreiller à mémoire de forme (/oreillers/memoire-de-forme/)
- Hauteur d'oreiller (/oreillers/hauteur/)
- Acariens et literie (/entretien/acariens/)
- Quand changer de matelas (/entretien/quand-changer-de-matelas/)
- Température de la chambre (/sommeil/temperature-chambre/)

## Sujets écartés

| Date | Sujet | Raison |
|---|---|---|
| — | — | — |
