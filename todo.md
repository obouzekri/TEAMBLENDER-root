# Revue plateforme (2026-10-30, mise à jour 2026-11-28)

## 🔴 Priorité 1 — Sécurité / paiement

- [ ] Webhook Payoneer : confirmer avec la doc / le support Payoneer le format réel de la signature (en-tête, encodage hex, contenu signé) avant d'activer le webhook
  - backend/src/services/payoneer.service.js (verifyWebhookSignature)
- [ ] PR backend #4 (nodemailer 8 → 10) fusionnée : vérifications en production
  - [ ] Vérifier dans Railway que le backend tourne effectivement sur Node ≥ 20
  - [ ] Envoyer un vrai e-mail : test Brevo API en échec (`BREVO_API_SEND_FAILED`), puis SMTP rejeté (`535 EAUTH`)

- [ ] Facturation en MAD à 0 (2026-11-24) : les trois formules de base (Essai, Essentiel, Organisation) ont `price_mad_cents = 0` (valeur par défaut, non renseignée par `npm run pricing:seed`). Or `getPlanCharge` (backend/src/services/billing-admin.service.js) et le lien de paiement (backend/src/controllers/billing.controller.js) lisent ce champ en priorité : un paiement manuel ou un lien de paiement pour Essentiel risque d'être calculé à 0 MAD au lieu de 39 €
  - [ ] Vérifier `price_mad_cents` / `annual_price_mad_cents` des formules en production
  - [ ] Décider de la devise qui fait foi (EUR ou MAD), puis renseigner les prix MAD si le MAD doit primer
  - [x] Branche backend `claude/peaceful-cray-vw09c4` (2026-11-25) : `price_mad_cents` à 0 n'est plus lu, on reprend le prix EUR de la formule (annuel compris) ; le lien PayPal utilise le même calcul
  - [x] Test sur `getPlanCharge` avec une formule de base (backend #45, fusionnée)
  - [ ] Après déploiement du backend #45 : un lien de paiement ou un paiement manuel Essentiel doit afficher 39 € (374 € en annuel), plus 0 MAD

## 🐞 Bugs (2026-11-06)

- [ ] Espace admin : supprimer un participant qui a rejoint par code supprime **tous** les participants
  - Non reproduit le 2026-11-25 sur `main` : l'API ne supprime que le participant visé (test de non-régression ajouté côté backend). Si le problème réapparaît : noter le compte, la page (console admin ou accueil manager) et le participant concernés
- [ ] Quiz : après chaque action, `quiz.state` part à toute la salle avec les réponses de chacun (`live_answers_by_participant`, `includeAnswers: true` dans `src/realtime/socket-runtime.js`). Un joueur peut donc voir ce que les autres ont répondu pendant la question (repéré le 2026-11-27 en écrivant la trace du backend #48). Vérifier si l'interface participant l'affiche ; sinon, ne l'envoyer qu'à l'animateur
- [ ] Préférences de notification : « Impossible de charger vos préférences de notification » (les interrupteurs restent inactifs)

  ![alt text](image-5.png)

  - [x] Relire et fusionner la PR frontend #83 (fusionnée)
  - [ ] Si l'erreur apparaît aussi avec un compte organisateur (`user`) : regarder dans l'onglet Réseau le code renvoyé par l'appel (backend local arrêté ou pas à jour ?)
  - [ ] Le compte de test `manager@test.com` (rôle `manager`) reçoit un 403 sur toutes les routes `/users/me` : à supprimer ou à passer en `user` en base (le script `seed_users.js` le crée désormais en `user`)

- [ ] Workflow GitHub « Session Retention Purge » annulé chaque nuit après 6 h (depuis le 29/10) : le script termine en 2 s (`staleSessionCount: 0`) mais le process Node ne se ferme pas, la connexion Sequelize reste ouverte
  - [x] Correctif présent sur `main` : le script ferme la connexion et sort (moins d'une seconde en local, 2026-11-25)
  - [ ] Une fois GitHub Actions débloqué : lancer le workflow à la main (dry run) et vérifier qu'il finit en vert
- [ ] GitHub Actions bloqué sur le backend depuis le 2026-11-07 : « recent account payments have failed or your spending limit needs to be increased » → GitHub Settings → Billing & plans. Les PR #17, #18, #19, #45 et #46 ont été fusionnées sans CI (tests passés en local) : relancer la CI sur `main` une fois débloqué

## 🟠 Priorité 2 — Nettoyage technique

- [x] Tests frontend en échec sur `main` (constaté le 2026-11-24) : `test-home-session-filters` et `test-contact-ux` cherchent un bouton « Refuser les cookies de mesure » qui n'existe plus ; `test:smoke:seo` attend un ancien texte de FAQ. `npm run check:typography`, demandé par le modèle de PR, n'existe pas
  - Corrigé le 2026-11-25 (branche frontend `claude/peaceful-cray-vw09c4`) : bandeau cookies fermé seulement s'il s'affiche, tests contact et SEO à jour, script `check:typography` ajouté
- [x] Politique de confidentialité : la phrase « uniquement des cookies strictement nécessaires » contredit PostHog et GTM (déposés après consentement) : à reformuler (texte FR/EN/AR réécrit le 2026-11-25 ; la version arabe est à faire relire avec les autres traductions)
- [x] Découper les fichiers géants : globals.css (~23k lignes), AdminClient.js (5,6k), socket-runtime.js (3,3k), account/page.js (2,7k), SessionBuilder.js (2,4k)
  - [x] AdminClient.js : 4 275 → 2 693 lignes, onglets dans app/admin/tabs/ (frontend #119)
  - [x] account/page.js : 2 249 → 852 lignes, CSS dans account.css et onglets en composants (frontend #120)
  - [x] SessionBuilder.js : 2 092 → 1 668 lignes, écran de création et fenêtres en composants (frontend #121)
  - [x] socket-runtime.js : 3 338 → 2 505 lignes, six modules de helpers, après une trace de référence des événements temps réel (backend #46)
  - [x] globals.css : déjà découpé en 23 tranches (app/styles/) ; 767 règles de CSS mort retirées, 23 769 → 18 751 lignes (frontend #122)
  - [ ] Après déploiement du backend #46 : une session de test par jeu (rejoindre, quelques actions, fin du chrono) et contrôle des logs Railway
  - [ ] Après déploiement du frontend #122 (CSS mort retiré) : tour rapide en thème sombre, sur mobile et desktop, surtout les jeux en direct (non couverts par la comparaison automatique, faite sans partie en cours)
- [x] Code mort repéré pendant le découpage : retiré (frontend #126, 2026-11-27)
  - [x] `app/admin/AdminClient.js` : bouton 🔑 « Réinitialiser le mot de passe » ajouté dans les onglets Utilisateurs et Participants
  - [x] `app/account/page.js` : `handleChangePlan` et tout ce qui ne servait qu'à lui retirés, textes orphelins compris
  - [x] `app/session-builder/SessionBuilder.js` : états et variables inutilisés retirés
  - [ ] Après déploiement du frontend #126 : réinitialiser un mot de passe de test depuis la console admin (champ vide, puis mot de passe saisi)
- [ ] Tests et outillage
  - [ ] Lancer une fois toute la suite `npm run test:ux:*` du frontend : seuls les scripts touchés le 2026-11-25 ont été relancés (plusieurs étaient cassés sur `main` depuis des changements de produit)
  - [ ] Ajouter `npm run check:typography` à la CI frontend (`.github/workflows/ci.yml`), aujourd'hui lancé seulement à la main
  - [x] Étendre la trace de référence temps réel (`tests/realtime_event_trace.test.js`) au quiz et aux mots croisés : les 9 moteurs sont couverts (backend #48)
  - [x] Session Builder : test de sauvegarde sous API simulée (autosave, brouillon local, rechargement, lancement), lancé par `npm run test:ux:builder` (frontend #127)
- [ ] Vercel « Function Storage » à 75 % du quota gratuit (10 Go) (2026-11-04) : les anciennes deployments (surtout les previews) s'accumulent, ~25 Mo de fonctions chacune
  - [ ] Vérifier vers le 2026-11-09 que la purge automatique a bien eu lieu (~150 des 284 deployments) et que Function Storage est retombé vers ~35 % ; sinon `vercel rm <url> --yes`

## 🌍 Langue arabe (AR + RTL) (2026-11-04)

PR fusionnées : frontend #55, #59, #54 / backend #11, #12. L'arabe reste masqué tant que `NEXT_PUBLIC_ENABLED_BETA_LOCALES=ar` (Vercel) / `ENABLED_BETA_LOCALES=ar` (Railway) ne sont pas définis.

- [ ] Console admin : les champs de règles affichés dans l'édition ne sont pas inclus dans la sauvegarde ; `engine_config.rules` est aussi retiré avant l'envoi. Décider si ces champs doivent être persistés ou rendus non éditables
- [ ] Relecture de toutes les traductions arabes par un arabophone natif (avant activation)
- [ ] Ajouter et tester les contenus arabes du quiz et de Mission Critique, puis adapter l'escape room, Phrase mystère et les grilles de mots croisés ; activer chaque moteur dans les deux `challengeLocales` après validation
  - [ ] Adapter les énigmes historiques de la première escape room et vérifier les réponses et interfaces RTL
  - [ ] Créer des grilles arabes et adapter leur orientation, saisie et interface RTL
  - [ ] Tester les parcours complets en arabe, faire relire les contenus par un arabophone et activer les moteurs validés dans les deux registres
- [ ] Activer la langue : variables d'environnement Vercel + Railway

## 👥 Comptes participants et e-mails

- [ ] Permettre au participant qui a été rajouté par un code de changer son adresse e-mail et son mot de passe pour les participants qui se sont connectés par le code

## 🧩 Session builder

- [ ] Garder l'étape « Configurer » dans les étapes du session builder, en la signalant comme optionnelle
- [ ] Améliorer la modale du programme guidé : titre, hiérarchie, programme
- [ ] Page « Créer une session » : remarque à préciser

  ![alt text](image-2.png)

## 🔵 Challenges — contenu et gameplay

- [ ] Concevoir et tester un atelier d'accueil d'équipe court, sans préparation
- [ ] Debrief final : ajouter des scores de cohésion, leadership…


## 📈 Visibilité, indexation et mesure (2026-11-24)

Constat : Ahrefs donne une autorité de domaine de 0/100 (aucun lien entrant) et le site n'apparaît pas sur Google, même pour la requête « TeamBlender » (seuls des résultats sur Blender 3D). Les visites ne viennent que de la prospection : la priorité reste les relances et les démos, ces actions sont plafonnées à 2 h par semaine.

### Site public : finir la PR frontend #116

La PR #116 a été fusionnée le 2026-11-24 sans passer par la preview ni par une approbation. Les vérifications ont été faites en production le 2026-11-28.

- [x] Contrôle en production, FR et EN, clair et sombre, mobile et desktop :
  - [x] `/fr` : section « Pour qui » avec 3 cartes (RH, manager, coach/formateur/Scrum Master), textes lisibles en thème sombre
  - [x] `/en/demo` : le compteur affiche « Showing 2 of 2 sessions », le filtre Période a une flèche (plus de « Period+ »)
  - [x] Pied de page : `contact@teamblender.io` cliquable, lien LinkedIn vers la page publique
  - [x] `/en/politique-confidentialite` redirige vers `/en/confidentialite`
- [ ] Parcours manager (login → accueil → session builder) et participant (rejoindre → défi en cours) en production : il faut un compte manager de test (`SMOKE_MANAGER_EMAIL` / `SMOKE_MANAGER_PASSWORD`)
- [x] Fusionner la PR, puis refaire un contrôle rapide en production
- [x] Démo : la bulle d'aide bleue (« Hide tips ») recouvrait le filtre Dates sur desktop. Corrigé par la PR frontend #128 : la bulle se place à côté du bouton « Créer une session »

### Plausible (mesure d'audience sans cookie) : la connexion ne marche pas encore

- [ ] Fusionner la PR frontend #116 (elle ajoute le script Plausible) : tant qu'elle n'est pas en production, Plausible ne peut rien détecter
- [ ] Vercel → Settings → Environment Variables : `NEXT_PUBLIC_PLAUSIBLE_DOMAIN=teamblender.io` en Production, puis redéployer sans cache (la variable est lue au build)
- [ ] Le domaine déclaré dans Plausible doit être exactement `teamblender.io` (sans `www`, sans `https://`)
- Si ça ne marche toujours pas, dans cet ordre :
  - [ ] Ouvrir https://teamblender.io/pa/script.js : du JavaScript (200) est attendu. 404 = la PR n'est pas déployée ; 500 = le relais vers plausible.io échoue (voir les logs Vercel)
  - [ ] Afficher le code source de la page d'accueil et chercher `plausible-analytics` : absent = la variable n'a pas été prise au build (redéployer)
  - [ ] Onglet Réseau du navigateur sur une page publique : `POST /pa/api/event` doit répondre 202
  - [ ] Tester sur une page publique (`/fr`, `/fr/pricing`), pas sur `/home` ni les espaces participant ou admin (exclus volontairement), avec le bloqueur de publicités désactivé
  - [ ] Le bouton « Verify installation » de Plausible peut échouer avec un script relayé : se fier au tableau de bord en temps réel
  - [ ] Si le compte Plausible impose un script personnalisé (`pa-XXXX.js` avec `plausible.init()`), transmettre le snippet fourni pour adapter le relais `/pa/*`

### Indexation Google et Bing (semaine 1, environ 1 h)

Version canonique du site : `https://www.teamblender.io` (avec `www`). Depuis le 2026-11-25, `teamblender.io` redirige en 308 vers `www` dans Vercel (vérifié en production).

- [ ] Google Search Console : créer une propriété de type « Domaine » `teamblender.io` (enregistrement TXT chez le registraire DNS ; elle couvre `www` et la version sans www), puis soumettre `https://www.teamblender.io/sitemap.xml` (38 URL : 19 pages en FR et en EN)
- [ ] Inspection d'URL → « Demander l'indexation » pour les pages principales : `/fr`, `/en`, `/fr/pricing`, `/fr/defis`, `/en/team-challenges`, `/fr/team-building`, `/en/team-building/remote`, `/en/team-building/hybrid`
- [ ] Bing Webmaster Tools : importer le site depuis Search Console (alimente aussi DuckDuckGo et la recherche de ChatGPT) et soumettre le même sitemap. Le fichier de vérification `BingSiteAuth.xml` est déjà servi par le frontend
- [ ] Une semaine après : rapport « Pages » de Search Console, vérifier qu'aucune page publique n'est exclue par erreur (noindex, robots, redirection). Les anciennes URL `/en/team-building/a-distance` et `/en/team-building/hybride` redirigent en 308 vers `/remote` et `/hybrid` : c'est attendu
- [ ] Après indexation : tester `site:teamblender.io`, puis « TeamBlender team building » et « escape game en ligne entreprise »
- [x] Une seule version du site : `teamblender.io` → `www.teamblender.io` en 308 (2026-11-25)

### SEO et référencement IA : suite de l'audit du 2026-11-25

Fait le 2026-11-25 (frontend #123 et #124, en production) : offres balisées sur `/pricing`, URL anglaises traduites, image de partage par langue, `llms.txt` avec faits clés, offres et défis, un seul H1 sur `/demo`, catalogue public des 10 défis (`/fr/defis`, `/en/team-challenges`) relié au menu, au pied de page et à l'accueil.

- [ ] Contrôle en production après #123 et #124 : parcours manager (login → accueil → session builder) et participant (rejoindre → défi en cours), en FR et EN, clair et sombre, mobile et desktop. Non fait sur la preview
- [ ] Faire relire la version arabe du catalogue des défis (`lib/i18n/dictionaries/ar/challengeCatalog.js`) avec les autres traductions arabes
- [ ] Une fois les fiches Capterra, G2, Product Hunt ou Crunchbase créées (voir « Premiers liens entrants ») : ajouter leurs URL au `sameAs` du bloc `Organization` (`lib/structuredData.js`) ; aujourd'hui seule la page LinkedIn y figure
- [ ] Page « À propos » : qui est derrière TeamBlender, où, depuis quand, entité juridique. Les moteurs de réponse IA s'appuient sur ces faits pour citer une marque
- [ ] Guides plus longs (plus de 1 200 mots, contre environ 520 aujourd'hui) avec une réponse directe sous le H1 : idées de team building à distance, brise-glace en réunion, team building gratuit, séminaire
- [ ] Décider si le H1 de l'accueil doit contenir « team building » (aujourd'hui « Créez de la cohésion dans vos équipes hybrides ou distribuées », alors que le titre de la page cible « team building »)
- [ ] Performance : les pages publiques ne sont jamais mises en cache (`cache-control: private, no-store`, le layout lit `headers()`), et l'accueil charge environ 1,4 Mo de JavaScript non compressé. Chantier : pages publiques statiques avec revalidation (ISR) via un segment `[locale]`, sections statiques de l'accueil en composants serveur
- [ ] GitHub : supprimer les branches frontend `claude/blissful-wozniak-p0hpij`, `feature/seo-geo-quick-wins` et `feature/challenge-catalog` (PR fusionnées ; la session Claude n'a pas pu les supprimer)

### Requête de marque « TeamBlender » (se distinguer de Blender 3D)

- [ ] Page LinkedIn entreprise : renseigner le site web `https://www.teamblender.io`, la description et le logo (elle est déjà déclarée dans les données structurées du site)
- [ ] Écrire « TeamBlender » associé à « team building » ou « cohésion d'équipe » partout (signature e-mail, LinkedIn, annuaires)

### Premiers liens entrants (gratuits, au nom de TeamBlender, contact@teamblender.io)

- [ ] Fiches dans des annuaires SaaS : Capterra (couvre aussi GetApp et Software Advice), G2, SaaSworthy, AlternativeTo, SaaSHub, Crunchbase
- [ ] Préparer un lancement Product Hunt (visuels, description, premier commentaire)
- [ ] Demander aux coachs et formateurs partenaires un lien vers TeamBlender depuis leur site (page ressources ou outils)
- [ ] Pages « Alternative à QuizBreaker » et « Alternative à Water Cooler Trivia », sur le modèle des guides team building existants (à développer)
- [ ] Page LinkedIn TeamBlender : un post par semaine (extraits de sessions, idées de rituels)

### Suivi

- [ ] Ajouter des paramètres UTM aux liens des relances (`?utm_source=email&utm_campaign=relance-novembre`) pour voir dans Plausible quelles relances génèrent des visites
- [ ] Chaque semaine : visites et sources dans Plausible. Chaque mois : pages indexées (Search Console) et autorité de domaine (Ahrefs, outil gratuit)
