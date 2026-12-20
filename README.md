# Prof Pilote


*L'assistant pédagogique des enseignants : notes, appréciations, conseils de classe et plans de classe.* — *Valoriser les réussites, accompagner les progrès.*

Auteur : **PlaysirEPS** · Version 4.3.0

Application web progressive (PWA), installable et utilisable hors connexion, pour créer ses classes depuis Pronote, École Directe ou un tableur, saisir ou importer les notes, rédiger, personnaliser et relire les appréciations, préparer les conseils de classe, construire les plans de classe et suivre les élèves. **Tout est traité sur l'appareil de l'enseignant** : aucun serveur de traitement, aucun service externe, aucune IA externe, aucun traceur.

Principes : PWA First · Local First · Extension Ready · Privacy by Design · Human in Control.

> Application conçue selon les principes de protection des données dès la conception. Son utilisation avec des données scolaires réelles nécessite une validation institutionnelle appropriée. Elle n'est pas présentée comme validée par l'établissement et ne revendique aucune certification.

## Démarrer

```bash
npm install
npm run dev            # développement
npm test               # tests unitaires (Vitest)
npm run build          # PWA dans dist/ (manifeste, service worker)
npm run preview        # sert dist/ sur http://localhost:4173
npm run test:e2e       # parcours fonctionnels, PWA, sécurité, confidentialité, V3 et accessibilité (Playwright + axe-core)
npm run build:apercu   # fichier unique de prévisualisation (sans service worker)
node scripts/rapport-tests.mjs   # rapports Markdown à partir des résultats réels
node scripts/construire-banque.mjs                                   # banque native : sources → donnees/banque.json (contrôles)
npx vite-node --config vitest.config.ts scripts/exporter-referentiel.ts  # référentiel complet (referentiel/*.json, *.csv)
npx vite-node --config vitest.config.ts scripts/mesurer-diversite.ts     # mesures avant / après (docs/technical/rapport-diversite-v4.md)
```

## Nouveautés de la version 4.3.0

- Réglages du générateur réunis : le générateur n'a plus que deux onglets, « Rédiger » et « Réglages ». L'onglet Réglages regroupe, par sections, la rédaction par défaut, les profils et le style, les modèles, les formulations (bibliothèque, conseils, référentiel), les packs disciplinaires et la personnalisation, la relecture automatique et l'affichage du générateur. Dans « Rédiger », une barre d'ajustement rapide garde le ton, la longueur et la richesse, avec un lien « Tous les réglages ». Aucun réglage ne change de valeur ; les anciennes adresses et raccourcis (Alt+5, Alt+6, Alt+7) ouvrent directement la bonne section.

## Nouveautés de la version 4.2.0

- **Relecture intégrée** : relecture automatique dans le générateur, « Vérifier la classe » sans changer de page, relecture des bulletins dans le Conseil de classe.

## Nouveautés de la version 4.1.0

- **Neuf packs disciplinaires** facultatifs en plus de l'EPS : Français, Mathématiques, Histoire-géographie et EMC, Langues vivantes, Sciences, Technologie et numérique, Arts plastiques, Éducation musicale, Enseignements professionnels (497 formulations, 146 critères, 39 conseils). Activation dans *Mes formulations › Bibliothèque native*.

## Nouveautés de la version 4.0.0

- **Bibliothèque native de 1 522 formulations** relues (14 thèmes, six niveaux de nuance, dix intentions), chacune reliée aux critères qu'elle exprime : le générateur n'emploie une formulation que si le critère est coché. Consultation, recherche, filtres, favoris, désactivation, duplication, prévisualisation, import et export dans *Mes formulations › Bibliothèque native*.
- **Moteur rédactionnel** : formulations combinées, architectures variées, anti-répétition (mots, structures, idées, élève, classe), contrôle de cohérence ; **trois propositions réellement différentes**.
- **Richesse rédactionnelle** (1 à 5), indépendante de la longueur ; nouveaux tons et priorité « Progression ».
- **Pack EPS** facultatif (306 formulations, 61 critères) ; architecture de packs disciplinaires extensible.
- **Personnalisation locale** transparente, désactivable, réinitialisable.
- Migration automatique des préférences 3.x. Mesures avant / après : `docs/technical/rapport-diversite-v4.md`. Journal : `CHANGELOG.md`.

## Nouveautés de la version 3.10.0

- **Générateur** : classe, période et discipline en haut de la page ; chaque « Modifier » ouvre la fiche de la classe sur le bon champ puis ramène au générateur. La colonne de gauche est réservée aux élèves.

## Nouveautés de la version 3.9.0

- **Mes formulations par thème** : une colonne par thème, formulations personnelles puis de base (badges), glisser-déposer, copier-coller, suppression et ajout, chaque manipulation confirmée. Vue « Liste » toujours disponible.
- **Menu simplifié** : Mes formulations, Mes modèles et Mon style deviennent les réglages du Générateur d'appréciations ; la Relecture intelligente s'ouvre en onglet depuis le Générateur et le Conseil de classe.

## Nouveautés de la version 3.8.0

- Tri des tableaux d'élèves par colonne ; groupes réunissant plusieurs classes.
- Sauvegarde et transfert des classes protégés par mot de passe (autre ordinateur, collègue professeur principal).

## Nouveautés de la version 3.7.0

- Accord du chef d'établissement : message prérédigé pour le demander, déclaration de l'accord qui masque le bandeau d'avertissement.

## Nouveautés de la version 3.6.0

- Bilan de l'année : synthèse des semestres ou trimestres, option « Bilan anonyme » (profil général sans prénom ni donnée personnelle), longueur adaptée au livret scolaire.

## Nouveautés de la version 3.5.0

- Générateur compact (catégories repliables, éléments choisis visibles dans les titres) et personnalisable (catégories, ordre, rubriques, repli, nombre d'éléments).

## Nouveautés de la version 3.4.0

- Mes classes › « Modifier la liste » : édition groupée des élèves (groupe, classe, accord, prénom, nom, pseudonyme, identifiant), ajout et suppression de lignes.

## Nouveautés de la version 3.3.2

- Nouveau logo Prof Pilote (icônes, favicon et visuels régénérés).

## Nouveautés de la version 3.3.0

- Générateur : trois propositions à chaque génération (selon vos réglages, concise, encourageante).
- Rubrique « Suggestions et corrections » pour écrire au créateur (playsir.eps@gmail.com).
- Une seule page de saisie par donnée : élèves et classes dans « Mes classes », notes et moyennes dans le « Carnet de notes ».
- Menu simplifié : « Mes élèves » (fiches, suivi), « Ma rédaction » (formulations, modèles, style), « Aide » (installation, à propos), avec des onglets.

## Nouveautés de la version 3.2.0

- Accueil confidentialité au premier lancement : règles essentielles du RGPD et choix du stockage (session temporaire ou coffre chiffré).

## Nouveautés de la version 3.1.0

- Réglage du générateur à partir de vos propres appréciations (proposé à la première utilisation) : items reconnus, formulations personnelles, relecture des réglages et suggestions d'amélioration ; analyse locale, textes non conservés.
- Plans de classe : assistant de disposition (rangées, îlots, U, libre) avec aperçu, et disposition libre où les tables se déplacent par glisser-déposer.

## Nouveautés de la version 3.0.0

- Application générique, utilisable dans tout établissement : aucune information d'établissement intégrée. L'établissement peut être précisé, si besoin, pour chaque classe.
- Nouveau logo et charte claire et colorée (bleu nuit, bleu, orange).
- Création de classes et import d'élèves depuis un fichier (CSV, TXT, XLSX, ODS, « .xls » web) ou un copier-coller, avec détection des colonnes, correspondance modifiable et minimisation des données.
- Carnet de notes : saisie au clavier, barèmes, coefficients, codes Abs/Disp/N.Not/N.Rdu/Inap, moyennes pondérées, import de relevés, export, report vers les appréciations.
- Plans de classe : dispositions modifiables, glisser-déposer, placement automatique sous consignes, suggestions issues des observations et du conseil.
- Dictée vocale traitée uniquement sur l'appareil.
- Personnalisation : thème contraste élevé, polices de lisibilité, taille jusqu'à 200 %, interligne, menu et page d'accueil.
- SheetJS (vulnérable) remplacé par un lecteur de tableurs interne : aucune dépendance de production vulnérable connue (`npm audit --omit=dev`).
- Audit d'accessibilité automatisé (axe-core) sur toutes les rubriques et tous les thèmes.

La base locale s'appelle `prof-pilote` ; les données et les fichiers exportés par les versions précédentes de l'application sont repris automatiquement.

## Organisation

- `apps/pwa` — application React (interface, stockage web, service worker) ; `apps/extension` — réservé.
- `packages/*` — noyau métier indépendant de React, du DOM et du stockage : référentiel, formulations, banque native de formulations (`banque`), moteur de génération par règles, relecture, analyse des bulletins, lecture et écriture de tableurs (`tableur`), import scolaire et moyennes (`import-scolaire`), plans de classe (`plan-classe`), réglage à partir des appréciations de l'enseignant (`calibrage`), confidentialité, sécurité, format portable, contrats de stockage, identité de l'application (`branding` : nom, logo, couleurs), démonstration.
- `docs/user`, `docs/technical`, `docs/deployment`, `docs/extension`, `docs/rgpd` — documentation (aussi consultable dans l'application, hors connexion).
- `tests/unit`, `tests/e2e` — tests automatisés et rapports de résultats.

## Données

- Préférences rédactionnelles : IndexedDB (Dexie), sans donnée d'élève, exportables au format JSON portable.
- Données scolaires : en mémoire par défaut ; coffre chiffré facultatif (AES-GCM 256, PBKDF2 600 000 itérations), durée fixée par le responsable du traitement, purge automatique.

Voir `docs/technical/architecture.md`, `docs/rgpd/00-sommaire.md` et `docs/technical/rapport-securite.md`.
