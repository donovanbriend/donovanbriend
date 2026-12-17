# Donovan Briend

**Développeur full-stack orienté front-end** à Bordeaux. Je conçois des interfaces web et mobile soignées et performantes, de la maquette à la mise en production.

📌 **Disponible en CDI front-end dès le 1er janvier 2027**, et en freelance.

[Portfolio](https://portfolio.miraki.fr) · [LinkedIn](https://www.linkedin.com/in/donovan-briend) · [donovanbriend@gmail.com](mailto:donovanbriend@gmail.com)

## Parcours

- **Développeur full-stack chez Dotsafe** (2023 – aujourd'hui) : stage, alternance puis CDD
  - Banque en ligne : applications front-end en Vue.js et Joomla, avec une couche BFF en PHP/Symfony, dans une équipe de plus de 6 développeurs
  - Application de secours citoyen : maintenance de l'application mobile et du back-office, qui mettent en relation des sauveteurs bénévoles et des victimes d'arrêt cardiaque
  - Évolutions et corrections en TMA sur les applications de 6 clients (tourisme, éducation, secteur public…)
- **Mastère expert en développement full-stack**, Ynov Campus Bordeaux (2024 – 2026, en alternance)
- **BUT Informatique**, IUT de Bordeaux (2021 – 2024)

## Projets phares

### Levain · [en ligne](https://levain.miraki.fr) · [code](https://github.com/donovanbriend/levain)

<img src="images/levain.png" alt="Levain : carnet de commandes, bons à souche rose rangés par heure de retrait, l'un marqué d'un tampon Retirée" width="720">

SaaS de précommandes pour boulangeries artisanales : commandes en ligne, au téléphone et au comptoir réunies dans un seul carnet, fournée du lendemain calculée, boutique en ligne par boulangerie. Démo avec une boulangerie fictive, régénérée chaque nuit.
**Stack :** React, TypeScript, NestJS, PostgreSQL (Row-Level Security), Docker · 20 tests sur Postgres en WebAssembly.

<details>
<summary><b>Le projet en 7 questions</b></summary>

- **Le besoin.** Mes parents sont boulangers-pâtissiers : je connais le carnet papier des fêtes et les quantités recomptées à la main la veille. Confrontée au terrain, l'idée ne répondait pas à une vraie douleur chez eux : Levain est donc un projet vitrine assumé, sans clients revendiqués.
- **Le périmètre.** Une V1 montrable en entier : inscription en libre-service avec données isolées par boulangerie, catalogue avec formats, boutique avec créneaux de retrait, carnet du jour, fournée imprimable. Acompte en ligne, SMS et abonnement repoussés à la V2.
- **Les priorités.** D'abord ce qui fait un SaaS (schéma multi-boulangeries sous RLS, authentification), puis le métier (créneaux avec capacité et délai, commandes en ligne et au téléphone, fournée), enfin la démonstration (boulangerie fictive qui suit la saison).
- **L'organisation.** Dépôt public avec ses règles écrites (CLAUDE.md), qui encadrent aussi le développement assisté par IA ; lancement sans Docker ni Postgres (`npm run dev`) ; script de déploiement qui refuse de partir hors de `main` ou si un test échoue.
- **Le contrôle qualité.** 20 tests d'API sur un vrai moteur PostgreSQL (PGlite), dont des tests qui interrogent la base sous le rôle applicatif pour prouver l'isolation ; parcours complets ; revue de chaque écran en capture, ordinateur et mobile.
- **Les difficultés.** Garder la boulangerie courante attachée à une seule requête malgré le pool de connexions (`set_config` local à la transaction) ; empêcher deux clients de prendre la dernière place d'un créneau (verrou de ligne sur un compteur) ; des pages blanches au premier lancement, causées par une directive CSP qui forçait le HTTPS.
- **Avec le recul.** Un vrai test au comptoir pendant les fêtes reste à faire ; un générateur de requêtes typées (Kysely) attraperait à la compilation des erreurs que seuls les tests voient ; la suite logique est l'acompte en ligne.

</details>

### recall.gg · [en ligne](https://recall.miraki.fr) · [code](https://github.com/donovanbriend/recallgg)

<img src="images/recall.png" alt="recall.gg : onglet Équipes, cartes d'équipes aux couleurs des logos" width="720">

Calendrier, résultats, classements et pronostics de l'esport League of Legends, pensé pour regarder en français. Appli installable, mode sans spoil, alertes push, modèle Elo maison.
**Stack :** Node.js, Express, JavaScript sans framework, PWA · 70 tests, scénarios navigateur, CI.

<details>
<summary><b>Le projet en 7 questions</b></summary>

- **Le besoin.** Avec des amis, on suit l'esport LoL et la même question revenait : qui joue, quand, et sur quelle chaîne en français ? Les calendriers existants mélangent toutes les ligues, sont lourds et ne répondent pas à la troisième question.
- **Le périmètre.** Volontairement resserré : LoL uniquement, données publiques (API lolesports, wiki Leaguepedia), aucun compte (préférences dans le navigateur), un onglet par question : À venir, Résultats, Classements, Équipes.
- **Les priorités.** D'abord le cœur (calendrier, streams en français, export .ics, appli installable), puis ce qui sert pendant un match (score en direct, compositions, drafts, classements), enfin ce qui fait revenir (pronostics entre amis, alertes, mode sans spoil). Critère : l'usage réel pendant la saison et les retours de mes amis.
- **L'organisation.** Une branche par sujet, une PR fusionnée en squash, un déploiement juste après chaque fusion : `main` = la production. Règles écrites (README, CONTRIBUTING, CLAUDE.md) qui encadrent aussi le développement assisté par IA.
- **Le contrôle qualité.** 70 tests qui lancent le vrai serveur sans réseau, 18 scénarios cliqués dans un navigateur, un parcours e2e en lecture seule sur la prod, une CI sur chaque PR, un script de déploiement qui refuse de partir si un test échoue ; en prod, healthcheck, page `/status` et alerte Discord.
- **Les difficultés.** L'API ne donne pas les streams des matchs à venir : le serveur les apprend pendant les directs. Les codes d'équipe se recoupent entre ligues : rapprochement par code et par nom. Leaguepedia limite les requêtes anonymes : file d'attente et cache disque. Le premier design a été rejeté : six styles comparés, puis fusion des deux préférés.
- **Avec le recul.** Tester automatiquement la traduction anglaise (quelques libellés sont restés en français), corriger l'icône iPhone jamais résolue, et passer à un framework léger (Preact, Svelte) maintenant que le front compte 25 modules.

</details>

### LocAgri · [démo](https://locagri.miraki.fr) · dépôt privé

<img src="images/locagri.png" alt="LocAgri : page d'accueil avec le bandeau Site de démonstration" width="720">

Place de marché de location de matériel agricole entre professionnels : annonces, réservation, paiement Stripe avec empreinte de caution, avis croisés. Projet de mastère, auto-hébergé ; site de démonstration au contenu fictif, paiement simulé.
**Stack :** React, TypeScript, NestJS, Prisma, PostgreSQL, Stripe · 198 tests, CI/CD, Docker.

<details>
<summary><b>Le projet en 7 questions</b></summary>

- **Le besoin.** Le matériel agricole coûte cher et reste inutilisé une bonne partie de l'année. Le louer entre agriculteurs le rentabilise, à condition de pouvoir se faire confiance : profils vérifiés par SIRET, caution, avis croisés.
- **Le périmètre.** Fixé avant le code dans un document de cadrage versionné : modèle de données (utilisateurs, annonces, réservations, avis, disponibilités), routes de l'API, 13 pages à livrer, charte graphique. Stripe en mode test, paiement simulé sur la démo en ligne : pas de clientèle réelle.
- **Les priorités.** Trois phases, chacune rendant la suivante possible : fondations (catalogue, fiche matériel, authentification), transactions (réservation, paiement, tableaux de bord), confiance (avis, profils, dépôt d'annonce, back-office). Sans catalogue, rien à réserver ; sans transaction, rien à évaluer.
- **L'organisation.** Monorepo TypeScript (pnpm), CI GitHub Actions (lint, typage, tests, build, audit) obligatoire pour fusionner, déploiement continu, versions SemVer taguées et journal des versions (0.1.0 en mai, 1.3.0 en août 2026), Dependabot.
- **Le contrôle qualité.** 198 tests (135 Jest côté API avec 82 % de couverture, 63 Vitest côté front), cahier de recettes de 53 fiches exécutées en production, TypeScript strict, ESLint sans avertissement, audit d'accessibilité (axe, RGAA 4.1), OWASP Top 10 documenté.
- **Les difficultés.** Des réservations payées restaient « en attente » : la signature des webhooks Stripe échouait faute du corps brut de la requête ; corrigé, testé, événement rejoué. Chevauchement de réservations et écart entre prix affiché et facturé, trouvés en recette, chacun avec un test de non-régression. API gratuite mise en veille (22 à 90 s au réveil) : reprise automatique, puis auto-hébergement.
- **Avec le recul.** Brancher un suivi d'erreurs (Sentry) dès le départ, car la supervision dit si le service répond, pas s'il fonctionne bien ; prévenir l'utilisateur avant qu'il s'inquiète ; et tester avec de vrais agriculteurs, mes retours venant pour l'instant de la recette.

</details>

### Autres projets

| Projet | Description | Stack |
|---|---|---|
| [**Project Tabs**](https://github.com/donovanbriend/ProjectTabs) | Plugin JetBrains qui ajoute sous Linux les onglets de projets de macOS | Kotlin, IntelliJ Platform |
| [**AdonisJS Helper**](https://github.com/donovanbriend/adonisjs-helper) | Plugin JetBrains : création de projets AdonisJS et explorateur de routes | Kotlin, IntelliJ Platform |
| [**Portfolio**](https://portfolio.miraki.fr) | Site statique bilingue, Lighthouse 100 dans les quatre catégories | Astro, TypeScript |

## Compétences

- **Front-end** : TypeScript, JavaScript, HTML, CSS · React, Next.js, Vue.js, Angular, React Native · accessibilité, performance
- **Back-end** : PHP (Symfony, Laravel), Node.js, Python · PostgreSQL, MySQL
- **Atelier** : Git, CI/CD, Docker, Figma · SCRUM, développement assisté par IA
- **Langues** : anglais (TOEIC 940), espagnol (notions)

---

<sub>🇬🇧 Full-stack developer with a front-end focus, based in Bordeaux, France. Open to a permanent front-end role from January 1st, 2027, and to freelance work. [Portfolio in English](https://portfolio.miraki.fr/en/).</sub>
