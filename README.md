# owasp-top10-audit

Un skill pour agents de code qui audite la sécurité d'un projet selon le **Top 10 OWASP 2025**.

Il analyse le **code source**, les **fichiers de configuration** (Dockerfile, `.env`, config du framework…), les **dépendances** (`package.json`, `requirements.txt`, `composer.json`…) et le **pipeline CI/CD**, puis rend un rapport avec :

- un tableau des dix catégories A01 à A10 (problème / à confirmer / rien trouvé / non vérifiable) ;
- chaque faille avec son fichier et sa ligne, sa gravité et un correctif en code ;
- 3 à 5 questions de conception (A06) ;
- les prochaines étapes par ordre de priorité.

Le skill propose des correctifs sans modifier le code, sauf demande explicite. Avant chaque audit, il vérifie qu'aucune édition plus récente du Top 10 n'est sortie.

## Fichiers

| Fichier | Rôle |
|---|---|
| `skills/owasp-top10-audit/SKILL.md` | Le skill : les dix catégories 2025, le déroulé de l'audit, les points de contrôle par catégorie, l'échelle de gravité et le format du rapport |

## Installation

Avec le [Skills CLI](https://skills.sh), qui fonctionne avec la plupart des agents de code (Claude Code, Codex, Cursor, Cline, Amp…) :

```bash
npx skills add https://github.com/labibi/owasp-top10-audit \
  --skill owasp-top10-audit
```

Ajoutez `--global` pour l'installer au niveau de l'utilisateur plutôt que dans le projet courant :

```bash
npx skills add https://github.com/labibi/owasp-top10-audit \
  --skill owasp-top10-audit \
  --global
```

`npx skills --help` liste les autres options (choix des agents, mode non interactif, mise à jour, suppression).

Pour mettre à jour le skill plus tard :

```bash
npx skills update owasp-top10-audit
```

### Application Claude (web ou bureau)

Téléchargez le dossier `skills/owasp-top10-audit/`, compressez-le en `.zip` (le dossier `owasp-top10-audit` doit être à la racine du zip), puis importez-le dans **Customize > Skills > + > Upload a skill**.

## Utilisation

Lancez votre agent dans le projet à auditer (ou indiquez-lui le dossier), puis demandez simplement :

```
vérifie ce projet par rapport au top 10 OWASP
```

```
fais une revue de sécurité de mon API avant la mise en prod
```

```
security review of ./src, check config and dependencies too
```

Le skill se déclenche automatiquement quand la demande parle d'audit ou de revue de sécurité, de failles, de vulnérabilités ou d'OWASP. Le rapport est rédigé dans la langue de la demande.

## Prérequis

- Un agent de code qui peut lire les fichiers du projet.
- Facultatif : un accès web, pour vérifier qu'aucune édition plus récente du Top 10 n'est sortie, et des scanners de dépendances (`npm audit`, `pip-audit`, `composer audit`, `osv-scanner`) que le skill lance s'ils sont disponibles.

## Limites

Ce skill complète un outil d'analyse statique automatique (comme SonarQube) et un test d'intrusion, il ne les remplace pas. Il ne tourne que quand on le lui demande et ne bloque pas la CI. « Rien trouvé » ne veut pas dire « sécurisé ».

## Licence

MIT — voir [LICENSE](LICENSE).
