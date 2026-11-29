# owasp-top10-audit

Skill Claude d'audit de sécurité selon le **Top 10 OWASP 2025**.

Il analyse le **code source**, les **fichiers de configuration** (Dockerfile, `.env`, config du framework…), les **dépendances** (`package.json`, `requirements.txt`, `composer.json`…) et le **pipeline CI/CD**, puis rend un rapport avec :

- un tableau des dix catégories A01 à A10 (problème / à confirmer / rien trouvé / non vérifiable) ;
- chaque faille avec son fichier et sa ligne, sa gravité et un correctif en code ;
- 3 à 5 questions de conception (A06) ;
- les prochaines étapes par ordre de priorité.

Le skill propose des correctifs sans modifier le code, sauf demande explicite. Avant chaque audit, il vérifie qu'aucune édition plus récente du Top 10 n'est sortie.

## Installation

### Claude Code

```
/plugin marketplace add labibi/owasp-top10-audit
/plugin install owasp-top10-audit@labibi-owasp
```

Le dépôt est privé : la personne qui installe doit avoir accès au dépôt sur GitHub.

### Claude (application web ou de bureau)

1. Téléchargez `plugins/owasp-top10-audit/skills/owasp-top10-audit/` et compressez ce dossier en `.zip` (le dossier `owasp-top10-audit` doit être à la racine du zip).
2. Dans Claude, ouvrez **Customize > Skills** (ou **Plugins**), cliquez sur **+**, puis **Create skill > Upload a skill**, et choisissez le zip.

## Utilisation

Demandez simplement un audit, avec le code collé, joint ou accessible :

- « Vérifie ce projet par rapport au Top 10 OWASP. »
- « Fais une revue de sécurité de mon API avant la mise en prod. »

Ou forcez le skill avec `/owasp-top10-audit`.

## Limites

Ce skill complète un outil d'analyse statique automatique (comme SonarQube) et un test d'intrusion, il ne les remplace pas. « Rien trouvé » ne veut pas dire « sécurisé ».

## Licence

MIT
