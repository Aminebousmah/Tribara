# Tribara

**Un tri de CV qui se justifie : chaque candidat reçoit une note et une explication écrite que le recruteur peut contredire, à partir de critères qu'il a lui-même validés.**

Le recruteur décrit le poste en langage naturel, corrige les critères extraits par un LLM, puis obtient un classement argumenté. Tribara assiste le tri et ne décide jamais à sa place.

Projet de fin d'études, ECE Paris.

![Next.js](https://img.shields.io/badge/Next.js-15-black?logo=next.js)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Claude API](https://img.shields.io/badge/API%20Claude-Opus%204.8-D97757?logo=anthropic&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind-3.4-06B6D4?logo=tailwindcss&logoColor=white)

![Première étape du parcours Tribara](docs/parcours.png)

*Première étape du parcours. Les suivantes demandent une clé API.*

**Sommaire** : [Le problème](#le-problème) · [L'approche](#lapproche) · [Ce qui tourne](#ce-qui-tourne) · [Dans le détail](#dans-le-détail) · [Biais et données](#le-parti-pris-sur-les-biais) · [Démarrage](#démarrage) · [Limites](#limites) · [L'équipe](#léquipe)

## Le problème

Notre étude de terrain auprès de **20 acteurs du recrutement** a fait ressortir deux constats :

| Constat | Part des répondants |
|---|---:|
| Estiment le scoring automatique peu fiable | 80 % |
| Trouvent leurs outils insuffisants face à leurs besoins réels | 70 % |

Le défaut commun des ATS est de repérer des mots-clés sans lire le contexte. Un CV où « Python » figure dans les loisirs pèse autant qu'un CV où il structure trois ans d'expérience. Les recruteurs repassent donc derrière l'outil, et le gain de temps disparaît.

## L'approche

```mermaid
flowchart TD
    A["Offre d'emploi<br/>texte libre, PDF ou Word"] --> B["Extraction des critères<br/>sortie JSON validée"]
    B --> C["Critères hiérarchisés<br/>indispensables, appréciés, différenciants"]
    C --> D{"Validation<br/>par le recruteur"}
    D -- "glisser-déposer" --> C
    D --> E["Notation de chaque CV<br/>identité retirée"]
    F["CV de démonstration"] --> E
    E --> G["Score /100, années pertinentes<br/>et justification écrite"]
    G --> H["Filtres, tri, fiche candidat"]
```

**La validation est le cœur du produit.** Aucun outil ne devine parfaitement ce qu'un recruteur a en tête. Tribara propose une hiérarchie, le recruteur la corrige, et la notation part de *ses* critères.

## Ce qui tourne

- **Parcours en trois étapes** : description du poste, validation des critères, résultats classés.
- **Plusieurs entrées** : texte libre, métier, secteur, localisation, ou fiche de poste en PDF ou Word. Le texte du fichier est extrait dans le navigateur, sans envoi du fichier.
- **Critères réorganisables** en trois niveaux, par glisser-déposer. Le recruteur peut aussi en ajouter ou en jeter à la corbeille.
- **Notation par candidat** : score /100, années d'expérience pertinentes pour ce poste plutôt que le total de carrière, justification factuelle en français.
- **Résultats progressifs** : les 3 premiers profils s'affichent d'abord, les suivants arrivent au fil de l'eau.
- **Filtres combinables** sur compétences, expérience, formation et localisation.

## Dans le détail

### 1. De l'offre aux critères

`POST /api/generate-keywords` reçoit le texte de l'offre et renvoie toujours la même structure :

```jsonc
{
  "job_title": "...",
  "seniority": "...",          // chaîne vide si l'offre ne le dit pas
  "location": "...",
  "summary": "...",
  "keywords": {
    "competencies": {
      "must_have": ["..."],      // indispensables
      "nice_to_have": ["..."],   // appréciés
      "complementary": ["..."]   // différenciants
    }
  }
}
```

Le prompt demande 4 à 8 mots-clés par niveau, sans doublon, et interdit d'inventer une information absente.

### 2. Des critères à la note

`POST /api/score-resume` note **un candidat par appel**, avec les critères corrigés par le recruteur :

```jsonc
{
  "rating": 0,                 // de 0 à 100
  "relevant_experience": 0,    // années utiles pour ce poste
  "explanation": "..."         // deux à trois phrases : ce qui correspond, ce qui manque
}
```

Les indispensables pèsent le plus lourd, puis les appréciés, puis les différenciants. Cette pondération est une consigne donnée au modèle, pas une formule : deux passages peuvent donner des notes légèrement différentes.

### 3. Les choix techniques

- **Sortie structurée.** L'API impose un schéma JSON au modèle. Il n'y a donc pas de texte libre à nettoyer, et une réponse tronquée est refusée au lieu d'être affichée.
- **Effort adapté à la tâche.** Moyen pour comprendre l'offre, bas pour noter un CV, où la rapidité compte davantage.
- **Erreurs lisibles.** Clé invalide, quota atteint ou API injoignable : chaque cas a son message et son code HTTP.
- **Saisie assistée.** Listes de 360 métiers, 148 secteurs et 626 villes pour compléter la description.

## Le parti pris sur les biais

Le recrutement assisté par IA a un problème documenté de biais. Deux garde-fous sont dans le code :

- **Le modèle ne voit pas l'identité.** `app/api/score-resume/route.ts` retire le nom, la photo, l'email, le téléphone et le profil LinkedIn avant l'appel. Restent l'intitulé, le résumé, la localisation, les formations, les expériences, les compétences, les langues et les loisirs. Le prompt interdit aussi tout commentaire sur l'identité, l'âge, le genre ou l'origine supposés.
- **Chaque score est justifié.** Une note sans explication ne se conteste pas. Ici, deux ou trois phrases disent ce qui correspond et ce qui manque.

Ces garde-fous réduisent le risque sans le supprimer. Les dates d'études laissent deviner un âge, une langue ou une ville peuvent suggérer une origine, et un nom cité dans le résumé n'est pas détecté. Aucun audit n'a été mené sur ce point.

## Démarrage

```bash
git clone https://github.com/Aminebousmah/Tribara.git
cd Tribara
npm install
cp .env.example .env.local     # renseigner ANTHROPIC_API_KEY
npm run dev                    # http://localhost:3000/search
```

Il faut Node.js et une [clé API Anthropic](https://console.anthropic.com/settings/keys). La clé n'est lue que côté serveur, par `lib/anthropic.ts`. Chaque candidat noté correspond à un appel payant au modèle.

Pour vérifier les types et la compilation :

```bash
npx tsc --noEmit
npm run build
```

Le script `scripts/parse_resume.py` a servi à préparer les CV de démonstration, par OCR. L'application ne l'appelle pas, et il demande Tesseract et Poppler.

## Structure

```
app/
  api/generate-keywords/   offre d'emploi vers critères hiérarchisés
  api/score-resume/        CV et poste vers score, années, justification
  search/page.tsx          orchestration des trois étapes
components/search/         étapes, filtres, fiche candidat
lib/anthropic.ts           client, sortie JSON, gestion des erreurs
public/candidates.json     11 CV de démonstration, identités fictives
scripts/parse_resume.py    parseur de CV par OCR, hors ligne
```

Toute la logique serveur tient dans deux route handlers Next.js, sans base de données ni backend séparé.

## Limites

- **Pas d'évaluation de la qualité du tri.** Aucune mesure ne compare les scores au jugement d'un recruteur, et le gain de temps n'a pas été chronométré. L'objectif de départ, trier 300 candidatures en quelques minutes, reste à démontrer à ce volume.
- **11 CV seulement** dans la démonstration, déjà structurés. L'application ne permet pas encore d'importer ses propres CV, et n'est reliée à aucun ATS.
- **Un candidat après l'autre.** Les notes sont demandées à la suite, jamais en parallèle : à 300 candidatures, l'attente serait longue.
- **Fiches de poste nettoyées grossièrement.** L'extraction depuis un PDF ou un Word perd les accents et corrige certains mots par des règles simples.
- **Pas de tests automatisés.**
- **Coût et confidentialité.** Le contenu des CV, sans l'identité, part vers une API tierce. La conformité RGPD de bout en bout reste à traiter avant tout usage réel.

## Suite

- Connecteurs ATS, en commençant par Flatchr, avec évaluation de chaque candidature à l'arrivée.
- Évaluation du tri sur un jeu annoté par des recruteurs.
- Audit des biais et hébergement européen.

## Le contexte de marché

D'après notre mémoire, le recrutement français pèse 43 Md€, dont 4,2 Md€ de logiciels et services RH (Xerfi, Apec). Les ATS vont de 50 €/mois à 10 000 USD/an. Autres sources du mémoire : PwC (2022), Harvard Business Review (2021), Verified Market Reports (2024).

## L'équipe

Projet mené à sept à l'ECE Paris.

| | |
|---|---|
| **Marie Leclercq** | Gestion de projet, analyse de données, machine learning |
| **Ilian Mouhoubi-Duhamel** | Machine learning, NLP |
| **Hugo Scatena** | API, communication, gestion de projet |
| **Amine Bousmah** | Bases de données, parsing |
| **Valentin Soty** | Gestion de projet, bases de données |
| **Alexandre Blion** | Développement logiciel, UI/UX |
| **Matéo Cocq** | Analyse de données, UI/UX |

Après le projet, j'ai repris le code pour remplacer le backend Python d'origine par des route handlers Next.js et migrer la couche IA vers l'API Claude.

**Données fictives.** Les noms, emails, téléphones et profils LinkedIn de `public/candidates.json` sont inventés, et aucune donnée personnelle réelle n'est versionnée.
