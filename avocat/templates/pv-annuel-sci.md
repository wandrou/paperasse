<!-- PROJET À COMPLÉTER ET À RELIRE.
     Prérequis : statuts à jour lus, comptes arrêtés, rapport du gérant rédigé, votes réels connus.
     Ne pas utiliser ce modèle si des parts sont démembrées ou indivises.
     Garder une seule variante quand plusieurs sont proposées, puis supprimer tous les commentaires. -->

# Décisions annuelles des associés

## Exercice clos le {{exercice.date_cloture}}

**{{company.name}}**
Société civile immobilière au capital de {{company.capital}} EUR
Siège social : {{company.address}}
SIREN {{company.siren}} — {{company.rcs}}

---

<!-- Variante A : assemblée -->
Le {{decision.date}} à {{decision.heure}}, les associés de la société {{company.name}} (la « Société ») se sont réunis en assemblée {{decision.lieu}}, sur convocation de la gérance envoyée le {{convocation.date}} par {{convocation.moyen}}. La réunion est présidée par {{seance.president}}, {{seance.qualite}}.

<!-- Variante B : acte unanime. Tous les associés doivent signer. Supprimer les tableaux de votes et
     remplacer « Résolution » par « Décision ». -->
Les soussignés, seuls associés de la société {{company.name}} (la « Société »), prennent à l'unanimité les décisions suivantes par le présent acte, conformément à l'article 1854 du code civil.

### Associés

| Associé | Parts | Voix | Présent, représenté ou absent |
|---------|------:|-----:|-------------------------------|
| {{associe_1.nom}} | {{associe_1.parts}} | {{associe_1.voix}} | {{associe_1.presence}} |
| {{associe_2.nom}} | {{associe_2.parts}} | {{associe_2.voix}} | {{associe_2.presence}} |
| **Total** | **{{total.parts}}** | **{{total.voix}}** | |

<!-- Société associée : ajouter « représentée par …, en qualité de … ». -->

### Documents soumis aux associés

- Rapport écrit de la gérance sur l'exercice
- Comptes de l'exercice
- Texte des résolutions
- {{documents.autres}}

Règle de décision : {{statuts.regle_majorite}} (article {{statuts.article_majorite}} des statuts à jour au {{statuts.date}}).

<!-- Statuts muets : « unanimité de tous les associés (article 1852 du code civil) ». -->

<!-- Assemblée -->
**Résumé des débats** : {{seance.debats}}

---

### Première résolution : compte rendu de gestion et comptes

Les associés ont pris connaissance du rapport écrit de la gérance. Ils approuvent les comptes de l'exercice clos le {{exercice.date_cloture}}, qui présentent un résultat de {{exercice.resultat}} EUR ({{exercice.nature_resultat}}).

| Pour | Contre | Abstention | Résultat |
|-----:|-------:|-----------:|----------|
| {{vote_1.pour}} | {{vote_1.contre}} | {{vote_1.abstention}} | {{vote_1.resultat}} |

### Deuxième résolution : affectation du résultat

| Origine | Montant |
|---------|--------:|
| Résultat de l'exercice | {{affectation.resultat}} EUR |
| Report à nouveau antérieur (négatif s'il est débiteur) | {{affectation.report_anterieur}} EUR |
| **Total à affecter** | **{{affectation.total}} EUR** |

| Affectation | Montant |
|-------------|--------:|
| Réserve prévue par les statuts ou décidée par les associés | {{affectation.reserve}} EUR |
| Distribution aux associés | {{affectation.distribution}} EUR |
| Report à nouveau | {{affectation.report_nouveau}} EUR |
| **Total affecté** | **{{affectation.total}} EUR** |

<!-- Perte : l'affecter au report à nouveau, sauf autre règle des statuts, et supprimer la distribution. -->

<!-- Option : distribution. Répartir selon les parts, sauf clause contraire des statuts. -->
La distribution est répartie ainsi et payée le {{distribution.date}} :

| Associé | Part | Montant |
|---------|-----:|--------:|
| {{associe_1.nom}} | {{associe_1.pourcentage}} % | {{associe_1.montant}} EUR |
| {{associe_2.nom}} | {{associe_2.pourcentage}} % | {{associe_2.montant}} EUR |

| Pour | Contre | Abstention | Résultat |
|-----:|-------:|-----------:|----------|
| {{vote_2.pour}} | {{vote_2.contre}} | {{vote_2.abstention}} | {{vote_2.resultat}} |

### Troisième résolution : conventions avec la gérance et les sociétés liées

<!-- Lister les conventions de l'exercice : compte courant du gérant, bail, prestation. Supprimer la
     résolution s'il n'y en a aucune, ou l'écrire. -->
Les associés prennent connaissance des conventions suivantes et les approuvent : {{conventions.liste}}.

| Pour | Contre | Abstention | Résultat |
|-----:|-------:|-----------:|----------|
| {{vote_3.pour}} | {{vote_3.contre}} | {{vote_3.abstention}} | {{vote_3.resultat}} |

---

Le présent document est inscrit au registre spécial des délibérations de la Société.

Fait à {{decision.ville}}, le {{decision.date}}

<!-- Assemblée : les gérants et, s'il y a lieu, le président de l'assemblée (décret n° 78-704, art. 44).
     Acte unanime : tous les associés. -->
{{signataire_1.nom}}, {{signataire_1.qualite}}

*Signature :*

{{signataire_2.nom}}, {{signataire_2.qualite}}

*Signature :*
