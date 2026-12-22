# Décision d'Approbation des Comptes Annuels

**{{company.name}}**
{{company.legal_form}} au capital de {{company.capital}} EUR
Siège social : {{company.address}}
SIREN {{company.siren}} — {{company.rcs}}

---

<!-- Ce template s'adapte à la forme juridique :
     - SASU / EURL : décision de l'associé unique
     - SAS / SARL / SA : PV d'Assemblée Générale Ordinaire
     Adapter le titre et les formulations selon company.legal_form.

     Le président ou le gérant arrête les comptes. L'associé unique ou les associés les
     approuvent et signent en cette qualité (art. L. 227-9 et L. 223-31 C. com.).
     company.json ne dit pas qui est l'associé : le demander, même s'il semble être le dirigeant.
     Garder une seule variante quand plusieurs sont proposées, puis supprimer les autres. -->

## {{company.legal_form == "SASU" ou "EURL" ? "Décision de l'associé unique" : "Procès-verbal de l'Assemblée Générale Ordinaire"}} en date du ../../....

<!-- Variante A : associé unique personne physique -->
{{associe.civilite}} {{associe.prenom}} {{associe.nom}}, demeurant {{associe.adresse}}, associé unique de la société {{company.name}}, a pris les décisions suivantes :

<!-- Variante B : associé unique personne morale -->
La société {{associe.denomination}}, SIREN {{associe.siren}}, dont le siège social est situé {{associe.adresse}}, représentée par {{associe.representant}}, en qualité de {{associe.representant_qualite}}, associé unique de la société {{company.name}}, a pris les décisions suivantes :

<!-- Variante C : plusieurs associés. Ce modèle ne contient ni convocation, ni feuille de présence,
     ni résultat des votes : les ajouter selon les statuts et la forme de la société. -->
Les associés de la société {{company.name}}, réunis en assemblée générale ordinaire, ont pris les décisions suivantes :

---

### Première décision : Approbation des comptes de l'exercice clos le {{company.fiscal_year.end_formatted}}

<!-- SA : remplacer par l'organe qui a arrêté les comptes (conseil d'administration ou directoire). -->
Les comptes annuels ont été arrêtés par {{company.president.civility}} {{company.president.first_name}} {{company.president.last_name}}, {{company.president.title}}.

Après avoir pris connaissance du rapport de gestion sur l'activité de la société au cours de l'exercice clos le {{company.fiscal_year.end_formatted}}, les comptes annuels de cet exercice sont approuvés tels qu'ils ont été présentés, à savoir :

- **Total du bilan** : .......... EUR
- **Résultat net de l'exercice** : .......... EUR (bénéfice / perte)

Quitus est donné au {{company.president.title}} de sa gestion pour ledit exercice.

---

### Deuxième décision : Affectation du résultat

<!-- Variante A : bénéfice. Si le total à affecter est négatif ou nul, le bénéfice est affecté en
     totalité au report à nouveau, sans réserve légale ni dividende. -->
La somme à affecter est la suivante :

| Origine | Montant |
|---|---:|
| Résultat de l'exercice | .......... EUR |
| Report à nouveau antérieur (négatif s'il est débiteur) | .......... EUR |
| **Total à affecter** | **.......... EUR** |

Elle est affectée de la manière suivante :

| Affectation | Montant |
|---|---:|
| Réserve légale | .......... EUR |
| Autres réserves | .......... EUR |
| Dividendes | .......... EUR |
| Report à nouveau | .......... EUR |
| **Total affecté** | **.......... EUR** |

> **Réserve légale** (art. L. 232-10 C. com.) : au moins 5 % du bénéfice diminué des pertes antérieures, jusqu'à ce que la réserve atteigne 10 % du capital social.

<!-- Variante B : perte -->
La perte de l'exercice, soit .......... EUR, est affectée en totalité au report à nouveau, dont le solde est porté à .......... EUR.

<!-- Option : dividendes. Vérifier avant de la garder :
     - après distribution, les capitaux propres restent au moins égaux au capital augmenté des
       réserves non distribuables (art. L. 232-11 C. com.) ;
     - le paiement a lieu dans les neuf mois de la clôture (art. L. 232-13 C. com.). -->
**Dividendes** : le dividende s'élève à .......... EUR par action ou part sociale. Il est mis en paiement le ../../...., sous déduction des prélèvements fiscaux et sociaux applicables.

**Dividendes des trois exercices précédents** (art. 243 bis CGI) :

<!-- À garder même sans dividende cette année. Supprimer les exercices antérieurs à la création. Si aucun dividende n'a été distribué, l'écrire. -->

| Exercice clos le | Dividendes distribués | Dont éligibles à l'abattement de 40 % |
|---|---:|---:|
| ../../.... | .......... EUR | .......... EUR |
| ../../.... | .......... EUR | .......... EUR |
| ../../.... | .......... EUR | .......... EUR |

---

### Troisième décision : Conventions réglementées

Il est pris acte des conventions visées à l'article L. 227-10 (SAS/SASU) ou L. 223-19 (SARL/EURL) du code de commerce conclues au cours de l'exercice écoulé :

<!-- Lister ici les conventions (compte courant 455, bail, etc.) -->
- Convention de compte courant d'associé : .......... EUR au 31/12

---

### Quatrième décision : Déclaration de confidentialité

Le {{company.president.title}} est autorisé à souscrire la déclaration de confidentialité prévue à l'article L. 232-25 du code de commerce, afin que le compte de résultat de l'exercice ne soit pas rendu public lors du dépôt au greffe.

> **Conditions** (art. L. 123-16 C. com.) : la société ne dépasse pas deux des trois seuils suivants : total bilan 7,5 M EUR, CA net 15 M EUR, 50 salariés.

---

### Cinquième décision : Pouvoirs

Tous pouvoirs sont conférés au porteur d'un original ou d'une copie des présentes pour accomplir toutes les formalités légales de publicité.

<!-- Associé unique : art. L. 227-9 (SASU) ou L. 223-31 (EURL) C. com. À supprimer s'il y a plusieurs associés. -->
La présente décision est répertoriée dans le registre des décisions de l'associé unique.

---

Fait à {{company.city}}, le ../../....

<!-- Associé unique : signer en cette qualité, même s'il est aussi le dirigeant.
     Plusieurs associés : remplacer par les signataires prévus par les statuts ou la loi. -->
**L'associé unique**
{{associe.signataire}}

*Signature :*
