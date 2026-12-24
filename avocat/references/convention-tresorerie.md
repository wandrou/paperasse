# Convention de trésorerie intragroupe : textes et lecture

Champ : avances entre SAS, SASU, SARL, EURL et SCI françaises d'un même groupe. Hors champ : centralisation automatique des comptes par une banque, société étrangère, SA, garanties, société en difficulté.

## Sources

Date de vérification : **22 décembre 2026**, d'après les extraits de Légifrance.

| Source | Version | Ce qu'on en retient |
|--------|---------|---------------------|
| [Art. L. 511-5 C. mon. fin.](https://www.legifrance.gouv.fr/codes/id/LEGIARTI000027643716/2014-01-01/) | Depuis le 01/01/2014, version en vigueur à relire | Opérations de crédit habituelles réservées aux établissements de crédit et sociétés de financement |
| [Art. L. 571-3 C. mon. fin.](https://www.legifrance.gouv.fr/codes/section_lc/LEGITEXT000006072026/LEGISCTA000006154711/2015-01-01/) | Depuis le 01/01/2002, version en vigueur à relire | Trois ans d'emprisonnement et 375 000 EUR d'amende |
| [Art. L. 511-7, I, 3 C. mon. fin.](https://www.legifrance.gouv.fr/loda/article_lc/LEGIARTI000049423718/2026-01-01) | En vigueur au 01/01/2026 | Exception pour les sociétés liées par le capital, avec contrôle effectif |
| [Art. L. 223-19 C. com.](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000006223120/2026-05-15) | Depuis le 21/09/2000 | SARL et EURL : rapport, approbation ou mention au registre |
| [Art. L. 223-21 C. com.](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000006223124/2015-08-08) | Depuis le 21/09/2000 | SARL et EURL : emprunt interdit aux gérants et aux associés personnes physiques, à leurs proches et aux personnes interposées |
| [Art. L. 227-10 C. com.](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000034584108) | Depuis le 06/05/2017 | SAS et SASU : rapport et vote, ou mention au registre |
| [Art. L. 612-5 C. com.](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000019981373) | Depuis le 15/02/2009 | SCI ayant une activité économique : rapport aux associés |
| [Cass. crim., 4 févr. 1985, n° 84-91.581](https://www.legifrance.gouv.fr/juri/id/JURITEXT000007064646/) | Publié au bulletin | Aide entre sociétés : intérêt commun, contrepartie ou équilibre, moyens suffisants |
| [Cass. com., 10 déc. 2003, n° 02-13.449](https://www.legifrance.gouv.fr/juri/id/JURITEXT000007476757/) | Inédit | Sociétés sœurs : le contrôle peut être exercé par une personne physique qui les dirige |
| [Cass. com., 12 mars 2025, n° 23-23.961](https://www.legifrance.gouv.fr/juri/id/JURITEXT000051336073) | Publié au bulletin | La convention ne transfère pas à elle seule l'obligation de paiement |

## Compte courant ou convention de trésorerie ?

| Flux | Document |
|------|----------|
| Associé → sa filiale uniquement | Convention de compte courant |
| Filiale → sa mère | Convention de trésorerie : la filiale n'est pas associée de sa mère |
| Entre filiales, ou dans les deux sens | Convention de trésorerie |
| Société → personne physique | Aucun des deux : dividendes ou rémunération, sinon avocat |

## Tester le périmètre

Dresser un tableau : société, associés et pourcentages, dirigeant, société qui la contrôle. Pour chacune :

- Une société du groupe la contrôle, directement ou non → elle peut entrer.
- Elle n'a en commun avec le groupe qu'une personne physique → l'arrêt de 2003 l'admet dans le cas jugé (même dirigeant, avec une participation d'au moins la moitié dans chaque société). Le signaler et faire valider.
- Elle est détenue par plusieurs personnes sans contrôle clair, ou n'a pas de lien → l'exclure.

Une participation minoritaire dans une société ne suffit pas à établir le contrôle.

## Approbations, société par société

| Forme | Convention avec | Traitement |
|-------|-----------------|------------|
| SASU | Son associé unique, son dirigeant ou une société liée à eux | Mention au registre des décisions (art. L. 227-10) |
| SAS | Son président, un dirigeant, un associé de plus de 10 % des voix ou la société qui le contrôle | Rapport puis vote des associés (art. L. 227-10) |
| EURL | Son associé unique | Mention au registre (art. L. 223-19) |
| EURL ou SARL | Une société sœur ayant le même dirigeant | Rapport et décision ; approbation **préalable** si le gérant n'est pas associé et qu'il n'y a pas de commissaire aux comptes (art. L. 223-19) |
| SARL | Un gérant, un associé ou une société liée à eux | Rapport puis vote ; l'intéressé ne vote pas |
| SCI | Son gérant ou une société liée à lui | Statuts, sinon unanimité (art. 1852 C. civ.) ; rapport de l'art. L. 612-5 si activité économique |

En cas de doute, obtenir l'approbation avant la signature. L'exception des opérations courantes conclues à des conditions normales est à manier avec prudence : ne pas la retenir sans avis.

## Protéger la société qui prête

- Plafond par société, fixé d'après sa trésorerie disponible et non d'après les besoins des autres.
- Priorité à ses propres échéances : fournisseurs, impôts, salaires, emprunts.
- Droit de refuser une avance et de demander le remboursement avec un préavis court.
- Suspension si l'emprunteuse ne peut plus payer ses dettes, sortie si le contrôle cesse.
- Relevé périodique et solde confirmé à chaque clôture.
- Conserver pour chaque avance une demande écrite et son motif.

Remonter toute la trésorerie d'une filiale est à éviter : elle perd ses moyens de payer et le dirigeant s'expose personnellement.

## Fiscalité

Taux, déduction des intérêts, avance sans intérêts et abandon de créance ont des effets fiscaux : skill `comptable`, puis validation par l'expert-comptable **avant** la signature.

## Contrôle final

- [ ] Organigramme et contrôle vérifiés pour chaque société
- [ ] Aucune personne physique emprunteuse, directement ou par société interposée
- [ ] Intérêt et capacité de chaque prêteuse documentés
- [ ] Plafond par société, taux écrit, préavis
- [ ] Statuts de chaque société lus
- [ ] Approbations obtenues ou prévues avant la signature
- [ ] Absence de solidarité écrite
- [ ] Une signature par société, avec la qualité du signataire
