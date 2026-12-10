# Note de qualification juridique : système de scoring de crédit (cas fictif)

Projet : audit éthique et juridique d'un modèle de scoring de crédit, réalisé dans le cadre du DU « Responsable de l'éthique de l'intelligence artificielle » (Université d'Artois). Version de travail, décembre 2026.

**Avertissement.** Cette note est un exercice pédagogique sur un cas fictif et des données publiques (German Credit). Elle ne constitue pas un avis juridique. Les textes et calendriers cités évoluent : à revérifier avant toute publication, idéalement avec la relecture d'un juriste.

## 1. Description du système audité

- **Acteur** : une banque fictive propose du crédit à la consommation à des particuliers (personnes physiques).
- **Système** : un modèle de régression logistique entraîné sur 1 000 dossiers (jeu German Credit). Il estime la probabilité de remboursement et le crédit est accordé si cette probabilité atteint 0,5.
- **Usage** : aide à la décision d'octroi ou de refus. Dans le scénario retenu, le score pèse fortement sur la décision finale.
- **Rôles** : la banque est **déployeuse** du système. Si elle l'a développé elle-même, elle est aussi **fournisseuse** (au sens du règlement sur l'IA).
- **Personnes concernées** : les demandeurs de crédit, dont certains appartiennent à des groupes protégés (âge, sexe, situation familiale, statut d'étranger).

## 2. Qualification au regard du règlement européen sur l'IA (AI Act)

### 2.1 Est-ce un « système d'IA » ?

Un modèle d'apprentissage automatique qui produit un score à partir de données d'entrée entre dans la logique de la définition de l'article 3. Point de prudence : une régression logistique est une méthode statistique simple, et les lignes directrices de la Commission sur la définition du système d'IA (2025) précisent que certaines méthodes statistiques basiques peuvent être exclues. Pour ce cas, on retient par hypothèse la qualification de système d'IA, car le modèle est entraîné sur des données et infère un résultat. Ce point est à revérifier.

### 2.2 Est-il à haut risque ?

Oui, très probablement. L'annexe III, point 5, range parmi les usages à haut risque les systèmes destinés à **évaluer la solvabilité des personnes physiques ou à établir leur note de crédit**, à l'exception de ceux utilisés pour détecter la fraude financière. Par ailleurs, un système d'annexe III qui réalise du **profilage** de personnes physiques est toujours considéré comme à haut risque : la dérogation de l'article 6, paragraphe 3 (risque non significatif) ne joue donc pas.

### 2.3 Calendrier d'application

Le règlement a été modifié par l'« Omnibus numérique » sur l'IA, désormais entré en vigueur. Selon les synthèses consultées, l'application des obligations des systèmes à haut risque autonomes de l'annexe III est repoussée au **2 décembre 2027** (au lieu du 2 août 2026). Date à revérifier avant publication.

### 2.4 Obligations principales

| Obligation | Article | Idée essentielle |
| --- | --- | --- |
| Gestion des risques | 9 | Processus continu d'identification et de réduction des risques sur tout le cycle de vie |
| Gouvernance des données | 10 | Données pertinentes et représentatives, examen des biais susceptibles d'affecter les droits fondamentaux |
| Documentation technique | 11 | Dossier démontrant la conformité, avant la mise sur le marché |
| Journalisation | 12 | Enregistrement automatique des événements pour assurer la traçabilité |
| Transparence et notice | 13 | Informations permettant aux déployeurs d'interpréter les résultats |
| Contrôle humain | 14 | Supervision humaine effective, capacité d'ignorer ou de corriger la sortie |
| Exactitude, robustesse, cybersécurité | 15 | Niveaux de performance déclarés, résistance aux erreurs et aux attaques |
| Système de gestion de la qualité | 17 | Organisation interne de la conformité (fournisseur) |
| Obligations du déployeur | 26 | Usage conforme à la notice, supervision humaine, conservation des journaux, information des personnes |
| Analyse d'impact sur les droits fondamentaux | 27 | Exigée de certains déployeurs, dont ceux de systèmes d'évaluation de solvabilité |
| Droit à l'explication | 86 | Explication de la décision individuelle fondée sur la sortie du système |

## 3. Qualification au regard du RGPD

### 3.1 Décision automatisée (article 22)

L'article 22 protège contre les décisions fondées exclusivement sur un traitement automatisé et produisant des effets juridiques ou significatifs. Un refus de crédit est une décision à effet significatif. Dans l'arrêt **SCHUFA** (CJUE, 7 décembre 2023, C-634/21), la Cour a jugé que l'établissement d'un score peut constituer lui-même une « décision automatisée » lorsque le tiers qui le reçoit s'en remet largement à lui pour décider. Conséquence pour le cas : si le score pèse de façon déterminante sur l'octroi, l'article 22 s'applique.

Les exceptions (nécessité contractuelle, autorisation par le droit, consentement explicite) sont encadrées par des garanties : **intervention humaine, possibilité d'exprimer son point de vue et de contester la décision** (article 22, paragraphe 3).

### 3.2 Autres points du RGPD à traiter

- **Principes** (article 5) : licéité, loyauté, minimisation, exactitude des données.
- **Information et accès** (articles 13 à 15) : informations utiles sur la logique sous-jacente en cas de décision automatisée.
- **Analyse d'impact** (article 35) : nécessaire ici (évaluation systématique de personnes, décision automatisée à effet significatif).
- **Protection dès la conception** (article 25).
- **Données sensibles** (article 9) : l'âge et le sexe ne sont pas des catégories particulières, mais certaines variables (nationalité, statut d'étranger) peuvent servir de proxys d'origine. À examiner.
- **Doctrine de la CNIL** : un projet de recommandation sur l'évaluation de la solvabilité dans l'octroi de crédit a été soumis à consultation (synthèse publiée en mai 2026). À vérifier s'il a été finalisé.

## 4. Droit du crédit à la consommation

La directive (UE) 2023/2225 (« CCD2 »), transposée en France par l'ordonnance n° 2025-880 du 3 septembre 2025, s'applique **depuis le 20 novembre 2026** aux offres émises à partir de cette date. En matière d'évaluation de solvabilité, retenez surtout que, lorsque celle-ci repose sur un traitement automatisé de données personnelles, le prêteur doit informer l'emprunteur de son droit à une intervention humaine, et que l'emprunteur peut obtenir une explication de l'évaluation. Références : Code de la consommation (articles L. 312-16 et L. 313-16 sur l'obligation d'évaluer la solvabilité). Le détail des dispositions nationales est à vérifier dans les textes de transposition.

Pour le secteur bancaire, les orientations de l'ABE (EBA) sur l'octroi et le suivi des prêts sont également à consulter.

## 5. Non-discrimination

- **Sexe** : la directive 2004/113/CE interdit les discriminations fondées sur le sexe dans l'accès aux biens et services, y compris le crédit. Le sexe et la situation de famille figurent aussi parmi les critères de discrimination du droit français (Code pénal, article 225-1).
- **Âge** : le droit de l'Union n'a pas de directive générale interdisant la discrimination par l'âge dans l'accès aux services (la directive 2000/78/CE ne vise que l'emploi). Le droit national peut l'encadrer ; en France, l'âge figure parmi les critères du Code pénal, avec des exceptions possibles. Point à faire valider par un juriste.
- **Discrimination indirecte** : une règle apparemment neutre qui désavantage particulièrement un groupe protégé est suspecte, sauf justification objective et proportionnée. Retirer l'attribut sensible ne suffit donc pas si des variables proxys produisent le même effet.

## 6. Application aux constats de l'audit

Les journaux d'audit du projet (notebook) font ressortir :

1. un taux de faux refus nettement plus élevé pour les moins de 25 ans (écart moyen d'environ 17 points sur 20 découpages) ;
2. un écart du même sens pour les femmes (observé sur un seul découpage, groupes de taille limitée) ;
3. un écart de faux refus qui persiste, à 13 points, après retrait de la variable « âge », car l'âge reste reconstituable à partir des autres variables (AUC de 0,80).

**Lecture juridique prudente.** Ces écarts sont des **signaux d'alerte**, pas des preuves de discrimination : ils reposent sur un petit échantillon, un jeu de données ancien et un seuil de décision choisi arbitrairement. Pour qualifier juridiquement une discrimination, il faudrait comparer des situations réellement comparables et examiner les justifications possibles. En revanche, ils suffisent à déclencher l'obligation de **diligence** : examen des biais (article 10), gestion des risques (article 9), analyse d'impact (RGPD article 35, AI Act article 27) et mesures correctives.

## 7. Tableau de correspondance : exigence, risque, preuve attendue, état du projet

| Exigence | Risque principal | Preuve attendue | État dans le projet |
| --- | --- | --- | --- |
| Gestion des risques (AI Act 9) | Risques non identifiés ni suivis | Registre des risques, plan de suivi | Partiel (journaux d'audit) |
| Gouvernance des données et biais (AI Act 10) | Données non représentatives, biais | Fiche de données, tests d'équité, analyse des proxys | Partiel (équité et proxys testés) |
| Documentation technique (AI Act 11) | Système non auditable | Fiche modèle, dossier technique | À faire |
| Journalisation (AI Act 12) | Décisions non traçables | Spécification des journaux | Hors périmètre du notebook, à décrire |
| Transparence et explicabilité (AI Act 13, RGPD 15, CCD2) | Client privé d'explication | Explications individuelles (SHAP), notice | À faire |
| Contrôle humain (AI Act 14, RGPD 22) | Décision sans recours | Procédure de revue des cas proches du seuil | À faire (recommandation) |
| Exactitude et robustesse (AI Act 15) | Performance instable selon les groupes | AUC, tests de stabilité | Partiel |
| Analyse d'impact (AI Act 27, RGPD 35) | Atteinte aux droits non évaluée | Analyse d'impact rédigée | À faire |
| Non-discrimination (directive 2004/113, droit national) | Désavantage de groupes protégés | Mesures d'équité, justification, plan correctif | Partiel (mesure faite, remèdes à tester) |
| Évaluation de solvabilité (CCD2, Code de la consommation) | Évaluation non minutieuse ou non explicable | Procédure d'évaluation documentée | À faire |

## 8. Limites de la note

- Cas fictif, jeu de données public et ancien, échantillon de 1 000 dossiers.
- Qualification de « système d'IA » à confirmer pour une régression logistique.
- Calendrier de l'AI Act en évolution : à revérifier au moment de la publication.
- Articulation exacte entre AI Act, RGPD, CCD2 et droit bancaire à faire valider par un juriste.
- Aucune analyse du droit d'un autre État membre ou hors UE.

## 9. Sources à consulter avant publication

- Règlement (UE) 2024/1689 (AI Act) et sa modification par l'Omnibus numérique sur l'IA.
- Règlement (UE) 2016/679 (RGPD) ; arrêt CJUE du 7 décembre 2023, SCHUFA, C-634/21.
- Directive (UE) 2023/2225 : https://eur-lex.europa.eu/eli/dir/2023/2225
- Synthèse de la Direction des affaires juridiques sur la réforme du crédit à la consommation : https://www.economie.gouv.fr/daj/la-reforme-du-credit-la-consommation-entre-en-vigueur-le-20-novembre-2026
- Directive 2004/113/CE (égalité de traitement femmes-hommes, biens et services) ; Code pénal, article 225-1.
- CNIL : recommandation sur l'évaluation de la solvabilité (consultation 2025, synthèse mai 2026).
