---
name: owasp-top10-audit
description: Audit de sécurité d'un projet selon le Top 10 OWASP 2025 — code source, fichiers de configuration, dépendances et pipeline CI/CD — avec un rapport par catégorie (A01 à A10), la gravité, l'emplacement exact et un correctif proposé. Utiliser ce skill dès que l'utilisateur demande de vérifier, auditer, relire ou scanner la sécurité d'une application, d'un dépôt, d'une API ou d'un extrait de code, qu'il mentionne OWASP, « Top 10 », des failles, des vulnérabilités, l'injection SQL, XSS, SSRF, le contrôle d'accès, des secrets dans le code, des dépendances vulnérables ou une revue de sécurité avant mise en production, même s'il ne cite pas OWASP explicitement.
---

# Audit Top 10 OWASP 2025

Ce skill sert à vérifier un projet réel face aux dix catégories du Top 10 OWASP 2025. Il ne regarde pas seulement le code : dans l'édition 2025, la mauvaise configuration (A02) et la chaîne d'approvisionnement logicielle (A03) sont aux 2e et 3e places, et ces risques se trouvent surtout dans les fichiers de config, les manifestes de dépendances et le pipeline de build. Un audit qui ne lit que le code passe à côté de deux des trois premiers risques.

Le résultat attendu est un rapport que l'utilisateur peut lire et utiliser tout de suite : un tableau des dix catégories, puis chaque problème avec sa preuve, sa gravité et un correctif concret. Le skill **propose** des correctifs mais **ne modifie pas** le code, sauf si l'utilisateur le demande explicitement.

Rédige le rapport dans la langue de l'utilisateur.

## Les dix catégories (édition 2025)

| Code | Catégorie | Changement par rapport à 2021 |
|---|---|---|
| A01 | Broken Access Control (contrôle d'accès défaillant) | Reste n°1 ; inclut désormais le SSRF |
| A02 | Security Misconfiguration (mauvaise configuration) | Monte de la 5e à la 2e place |
| A03 | Software Supply Chain Failures (chaîne d'approvisionnement) | Nouvelle ; élargit « composants vulnérables et obsolètes » aux dépendances, au build et à la distribution |
| A04 | Cryptographic Failures (défaillances cryptographiques) | Descend de la 2e à la 4e place |
| A05 | Injection | Descend de la 3e à la 5e place ; inclut le XSS |
| A06 | Insecure Design (conception non sécurisée) | Descend de la 4e à la 6e place |
| A07 | Authentication Failures (défaillances d'authentification) | Renommée |
| A08 | Software or Data Integrity Failures (intégrité des logiciels et des données) | Inchangée ; intégrité des artefacts et frontières de confiance |
| A09 | Security Logging & Alerting Failures (journalisation et alertes) | Renommée pour insister sur l'alerte |
| A10 | Mishandling of Exceptional Conditions (mauvaise gestion des conditions exceptionnelles) | Nouvelle : erreurs mal gérées, erreurs de logique, « fail open » |

## Déroulé

### 0. Vérifier que l'édition est toujours la plus récente

Ce skill a été écrit pour l'édition 2025. OWASP publie une nouvelle édition environ tous les quatre ans (2017, 2021, 2025…). Si un outil de recherche web est disponible, fais une recherche rapide (« OWASP Top 10 latest edition ») avant l'audit :

- S'il n'existe rien de plus récent que 2025, continue normalement.
- Si une édition plus récente existe, dis-le à l'utilisateur en une ligne en haut du rapport, récupère la nouvelle liste sur le site officiel d'OWASP et classe les problèmes selon cette nouvelle liste. Les points de contrôle ci-dessous restent valables : la plupart des risques se retrouvent d'une édition à l'autre, sous un autre numéro ou un autre nom. Signale aussi que le skill mérite d'être mis à jour.
- Sans recherche web, utilise l'édition 2025 et indique dans le périmètre que le rapport suit l'édition 2025.

### 1. Délimiter le périmètre

Commence par un inventaire rapide, pour savoir quoi lire et ne rien oublier :

- **Langages et frameworks** (Express, Next.js, Django, Flask, FastAPI, Laravel, Symfony, Spring, Rails, ASP.NET…). Le framework compte : beaucoup de protections (échappement des templates, CSRF, requêtes paramétrées de l'ORM) existent par défaut, et une faille vient souvent du fait qu'on les contourne.
- **Points d'entrée** : routes, contrôleurs, endpoints d'API, résolveurs GraphQL, jobs, webhooks, CLI.
- **Configuration** : `.env*`, `settings.py`, `config/*.yml|json`, `application.properties`, `appsettings.json`, `nginx.conf`, `Dockerfile`, `docker-compose.yml`, manifestes Kubernetes, Terraform, `next.config.js`, `vercel.json`.
- **Dépendances** : `package.json` + lockfile, `requirements*.txt` / `pyproject.toml` / `poetry.lock`, `composer.json` / `.lock`, `pom.xml` / `build.gradle`, `Gemfile.lock`, `go.mod`, `Cargo.toml`, `.npmrc` / `pip.conf`.
- **CI/CD** : `.github/workflows/*`, `.gitlab-ci.yml`, `Jenkinsfile`, scripts de déploiement.

Si l'utilisateur n'a donné qu'un extrait de code, audite ce qu'il y a et indique clairement dans le rapport les catégories qui n'ont pas pu être vérifiées faute de config ou de manifestes. C'est plus honnête qu'un « OK » trompeur.

Sur un gros dépôt, priorise : authentification, autorisation, endpoints qui touchent des données sensibles, téléversement de fichiers, paiement, administration. Dis ce que tu as laissé de côté.

### 2. Vérifier chaque catégorie

Pour chaque catégorie, cherche activement avec les points ci-dessous (grep, lecture des fichiers clés). Les listes ne sont pas exhaustives : ce sont des pistes de départ pour orienter la lecture.

**A01 — Contrôle d'accès (+ SSRF)**
- Routes ou endpoints sensibles sans middleware ou décorateur d'authentification ou de rôle ; une route admin protégée côté interface seulement.
- IDOR : un objet chargé par un identifiant venu de la requête (`req.params.id`, `request.GET['id']`) sans vérifier qu'il appartient à l'utilisateur connecté.
- Rôle ou droits lus depuis un champ contrôlé par le client (body, cookie non signé, en-tête, champ caché).
- Mass assignment : `Model.update(req.body)`, `**request.data`, `$request->all()` sans liste blanche des champs.
- Parcours de chemin : chemin de fichier construit avec une entrée utilisateur sans normalisation ni vérification du dossier racine.
- CORS : `Access-Control-Allow-Origin: *` avec des cookies ou des identifiants, ou origine reflétée sans liste blanche.
- SSRF : requête HTTP vers une URL fournie par l'utilisateur (`fetch(url)`, `requests.get(url)`, `file_get_contents($url)`) sans liste blanche ni blocage des adresses internes (169.254.169.254, localhost, réseaux privés).
- Absence de protection CSRF sur les actions qui modifient des données, quand l'authentification passe par des cookies.

**A02 — Mauvaise configuration**
- Mode debug en production : `DEBUG = True`, `app.run(debug=True)`, `APP_DEBUG=true`, traces d'erreur détaillées renvoyées au client.
- Secrets par défaut ou d'exemple : `SECRET_KEY = 'changeme'`, mots de passe admin par défaut, `.env` versionné.
- En-têtes de sécurité absents (pas de Helmet ou équivalent) : CSP, HSTS, `X-Content-Type-Options`, `frame-ancestors` / `X-Frame-Options`.
- Cookies de session sans `Secure`, `HttpOnly` ou `SameSite`.
- `ALLOWED_HOSTS = ['*']`, liste de répertoires activée, console d'admin ou Swagger exposés sans protection.
- Conteneurs : exécution en root, image `:latest`, ports de base de données publiés sur `0.0.0.0`, secrets en `ENV` ou en `ARG` dans le Dockerfile.
- Cloud et IaC : bucket public, groupe de sécurité ouvert à `0.0.0.0/0` sur des ports d'administration.
- XML : parseurs avec entités externes activées (XXE).

**A03 — Chaîne d'approvisionnement**
- Pas de lockfile, ou lockfile non versionné ; versions non épinglées (`*`, `latest`, plages très larges) pour des paquets critiques.
- Versions connues comme vulnérables ou abandonnées. Si un outil est disponible et que le réseau le permet, lance-le : `npm audit --json`, `pip-audit`, `composer audit`, `osv-scanner`, `mvn dependency-check`. Sinon, signale ce que tu sais d'une version précise, en précisant que c'est d'après tes connaissances et que la base de vulnérabilités doit être consultée pour confirmer. N'invente jamais un numéro de CVE.
- Noms de paquets suspects (typosquatting, faute de frappe sur un paquet populaire), dépendances installées depuis une URL Git ou un tarball, registre non officiel dans `.npmrc` / `pip.conf`, `--extra-index-url` (risque de confusion de dépendances).
- Scripts `postinstall` / `preinstall` inattendus.
- CI : actions tierces référencées par une branche ou un tag mobile au lieu d'un SHA, `curl … | sh` dans le build, permissions du `GITHUB_TOKEN` trop larges, `pull_request_target` qui exécute le code d'une PR.

**A04 — Cryptographie**
- Mots de passe hachés avec MD5, SHA-1 ou SHA-256 sans sel ni étirement, au lieu de bcrypt, scrypt ou Argon2 ; mots de passe stockés en clair ou chiffrés de façon réversible.
- Algorithmes faibles : DES, RC4, AES en mode ECB, IV fixe ou réutilisé, clés codées en dur.
- Aléatoire non cryptographique pour des jetons : `Math.random()`, `random.random()`, `rand()`.
- TLS désactivé ou non vérifié : `verify=False`, `rejectUnauthorized: false`, `NODE_TLS_REJECT_UNAUTHORIZED=0`, HTTP en clair pour des données sensibles.
- Secrets dans le code : clés d'API, jetons, clés privées. Dans le rapport, masque la valeur (`sk_live_****abcd`) et recommande de la révoquer, pas seulement de la retirer du code, puisqu'elle reste dans l'historique Git.

**A05 — Injection (y compris XSS)**
- SQL ou NoSQL construit par concaténation ou interpolation : `"SELECT … " + id`, f-strings, `${}` dans `query()`, `raw()` / `extra()` de l'ORM, `$where` MongoDB ou objet de requête venant directement du body.
- Commandes système : `exec`, `child_process.exec`, `os.system`, `subprocess(..., shell=True)`, `shell_exec`, `Runtime.exec` avec une entrée utilisateur.
- XSS : `innerHTML`, `dangerouslySetInnerHTML`, `v-html`, `|safe`, `{!! !!}`, `mark_safe`, échappement des templates désactivé, réponse HTML construite par concaténation.
- `eval`, `new Function`, désérialisation non sûre (`pickle.loads`, `yaml.load` sans SafeLoader, `unserialize`, `ObjectInputStream`) sur des données externes.
- Injection de template côté serveur (SSTI), LDAP, XPath, en-têtes HTTP (CRLF).
- Application avec un LLM : prompt construit avec des données non fiables et sortie du modèle exécutée ou rendue sans contrôle (injection de prompt).

**A06 — Conception non sécurisée**
Ce type de risque se voit rarement ligne par ligne. Regarde la logique métier :
- Pas de limitation de débit (rate limiting) sur la connexion, la réinitialisation de mot de passe, l'envoi de SMS ou d'e-mails, les endpoints coûteux.
- Flux métier contournables : paiement validé côté client, prix ou quantité envoyés par le client et acceptés tels quels, étapes sautables, quantités négatives.
- Questions secrètes comme moyen de récupération, absence de séparation entre locataires dans une appli multi-clients.
- Puis pose à l'utilisateur au maximum 3 à 5 questions de conception ciblées sur ce que le code ne montre pas (voir l'étape 4).

**A07 — Authentification**
- Pas de limite ni de blocage après plusieurs échecs de connexion ; pas de MFA possible pour les comptes admin.
- Politique de mot de passe absente ; messages qui révèlent si un compte existe.
- Sessions : identifiant non régénéré après connexion, pas d'expiration, déconnexion qui n'invalide pas la session côté serveur.
- JWT : `alg: none` accepté, secret faible ou codé en dur, signature non vérifiée (`jwt.decode` sans vérification), pas d'expiration, jeton stocké dans `localStorage` alors que l'appli a du XSS.
- Jetons de réinitialisation prévisibles, sans expiration ou réutilisables ; comparaison de secrets non constante dans le temps.

**A08 — Intégrité des logiciels et des données**
- Scripts chargés depuis un CDN sans attribut `integrity` (SRI).
- Mises à jour, plugins ou artefacts téléchargés et exécutés sans vérification de signature ou de somme de contrôle.
- Webhooks acceptés sans vérifier leur signature (Stripe, GitHub…).
- Données sérialisées, cookies ou jetons fiables seulement parce qu'ils viennent du client, sans signature ou MAC.
- Pipeline : artefact construit dans un job et déployé depuis un autre sans contrôle d'intégrité ; cache de build partagé entre branches non fiables.

**A09 — Journalisation et alertes**
- Événements de sécurité non journalisés : échecs de connexion, refus d'accès, changements de droits, actions admin.
- Données sensibles dans les logs : mots de passe, jetons, numéros de carte, corps complets de requêtes.
- Injection dans les logs : entrée utilisateur écrite telle quelle (retours à la ligne).
- Pas d'alerte ni de supervision prévue (aucun envoi vers un outil d'alerte, erreurs simplement avalées). Si la config de supervision n'est pas dans le dépôt, classe la catégorie comme « à confirmer » plutôt que comme un problème.

**A10 — Mauvaise gestion des conditions exceptionnelles**
- « Fail open » : un `try/catch` qui, en cas d'erreur, laisse passer la requête (`catch { return true }`, `except: pass` dans une vérification d'autorisation, valeur par défaut permissive si un service de droits ne répond pas).
- Exceptions avalées en silence (`catch {}`, `except: pass`) dans des chemins sensibles.
- Messages d'erreur ou stack traces renvoyés au client.
- Ressources non libérées en cas d'erreur (transactions non annulées, fichiers ou verrous non libérés), états partiels incohérents.
- Absence de limites : taille de requête ou de fichier, profondeur JSON, expressions régulières vulnérables au ReDoS, délais d'attente (timeouts) absents sur les appels externes.
- Promesses rejetées sans gestion, erreurs de logique sur les cas limites (valeurs nulles, négatives, vides, très grandes).

### 3. Confirmer chaque problème avant de le signaler

Un rapport plein de faux positifs fait perdre du temps et la confiance de l'équipe. Avant d'inscrire un problème :

- Remonte le flux : la donnée vient-elle vraiment de l'utilisateur ? Un middleware global, une validation en amont ou une protection par défaut du framework la neutralise-t-elle déjà ?
- Vérifie que le code est atteignable (pas du code mort, des tests ou un exemple de doc). Les fichiers de test et les fixtures peuvent contenir de faux secrets : signale-les seulement s'ils ressemblent à de vrais identifiants.
- Si tu n'es pas sûr, garde le problème mais classe-le « À confirmer » et explique ce qu'il faudrait vérifier.

Décris l'impact en une phrase (ce qu'un attaquant pourrait obtenir), sans écrire de charge d'exploitation prête à l'emploi : le but est de corriger, pas d'attaquer.

### 4. Questions de conception (A06)

Après l'analyse, ajoute une courte section avec 3 à 5 questions maximum, choisies en fonction de ce que tu as vu. Elles portent sur ce que le code ne peut pas montrer : modèle de menace, données sensibles traitées, séparation des clients, sauvegardes, supervision et alertes en production, gestion des secrets en production, processus de mise à jour des dépendances. Pas de questionnaire générique : chaque question doit être liée à ce projet.

### 5. Gravité

Utilise quatre niveaux et justifie-les en une phrase :

- **Critique** : exploitable à distance sans authentification, avec un impact grave (exécution de code, injection SQL sur un endpoint public, contournement de l'authentification, secret de production exposé).
- **Élevée** : exploitable avec un compte simple ou sous une condition fréquente (IDOR, XSS stocké, SSRF, hachage faible des mots de passe).
- **Moyenne** : demande une condition supplémentaire ou a un impact limité (en-têtes manquants, XSS réfléchi avec protections partielles, absence de limitation de débit).
- **Faible** : bonne pratique ou défense en profondeur (version divulguée, journalisation incomplète).

## Format du rapport

Utilise cette structure :

```markdown
# Audit Top 10 OWASP 2025 — <nom du projet>

**Périmètre :** <ce qui a été analysé : langages, dossiers, fichiers de config, manifestes, CI> 
**Hors périmètre / non vérifié :** <ce qui manquait ou a été laissé de côté>

## Synthèse

<2 à 4 phrases : niveau de risque global, les 2 ou 3 problèmes à traiter en premier.>

| Catégorie | Statut | Problèmes |
|---|---|---|
| A01 Contrôle d'accès | ❌ Problème | 2 (1 critique, 1 élevée) |
| A02 Mauvaise configuration | ⚠️ À confirmer | 1 |
| A03 Chaîne d'approvisionnement | ✅ Rien trouvé | 0 |
| … | | |
| A10 Conditions exceptionnelles | ➖ Non vérifiable | — |

Statuts : ❌ Problème confirmé · ⚠️ À confirmer · ✅ Rien trouvé dans le périmètre · ➖ Non vérifiable (fichiers absents)

## Problèmes détaillés

<Classés du plus grave au moins grave.>

### [A05-1] Injection SQL dans la recherche de produits — Critique

- **Emplacement :** `src/routes/products.js:42`
- **Preuve :**
  ```js
  db.query(`SELECT * FROM products WHERE name LIKE '%${req.query.q}%'`)
  ```
- **Impact :** n'importe quel visiteur peut lire ou modifier la base de données.
- **Correctif :**
  ```js
  db.query('SELECT * FROM products WHERE name LIKE ?', [`%${req.query.q}%`])
  ```

## Questions de conception

1. …

## Prochaines étapes

<3 à 5 actions par ordre de priorité, et les outils à lancer pour aller plus loin (scanner de dépendances, DAST, test d'intrusion) si c'est pertinent.>
```

Quelques règles pour ce rapport :

- Les dix catégories figurent toujours dans le tableau, même vides, pour que le lecteur voie ce qui a été couvert.
- « Rien trouvé » ne veut pas dire « sécurisé » : rappelle-le en une ligne dans la synthèse si la plupart des statuts sont ✅.
- Le correctif est du vrai code adapté au projet, dans son langage et avec son framework, pas un conseil générique.
- Un même problème présent à plusieurs endroits fait l'objet d'une seule entrée, avec la liste des emplacements.
- Si l'utilisateur demande ensuite d'appliquer les correctifs, applique-les un par un et résume ce qui a changé.
