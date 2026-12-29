<!-- PROJET À COMPLÉTER ET À RELIRE.
     Prérequis : contrôle vérifié pour chaque société, statuts lus, taux validé par l'expert-comptable.
     Aucune personne physique ne peut être partie. Ne pas utiliser si une société est en difficulté.
     Garder une seule variante quand plusieurs sont proposées, puis supprimer tous les commentaires. -->

# Convention de trésorerie intragroupe

## Entre

**{{centralisatrice.nom}}**, {{centralisatrice.forme}} au capital de {{centralisatrice.capital}} EUR, dont le siège social est situé {{centralisatrice.adresse}}, SIREN {{centralisatrice.siren}}, {{centralisatrice.rcs}}, représentée par {{centralisatrice.representant}}, en qualité de {{centralisatrice.qualite}} (la « Société centralisatrice »),

## Et

<!-- Répéter ce bloc pour chaque société -->
**{{societe_1.nom}}**, {{societe_1.forme}} au capital de {{societe_1.capital}} EUR, dont le siège social est situé {{societe_1.adresse}}, SIREN {{societe_1.siren}}, {{societe_1.rcs}}, représentée par {{societe_1.representant}}, en qualité de {{societe_1.qualite}},

ensemble les « Sociétés ».

---

### Article 1 : Liens entre les Sociétés

| Société | Détenue par | Pourcentage |
|---------|-------------|------------:|
| {{societe_1.nom}} | {{societe_1.associe}} | {{societe_1.pourcentage}} % |

Ces liens de capital confèrent à {{controle.societe}} un pouvoir de contrôle effectif sur les autres Sociétés, au sens de l'article L. 511-7 du code monétaire et financier.

### Article 2 : Objet et intérêt commun

La convention fixe les conditions dans lesquelles les Sociétés peuvent s'avancer des fonds, par l'intermédiaire de la Société centralisatrice ou directement.

Elle répond à l'intérêt commun suivant : {{interet.commun}}. Chaque Société y trouve l'avantage suivant : {{interet.par_societe}}.

### Article 3 : Avances

Aucune Société n'est tenue d'accorder une avance. Chaque avance fait l'objet d'une demande écrite qui indique son montant, son motif et sa durée prévue.

Une Société n'avance que des sommes dont elle n'a pas besoin pour payer ses propres dettes à leur échéance. Le total des sommes qu'elle avance ne dépasse pas :

| Société | Plafond des sommes prêtées | Plafond des sommes empruntées |
|---------|---------------------------:|------------------------------:|
| {{centralisatrice.nom}} | {{centralisatrice.plafond_prets}} EUR | {{centralisatrice.plafond_emprunts}} EUR |
| {{societe_1.nom}} | {{societe_1.plafond_prets}} EUR | {{societe_1.plafond_emprunts}} EUR |

Les fonds sont utilisés pour les seuls besoins de la Société qui les reçoit. Ils ne peuvent pas être remis, directement ou indirectement, à un dirigeant ou à un associé personne physique.

### Article 4 : Comptes et relevés

Chaque Société inscrit les avances et les remboursements dans un compte ouvert au nom de l'autre. La Société centralisatrice adresse un relevé {{releve.periodicite}}. Les soldes sont confirmés par écrit à chaque clôture.

### Article 5 : Intérêts

Les avances produisent intérêt au taux annuel de {{interets.taux}}, calculé sur le solde quotidien et une année de 365 jours, payable {{interets.echeance}}. Le même taux s'applique à toutes les Sociétés.

<!-- Taux variable : préciser l'indice, la marge, la date de révision et la source publique. -->

### Article 6 : Remboursement

Chaque Société prêteuse peut demander le remboursement de tout ou partie de son avance avec un préavis écrit de {{remboursement.preavis}}. L'emprunteuse peut rembourser à tout moment, sans pénalité.

### Article 7 : Autonomie et absence de solidarité

Chaque Société reste indépendante, dirigée dans son propre intérêt et seule tenue de ses dettes. La convention ne crée ni solidarité, ni garantie, ni transfert de dette entre les Sociétés.

### Article 8 : Suspension et sortie

Une Société cesse immédiatement de recevoir ou d'accorder de nouvelles avances :

- si elle n'est plus soumise au contrôle décrit à l'article 1 ;
- si elle ne peut plus faire face à ses dettes avec son actif disponible.

Elle en informe les autres sans délai. En cas de perte du contrôle, les soldes sont remboursés dans un délai de {{sortie.delai}}, sous réserve des règles applicables si une procédure collective est ouverte.

### Article 9 : Durée

La convention prend effet le {{convention.date_effet}} pour une durée de {{convention.duree}}. Chaque Société peut y mettre fin pour ce qui la concerne avec un préavis écrit de {{convention.preavis}}. Toute modification fait l'objet d'un écrit signé par toutes les Sociétés.

### Article 10 : Approbations

<!-- N'écrire que des approbations réellement obtenues. Une ligne par société. -->

| Société | Approbation ou mention | Date |
|---------|------------------------|------|
| {{centralisatrice.nom}} | {{centralisatrice.approbation}} | {{centralisatrice.date_approbation}} |
| {{societe_1.nom}} | {{societe_1.approbation}} | {{societe_1.date_approbation}} |

<!-- Option : avances déjà en cours, justifiées par la comptabilité. Ne pas antidater la convention. -->
### Article 11 : Avances en cours

Les soldes existants au {{soldes.date}}, listés en annexe, sont soumis à la convention à compter de sa date d'effet.

---

Fait à {{convention.ville}}, le {{convention.date}}, en {{convention.exemplaires}} exemplaires

<!-- Une signature par société, même si le signataire est la même personne. -->
**{{centralisatrice.nom}}**
{{centralisatrice.representant}}, {{centralisatrice.qualite}}

*Signature :*

**{{societe_1.nom}}**
{{societe_1.representant}}, {{societe_1.qualite}}

*Signature :*
