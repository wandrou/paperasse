<!-- PROJET À COMPLÉTER ET À RELIRE.
     Rapport écrit prévu par l'article 1856 du code civil. N'écrire que des faits et des chiffres
     fournis par le gérant ou la comptabilité. Supprimer les commentaires et les lignes sans objet. -->

# Rapport de la gérance

## Exercice clos le {{exercice.date_cloture}}

**{{company.name}}**
Société civile immobilière au capital de {{company.capital}} EUR
Siège social : {{company.address}}
SIREN {{company.siren}} — {{company.rcs}}

---

### Activité de l'exercice

| Bien | Situation | Loyers de l'exercice |
|------|-----------|---------------------:|
| {{bien_1.adresse}} | {{bien_1.situation}} | {{bien_1.loyers}} EUR |

Faits marquants (entrées et sorties de locataires, impayés, travaux, acquisitions, cessions) : {{activite.faits}}

### Résultat

| | Exercice | Exercice précédent |
|---|---:|---:|
| Loyers et autres produits | {{resultat.produits}} EUR | {{precedent.produits}} EUR |
| Charges, hors intérêts et amortissements | {{resultat.charges}} EUR | {{precedent.charges}} EUR |
| Intérêts d'emprunt | {{resultat.interets}} EUR | {{precedent.interets}} EUR |
| Amortissements, s'ils sont comptabilisés | {{resultat.amortissements}} EUR | {{precedent.amortissements}} EUR |
| Impôt sur les sociétés, si la SCI y est soumise | {{resultat.is}} EUR | {{precedent.is}} EUR |
| **Bénéfice ou perte** | **{{resultat.net}} EUR** | **{{precedent.net}} EUR** |

### Financement et trésorerie

- Trésorerie à la clôture : {{tresorerie.montant}} EUR
- Capital restant dû sur les emprunts : {{emprunts.restant_du}} EUR
- Comptes courants d'associés : {{comptes_courants.detail}}

### Conventions avec la gérance et les sociétés liées

{{conventions.detail}}

### Prévisions

Bénéfices ou pertes prévisibles, travaux et échéances à venir : {{previsions.detail}}

### Proposition d'affectation du résultat

{{affectation.proposition}}

---

Fait à {{rapport.ville}}, le {{rapport.date}}

**La gérance**
{{gerant.nom}}

*Signature :*
