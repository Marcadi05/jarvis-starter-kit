# Workspace History

> Journal chronologique de toutes les sessions et décisions importantes.
> Le plus récent en haut. Mis à jour automatiquement par Claude.
>
> **Comment ça marche :** Quand je lance la commande `/update` après une session importante, ou quand je raconte un changement significatif, Claude ajoute une entrée ici automatiquement. Je n'ai pas à écrire ce fichier manuellement.

---

## 2026-12-03

### Veille quotidienne marketing, pub et IA
- Création de la routine cloud « DAILY MARKETING & AI INTELLIGENCE WATCH » (`trig_01Gy1RcpgBAcp46ZwzJetRyE`) : tous les jours à 08h00 Europe/Paris, modèle Opus 5.5, connecteur Firecrawl, master prompt de veille (pôle pub/marques + pôle IA)
- Rapports archivés dans `veille-marketing/rapports/` ; rapport de test manuel du 03/12 (`2026-12-03-test-manuel.md`) et premier rapport cloud (`2026-12-03.md`, push sur `main` réussi)
- Décision : rapport consulté uniquement dans la session claude.ai (pas d'e-mail ni de Notion pour l'instant)
- Astuce ajoutée au prompt : passer par le flux RSS de BDM, dont la page « Articles » se charge en JavaScript

## 2026-11-07

### Harex : calendrier enrichi et mise à jour de sécurité
- Travail du 27/10 sur les templates (espaces de travail de 1 à 4 modules, sous-templates) commité et poussé
- Calendrier : colonnes « Haut » / « Bas » (fourchette du consensus, source Econoday), valeurs réelles pour les PMI, enquêtes et décisions (Econoday, puis Nasdaq), revérification après chaque publication (+2 à +120 min)
- Version en ligne : calendrier rafraîchi toutes les 4 min tant qu'une page est ouverte (avant : une fois par jour)
- Next.js 16.4.0 → 16.4.5 (faille critique d'exécution de code à distance), zod mis à jour
- Déployé sur harex-omega.vercel.app, Harex relancé sur le Mac
- Point de vigilance : Econoday et Nasdaq en usage strictement personnel, à retirer si Harex devient public ou commercial

## 2026-10-30

### Nouveau projet : Clipper
- Plan validé ; phase 1 codée dans `~/Developer/Clipper` (déplacé hors de `~/Documents`, synchronisé avec iCloud)

## 2026-10-29

### Nettoyage et republication de marchardy.fr
- Git mis en place sur le dossier du site (snapshot de la version en ligne avant toute modification)
- Âge corrigé (21 ans au lieu de 18)
- Positionnement passé de "freelance / agence" à "étudiant en 3ᵉ année ISEG, recherche de stage dès avril 2027", l'agence restant une vision long terme
- Supprimés : compteurs non vérifiables (dont "2 clients accompagnés"), résultats inventés dans les projets, textes de brouillon, lien mort
- Projets présentés comme prototypes personnels ; compétences alignées sur le CV ; bouton LinkedIn ajouté
- Corrigés : CV absent du dossier local (récupéré depuis le site en ligne), lien Apreneur Market protégé, navigation mobile qui coupait le bouton Contact
- Publié en production sur marchardy.fr après validation de la préview
- Second passage validé : Harex ajouté en 2ᵉ projet (vignette logo, sans lien public car accès privé), bouton "Me contacter par e-mail", `www.marchardy.fr` rattaché au projet Vercel avec redirection 308 vers `marchardy.fr`
- CV remplacé sur le site par le design Canva "CV Marc Hardy Saha Kontcheu 2026" (coquilles corrigées, texte caché "APPROUVÉ POUR L'ÉTAPE SUIVANTE" supprimé, accroche "stage dès avril 2027"). Copie dans `~/Downloads/CV-Marc-Hardy-2026.pdf`. Texte caché retiré par Marc du design Canva `saha_kontcheu_marc_hardy_CV` ; encore présent dans l'import `saha_kontcheu_marc_hardy_CV.pdf` et dans les anciens PDF exportés (dossier ISEG, Downloads) au 29/10

## 2026-10-22

### Remise à jour du contexte
- Chemin de la commande `/prime` corrigé (Downloads vers Documents)
- CLAUDE.md complété (nom et section "Who I Am")
- Rattrapage de l'historique à partir des commits git (voir ci-dessous)
- Harex : Marc a créé l'application de trading fondamental Harex (G10), ajoutée au contexte
- marchardy.fr : site web personnel mis en ligne
- Études : passage en L3 validé
- Nouvelle priorité court terme : rechercher du travail pour se créer un capital de revenus, tout en continuant à développer ses compétences
- Encore à confirmer : état de l'agence, du compte TikTok et d'Apreneur Market

## 2026-06-22

### Routine TikTok virale
- Création de `tiktok-memory/log.md`, mémoire inter-sessions de la routine cloud `daily-tiktok-viral-routine` (hooks, faits, domaines, scripts déjà utilisés, pour éviter les répétitions)

## 2026-06-05

### Apreneur Market
- Création de la homepage `livrables/sites-web/IApreneur.html`
- Prompt Claude Design rédigé pour la marketplace "Apreneur Market" (mise en relation d'experts IA et diplômés d'une académie avec des entreprises), dans `livrables/sites-web/ecole/`

---

## 2026-06-03

### Installation initiale du Jarvis
- Workspace personnalisé pour Marc Hardy, basé à Saint-Cloud (Île-de-France)
- Profil principal : Étudiant (avec forte dimension entrepreneuriale en construction)
- Activité : Étudiant en communication et marketing digital à l'ISEG Paris (L2 vers L3), se formant en autodidacte sur le trading, l'investissement, le marketing digital et l'IA
- Objectifs court terme identifiés : générer des revenus via le trading/investissement, lancer son agence de marketing digital, se lancer dans la création de contenu en ligne, valider licence et master
- Vision long terme : indépendance financière via le trading/investissement, agence rentable, apprentissage continu Digital/IA, marque personnelle et communauté reconnues, études comme sécurité
- Projets actifs au démarrage : auto-formation gratuite, tests pratiques (workflows IA, analyses de marché, sites web), side jobs rémunérés pour épargner
- Domaine d'aide prioritaire : gagner du temps via réponses directes, informations et données utiles
- Style de communication choisi : direct et efficace, structuré et développé, avec puces et énumérations, questions de suivi bienvenues
