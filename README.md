# Signature de décision par copier-coller

**L'IA propose, l'humain signe.** Ce plugin apprend à Claude à terminer ses comptes rendus par des décisions numérotées (D1, D2, D3…), chacune suivie d'un bloc de signature prêt à copier. Une décision n'est entérinée que lorsque le décideur colle ce bloc, complété, dans la conversation :

```
Entérine la décision D3 du compte rendu du 18/12/2026.
Validée par : [nom], le [date], via [canal].
Amendements : [aucun / texte].
Mets à jour le compte rendu et journal-des-decisions.md.
```

Claude met alors à jour le compte rendu et ajoute une ligne au journal des décisions. Sur demande, il produit un résumé mensuel des décisions pour le directeur financier ou le comité.

## Pourquoi

- **Contrôle humain** : un « ok » ou un silence ne valent pas signature ; seul le bloc complété compte.
- **Traçabilité** : chaque décision a un numéro, un signataire, une date, un canal et ses amendements, dans un journal cumulatif.
- **Aucun outillage** : pas de logiciel, pas d'intégration ; un copier-coller suffit.

## Ce que fait le plugin

Le plugin contient un seul skill (`skills/signature-decision-copier-coller/SKILL.md`), composé uniquement d'instructions en texte. Il n'exécute aucun script, n'appelle aucun service externe et n'envoie aucune donnée hors de la conversation. Les seuls fichiers qu'il fait écrire à Claude sont `journal-des-decisions.md` et `resume-situation-mensuel.html`, dans l'espace de travail de l'utilisateur.

## Installation

Depuis le répertoire de plugins de Claude, ou dans Claude Code :

```
claude plugin marketplace add pgradit/signature-decision-copier-coller
claude plugin install signature-decision-copier-coller@pgradit-plugins
```

## In English

Claude proposes numbered decisions; a human decision-maker ratifies each one by pasting a standard signature block (name, date, channel, amendments). Claude then updates the meeting notes and an append-only decision log, and can produce a monthly summary for the CFO. No tooling required: copy-paste is the signature.

## Licence et crédit

Méthode issue d'un actif inopiné relevant du domaine public (convention SOVIA), non brevetée. Publié sous licence MIT, Copyright (c) 2026 Pierre Gradit. Voir [LICENSE](LICENSE).
