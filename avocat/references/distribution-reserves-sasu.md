# Distribution de réserves d'une SASU : textes et calcul

Champ : distribution de réserves libres par l'associé unique, entre deux approbations de comptes. Hors champ : dividende annuel, acompte sur dividendes, prime d'émission, réduction de capital.

## Sources

Date de vérification : **22 décembre 2026**, d'après les extraits de Légifrance.

| Source | Version | Ce qu'on en retient |
|--------|---------|---------------------|
| [Art. L. 232-11 C. com.](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000006229026) | Depuis le 04/01/2003 | Postes de réserve indiqués expressément ; pas de distribution si les capitaux propres tombent sous le capital augmenté des réserves non distribuables |
| [Art. L. 232-10, L. 232-12 et L. 232-13 C. com.](https://www.legifrance.gouv.fr/codes/section_lc/LEGITEXT000005634379/LEGISCTA000006161291/) | L. 232-12 et L. 232-13 : depuis le 21/09/2000 | Réserve légale ; conditions de l'acompte et dividende fictif ; mise en paiement |
| [Art. L. 227-9 C. com.](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000051322706) | Depuis le 01/10/2025 | En SAS, les attributions des assemblées sur les bénéfices reviennent aux associés ; les décisions de l'associé unique sont répertoriées dans un registre |

## Calcul

Deux limites se cumulent. Le montant distribuable est la plus basse des deux :

1. le solde du poste de réserve libre ;
2. `capitaux propres − capital − réserves non distribuables`.

**Exemple (chiffres fictifs)** : capital 5 000 EUR, réserve légale 500 EUR, autres réserves 30 000 EUR, report à nouveau −6 000 EUR. Capitaux propres : 29 500 EUR.

- Limite 1 : 30 000 EUR.
- Limite 2 : 29 500 − 5 000 − 500 = 24 000 EUR.
- Maximum : **24 000 EUR**, et non 30 000 EUR.

Partir des derniers comptes approuvés, puis tenir compte des distributions faites et des pertes subies depuis. L'écart de réévaluation n'est pas distribuable. Subventions, provisions réglementées et frais de développement non amortis peuvent aussi changer le résultat : faire valider le calcul par l'expert-comptable.

## Ne pas confondre

| Opération | Base | Traitement |
|-----------|------|------------|
| Dividende annuel | Bénéfice de l'exercice approuvé | Skill `comptable`, `templates/approbation-comptes.md` |
| Acompte sur dividendes | Bénéfice de l'exercice en cours ou non encore approuvé | Bilan certifié par un commissaire aux comptes : hors champ |
| Distribution de réserves | Réserves libres des derniers comptes approuvés | Ce document |

L'art. L. 232-11 prévoit que les dividendes sont prélevés en priorité sur le bénéfice distribuable de l'exercice. Si des comptes clos attendent leur approbation, commencer par celle-ci.

## Date de paiement

L'art. L. 232-13 impose de payer les dividendes dans les neuf mois de la clôture. Son application à une distribution exceptionnelle de réserves est discutée. Fixer une date de paiement proche de la décision et signaler le point si le délai de neuf mois est dépassé.

## Contrôle final

- [ ] Derniers comptes approuvés, aucun exercice clos en attente
- [ ] Poste de réserve libre nommé, réserve légale exclue
- [ ] Calcul des deux limites montré et validé par l'expert-comptable
- [ ] Pertes et distributions depuis la clôture prises en compte
- [ ] Montant total égal au montant par action × nombre d'actions
- [ ] Trésorerie suffisante après paiement
- [ ] Inscription au registre prévue
