---
name: signature-decision-copier-coller
description: Propose des décisions numérotées avec un bloc de signature à copier-coller, et tient le journal des décisions quand un décideur humain colle ce bloc pour entériner.
---

# Signature de décision par copier-coller

L'IA propose, l'humain signe. Une décision préparée par Claude n'est entérinée que lorsque le décideur colle dans la conversation un bloc de signature complété. Aucun autre outil n'est nécessaire.

## Quand l'utiliser

- Quand tu rédiges un compte rendu, une note ou une analyse qui débouche sur des décisions à prendre par un humain.
- Quand l'utilisateur colle un message qui commence par « Entérine la décision ».
- Quand l'utilisateur demande le journal des décisions ou le résumé mensuel.

## 1. Proposer des décisions

Termine le document par une section « Décisions proposées ». Numérote chaque décision D1, D2, D3… dans l'ordre du document. Pour chacune :

1. Énonce la proposition en une ou deux phrases, au conditionnel ou sous forme de « Proposition : … ».
2. Donne sa justification en une phrase.
3. Ajoute, dans un bloc de code prêt à copier, le bloc de signature :

```
Entérine la décision D<n> du compte rendu du <JJ/MM/AAAA>.
Validée par : [nom], le [date], via [canal].
Amendements : [aucun / texte].
Mets à jour le compte rendu et journal-des-decisions.md.
```

Remplis toi-même le numéro et la date du compte rendu. Laisse entre crochets le nom, la date de validation, le canal et les amendements : c'est au décideur de les compléter.

## 2. Ne jamais entériner sans bloc

- Une décision reste « proposée » tant que le bloc complété n'a pas été collé.
- « ok », « d'accord », un pouce ou un silence ne valent pas signature. Dans ce cas, rappelle le bloc à coller.
- Si un champ reste entre crochets (nom, date ou canal), n'enregistre rien et demande le champ manquant.
- Si le numéro de décision ou la date du compte rendu ne correspond à aucune proposition connue, signale-le et n'enregistre rien.

## 3. Enregistrer une signature

Quand un bloc complet est collé :

1. Dans le compte rendu, marque la décision « Entérinée le <date> par <nom>, via <canal> ». Si des amendements sont donnés, reporte-les sous la proposition d'origine sans effacer celle-ci.
2. Ajoute une ligne à `journal-des-decisions.md` (crée-le s'il n'existe pas). Le journal est cumulatif : on n'y modifie ni ne supprime jamais une ligne. Une correction se fait par une nouvelle décision qui cite l'ancienne.

```
| N° | Compte rendu du | Décision | Validée par | Le | Via | Amendements | Enregistrée le |
| --- | --- | --- | --- | --- | --- | --- | --- |
```

3. Confirme en une phrase ce qui a été enregistré, en citant le numéro de décision.

## 4. Résumé mensuel

Sur demande, produis `resume-situation-mensuel.html` à partir du journal : les décisions entérinées du mois, groupées par thème, avec signataire et date, puis les décisions encore proposées et non signées. Ce résumé est le format de référence pour le directeur financier ou le comité ; les documents d'analyse détaillés restent à part.

## Licence et crédit

Méthode issue d'un actif inopiné relevant du domaine public (convention SOVIA), non brevetée. Ce skill est publié sous licence MIT : Copyright (c) 2026 Pierre Gradit. Voir le fichier LICENSE.
