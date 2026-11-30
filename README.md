# Qualité des données CRM : dédoublonnage et fiche client unique

Dans un CRM, un même client finit souvent enregistré plusieurs fois : faute de frappe, adresse abrégée, chiffres inversés dans une date. Le nombre de clients est alors surestimé, un client reçoit plusieurs fois la même campagne, et la segmentation est faussée.

La question : **combien de doublons la règle habituelle d'un CRM laisse-t-elle passer, et peut-on faire mieux ?**

## Résultats

| Constat | Chiffre |
| --- | --- |
| Fiches avec au moins un champ vide ou invalide | 20 % |
| Doublons trouvés par la règle exacte (même prénom, nom et date de naissance) | 31 % |
| Doublons trouvés par la comparaison approximative et la régression logistique | 99 % |
| Précision (doublons signalés qui en sont vraiment) | 99,7 % |
| Clients après dédoublonnage | 2 001 pour 2 000 clients réels |
| Surestimation du nombre de clients avant nettoyage | + 150 % |
| Un même client présent jusqu'à | 10 fois |

![Méthodes](figures/02_methodes.png)

La règle exacte ne se trompe jamais, mais elle rate 7 doublons sur 10. En comparant chaque champ de façon approximative, puis en laissant un modèle apprendre le poids de chaque champ, on retrouve presque tous les doublons sans fusionner deux clients différents.

![Impact](figures/03_impact.png)

## Démarche

1. **Contrôle qualité** de chaque fiche : champs obligatoires vides, région inconnue, date de naissance impossible. Un score de qualité par fiche.
2. **Standardisation** : minuscules, ponctuation, abréviations d'adresse (« st » devient « street »).
3. **Blocage** : on ne compare que les fiches qui partagent un code postal, une date de naissance, un nom ou un prénom (114 206 paires au lieu de 12,5 millions, 99,2 % des vrais doublons conservés).
4. **Comparaison champ par champ** : Jaro-Winkler pour les noms et les villes, Damerau-Levenshtein pour les dates et codes postaux (repère deux chiffres inversés), ressemblance de mots triés pour l'adresse (RapidFuzz).
5. **Trois méthodes comparées** sur des clients jamais vus par le modèle : règle exacte, score moyen, régression logistique.
6. **Fiche maîtresse** (golden record, principe du Master Data Management) : les doublons sont regroupés, puis chaque champ garde la valeur la plus fréquente du groupe.
7. **Import Salesforce** : fiches maîtresses exportées avec les champs standard de l'objet Contact (FirstName, LastName, MailingStreet…) et importées dans Salesforce.

![Défauts](figures/01_defauts.png)

## Import dans Salesforce

Les 2 001 fiches maîtresses ont été importées dans une organisation Salesforce (Developer Edition) avec l'assistant d'importation de données : objet Contact, champs standard, et pour chaque contact une description qui indique combien de fiches ont été fusionnées. Fichier importé : [`export/contacts_salesforce_import.csv`](export/contacts_salesforce_import.csv).

![Contacts dans Salesforce](figures/04_salesforce_contacts.png)

Un cas instructif : les deux « Aaliyah Huddy » visibles dans la liste sont en réalité la même cliente. L'une des fiches cumule trois erreurs (numéro de rue, ville mal saisie, date de naissance fausse) : le modèle ne l'a pas fusionnée, et la règle de doublons standard de Salesforce non plus (« aucun doublon trouvé »). C'est le genre de paire incertaine qui doit passer par une vérification manuelle.

## Limites

- Les données sont synthétiques : plus régulières qu'une vraie base. Sur des données réelles, le rappel serait plus bas ; la démarche permet justement de le mesurer sur un échantillon vérifié à la main.
- FEBRL ne contient ni téléphone ni e-mail, deux champs très utiles pour repérer les doublons dans un vrai CRM.
- En production, les paires incertaines iraient dans une file de vérification manuelle plutôt qu'à une fusion automatique.

## Lancer le notebook

```bash
pip install -r requirements.txt
jupyter notebook qualite_crm.ipynb
```

## Source des données

FEBRL 3 (Freely Extensible Biomedical Record Linkage), Christen, P., jeu de 5 000 fiches synthétiques dont 2 000 originales et 3 000 doublons, distribué avec la bibliothèque Python `recordlinkage`.

---
Sara Oulcaid · ESITH, Génie Industriel, Business & Data Management · 2026
