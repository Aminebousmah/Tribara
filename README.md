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
- **Critères réorganisables** en trois niveaux, par glisser-déposer.
- **Notation par candidat** : score /100, années d'expérience pertinentes pour ce poste plutôt que le total de carrière, justification factuelle en français.
- **Résultats progressifs** : les 3 premiers profils s'affichent d'abord, les suivants arrivent au fil de l'eau.
- **Filtres combinables** sur compétences, expérience, formation et localisation.

## Le parti pris sur les biais

Le recrutement assisté par IA a un problème documenté de biais. Deux garde-fous sont dans le code :

- **Le modèle ne voit pas l'identité.** `app/api/score-resume/route.ts` ne lui transmet que l'intitulé, le résumé, la localisation, les formations, les expériences et les compétences. Le prompt interdit aussi tout commentaire sur l'identité, l'âge, le genre ou l'origine supposés.
- **Chaque score est justifié.** Une note sans explication ne se conteste pas. Ici, deux ou trois phrases disent ce qui correspond et ce qui manque.

Ces garde-fous réduisent le risque sans le supprimer : un parcours ou une localisation peuvent aussi porter des biais, et aucun audit n'a été mené sur ce point.

## Démarrage

```bash
git clone https://github.com/Aminebousmah/Tribara.git
cd Tribara
npm install
cp .env.example .env.local     # renseigner ANTHROPIC_API_KEY
npm run dev                    # http://localhost:3000/search
```

La clé n'est lue que côté serveur, dans `app/api/**`. Chaque candidat noté correspond à un appel payant au modèle.

```bash
npx tsc --noEmit && npm run build
```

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
- **11 CV seulement** dans la démonstration, et aucune intégration à un ATS.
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
