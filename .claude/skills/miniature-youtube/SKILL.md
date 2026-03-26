---
name: miniature-youtube
description: Utilise ce skill quand l'utilisateur veut créer une miniature YouTube, designer une vignette vidéo, ou générer une image de couverture pour une vidéo YouTube. Utilise Gemini pour générer des miniatures professionnelles et percutantes, composées avec la photo de l'utilisateur.
---

# Générateur de Miniatures YouTube

> **Une partie du skill est basé sur le travail de Tyler Germain / Friday Labs, process adapté par Camille Roux**

Génère des miniatures YouTube professionnelles via Gemini. Produit 4 variations complètement différentes en une seule fois, les sauvegarde individuellement, et crée une grille de comparaison 2x2 pour choisir rapidement la direction préférée.

---

## Stratégie de Miniature

Avant de toucher au moindre outil de design, il faut comprendre la psychologie du clic sur YouTube. Chaque miniature doit gagner une décision prise en 1-2 secondes.

### Les 3 étapes de la psychologie du spectateur

Les spectateurs ne font pas "voir miniature → cliquer". La décision se passe en trois étapes rapides :

1. **Accroche visuelle** — Un élément dans la miniature stoppe le scroll. Le spectateur passe du balayage passif à la compréhension active. La miniature doit visuellement sortir du lot pour déclencher ce moment.
2. **Lecture du titre** — Le spectateur regarde le titre pour comprendre de quoi parle la vidéo et si ça vaut son temps. Il cherche une boucle de désir (éducatif : "est-ce que ça va m'aider ?") ou une boucle d'intérêt (divertissement : "que se passe-t-il ensuite ?").
3. **Validation visuelle** — Le spectateur revient sur la miniature pour confirmer la promesse du titre. Si la miniature soutient cette promesse et qu'il lui fait confiance, il clique.

**Le parcours est : Miniature → Titre → Miniature.** Ce qui signifie :
- Si la miniature ne sort pas du lot → il ne voit jamais le titre (échec étape 1)
- Si la promesse du titre est faible → il regarde mais ne clique pas (échec étape 2)
- Si la miniature ne soutient pas le titre → il est confus et part (échec étape 3)

### La relation Miniature + Titre

La miniature et le titre forment un duo. Règles essentielles :
- **Le texte de la miniature doit COMPLÉTER le titre, jamais le répéter.** La miniature est une surface supplémentaire pour ajouter de la confiance et de la clarté. Si le titre dit "Comment écrire un script percutant", le texte de la miniature ne doit PAS dire "Écriture de script" — il devrait dire quelque chose comme "presque de la triche" qui renforce le sentiment/la promesse.
- **Le texte de la miniature doit déclencher la douleur ou la solution** — rappeler le problème qu'on résout OU suggérer la transformation que le spectateur va obtenir.
- Pense-y ainsi : le titre communique le QUOI, la miniature communique le RESSENTI.

### Le cadre de la boucle de désir

Avant de designer, définir la boucle de désir pour cette vidéo spécifique :
- **Quel est le désir principal ?** (gagner de l'argent, gagner du temps, grandir plus vite, construire quelque chose de cool)
- **Quel est le point de douleur spécifique ?** (croissance trop lente, ne pas savoir coder des agents, perdre du temps sur du travail manuel)
- **Quelle est la solution/transformation ?** (une méthode, un outil, un cadre qui résout la douleur)
- **Quelle est la boucle de curiosité ?** ("Si je clique, est-ce que je vais pouvoir ___ ?")

Chaque élément de la miniature doit servir cette boucle de désir.

### Les 7 éléments d'accroche visuelle

Ce sont les catégories d'éléments visuels qui peuvent déclencher l'effet d'accroche. **Utiliser un maximum de 3 par miniature** — les miniatures sont petites, surtout sur mobile. Trop d'éléments et rien n'est compréhensible.

1. **Contraste de couleurs** — Des couleurs vives/lumineuses qui ressortent sur le fond. Peut aussi signifier faire contraster ta miniature avec les concurrents dans ta niche.
2. **Grand visage avec émotion** — Une personne reconnaissable OU un visage inconnu avec une émotion forte et claire. Pour les petites chaînes, l'émotion compte plus que la reconnaissance. L'émotion du visage doit correspondre au ressenti que le spectateur aurait en regardant la vidéo.
3. **Graphique visuellement percutant** — Un visuel qui attire l'attention par ses couleurs vives, son design intéressant ou ses motifs optiques. Doit représenter immédiatement la boucle de désir.
4. **Grand texte, chiffres ou euros** — Des chiffres ronds et importants en très grande police. Les cerveaux sont des aimants à ça. Souligner ou surligner les chiffres clés pour plus d'emphase.
5. **Cercles ou flèches rouges** — Pour diriger l'attention exactement où on le veut. À utiliser avec parcimonie et intention.
6. **Imagerie esthétique** — Visuels cinématographiques, symétriques, apaisants. Pas typique pour les chaînes tech mais peut fonctionner pour certains sujets.
7. **Collage de design** — Mots, chiffres ou icônes entourant le sujet. Crée de l'énergie et de la densité.

### 3 types de composition

- **Symétrique** — Sujet principal centré, les deux côtés relativement équilibrés
- **Asymétrique (règle des tiers)** — Sujet décalé d'un côté (~1/3), l'espace restant rempli d'éléments visuels
- **Split A→B** — Écran divisé montrant une transformation, avant/après, ou un contraste

### Sélection des éléments graphiques

Quand on choisit un élément graphique/visuel, il doit représenter la boucle de désir d'une de ces quatre façons :
1. **État final** — Montrer ce qu'ils veulent (ex : capture PayPal avec des gains, plaque YouTube)
2. **Visualisation du processus** — Montrer la méthode/le processus qu'ils vont apprendre
3. **Avant → Après** — Montrer la transformation
4. **Anti-état / Point de douleur** — Rappeler la douleur qu'on résout

---

## Processus

### Étape 1 : Récupérer les informations et se préparer

**Informations acceptées en entrée :**

- **Titre de la vidéo** — obligatoire, sauf si un script est fourni
- **Script de la vidéo** — optionnel. S'il est fourni, le titre n'est pas nécessaire — extraire le sujet et l'angle du script directement
- **Idée de miniature** — optionnel. Si l'utilisateur a déjà une idée précise, l'utiliser comme base pour un des 4 concepts (ne pas l'ignorer)

Si l'utilisateur ne fournit que le titre, travailler uniquement avec ça. Ne pas demander le script ou une idée — s'ils veulent en fournir un, ils le feront d'eux-mêmes.

**Demander uniquement les éléments visuels spécifiques.** Avant de designer, demander s'il y a des logos, produits, outils ou captures d'écran à inclure. Ça prend 5 secondes et évite de gaspiller une génération.

**Choisir la photo la plus adaptée** dans `.claude/skills/miniature-youtube/assets/headshots/` en fonction de l'émotion qui correspond le mieux au concept. Si plusieurs photos sont disponibles, choisir l'expression la plus pertinente pour chaque concept. Si le dossier est vide, dire à l'utilisateur d'y ajouter une photo d'abord.

### Étape 1b : Rechercher des miniatures performantes existantes

Chercher sur YouTube des vidéos sur le même sujet qui ont déjà beaucoup de vues, et télécharger leurs miniatures comme inspiration de style. Ces exemples sont passés au script de génération via `--examples` pour que Gemini puisse étudier ce qui fonctionne déjà dans la niche.

```bash
python3 .claude/skills/miniature-youtube/scripts/search_examples.py \
  --query "{sujet de la vidéo}" \
  --top 5 \
  --min-views 10000
```

Ceci va :
1. Chercher sur YouTube via l'API Scrape Creators des vidéos correspondant au sujet
2. Trier les résultats par nombre de vues (du plus élevé au plus bas)
3. Télécharger les 5 meilleures miniatures dans `workspace/examples/`
4. Afficher un manifeste JSON avec les métadonnées (titre, vues, chaîne) pour chacune

**Examiner les exemples téléchargés** avec l'outil `Read` pour comprendre quels patterns visuels fonctionnent pour les vidéos performantes dans cette niche. Noter :
- Les patterns de composition courants (où vont les visages, où va le texte)
- Les palettes de couleurs dominantes
- Les styles de texte et le nombre de mots
- Si les visages ou les graphiques sont plus présents

Utiliser ces observations pour informer les 4 concepts à l'étape 2.

**Notes :**
- Nécessite `SCRAPECREATORS_API_KEY` dans `.env`
- Si l'API manque de crédits ou échoue, sauter cette étape — c'est un bonus, pas une obligation

### Étape 2 : Définir la boucle de désir, puis créer 4 prompts différents

**Avant de designer quoi que ce soit**, travailler la boucle de désir pour cette vidéo :
1. Quel désir cette vidéo déclenche-t-elle ? (argent, croissance, rapidité, capacité)
2. Quel point de douleur a le spectateur ?
3. Quelle solution/transformation la vidéo apporte-t-elle ?
4. Quelle est la boucle de curiosité ? ("Si je clique, est-ce que je vais ___ ?")

Puis en utilisant le Guide de Style et le Template de Prompt ci-dessous, créer **4 concepts de miniatures complètement différents**. Chacun doit prendre une approche visuelle vraiment différente — pas juste des changements de couleur. Varier sur ces dimensions :

- **Éléments visuels :** Objets, icônes, captures, accessoires différents — chacun représentant la boucle de désir différemment (état final vs processus vs avant/après vs point de douleur)
- **Traitement du texte :** Mots différents qui complètent (sans répéter) le titre, ou pas de texte du tout
- **Direction des couleurs :** Différentes combinaisons de couleurs — au moins un concept non-sombre pour se démarquer des concurrents
- **Direction pose/expression :** Différentes émotions correspondant au ressenti après avoir regardé la vidéo (confiant, excité, choqué, curieux)
- **Style de composition :** Différentes mises en page — essayer au moins un de chaque type de composition (symétrique, asymétrique, split A→B) sur les 4 concepts

Étiqueter chaque concept A, B, C, D. Décrire brièvement chaque concept à l'utilisateur avant de générer — inclure quel élément de boucle de désir chacun utilise.

Règles clés pour chaque prompt :
- Toujours décrire le placement de la personne explicitement ("un homme positionné sur le côté droit")
- Toujours spécifier la photo de référence ("utiliser la photo de référence attachée de la personne")
- Toujours spécifier une composition 16:9 et une scène réelle assombrie comme fond (jamais un vide noir uni)
- Décrire les éléments visuels avec un positionnement précis (haut-gauche, bas-gauche, centre-gauche)
- Décrire le texte avec le style de police, la couleur et la position
- **Ne jamais placer d'éléments importants dans le coin bas-droit** — l'horodatage YouTube couvre cette zone
- **Garder les éléments grands** — imaginer la miniature à 1/16ème de taille sur un iPhone. Si on ne peut pas le lire/voir, c'est trop petit

### Étape 2b : Récupérer les images de référence pour les concepts

Maintenant que les 4 concepts sont définis, récupérer les images de référence dont chacun a besoin. Cela se fait APRÈS la conception des concepts pour savoir exactement quels assets récupérer.

Basé sur les éléments visuels décrits dans chaque prompt, identifier quels logos, icônes, captures d'écran ou autres assets doivent être réels (pas hallucinés par Gemini). Ces images sont passées au script de génération via `--reference`.

**Quoi récupérer :**
- **Logos d'outils/produits** — Si la vidéo parle de Claude Code, Cursor, Make.com, OpenAI, etc., récupérer leurs logos officiels
- **Mascottes ou visuels de marque** — ex : le logo Claude d'Anthropic, le logo OpenAI, les icônes d'apps
- **Captures d'interface** — Si la vidéo montre un outil spécifique, un IDE, un tableau de bord
- **Icônes ou symboles pertinents** — Symboles API, extraits de code, logos de frameworks

**Comment récupérer :**
1. Utiliser `WebSearch` pour trouver la meilleure URL d'image
2. Utiliser `Bash` avec `curl` pour télécharger ET valider l'image en une étape :
   ```bash
   mkdir -p workspace/refs && \
   curl -sL "https://example.com/logo.png" -o "workspace/refs/logo.png" && \
   file workspace/refs/logo.png
   ```
3. **VÉRIFIER la sortie de `file` avant de continuer.** La commande `file` indique le vrai type de fichier :
   - **Bien :** `PNG image data`, `JPEG image data` → vraie image, continuer
   - **Mauvais :** `HTML document text`, `ASCII text` → le téléchargement a échoué. **Le supprimer et essayer une autre source.**

**Si un téléchargement retourne du HTML au lieu d'une image :**
- Essayer une URL source complètement différente
- Préférer ces sources fiables pour logos/icônes :
  - **Wikipedia/Wikimedia Commons** — les URLs directes fonctionnent généralement
  - **GitHub raw content** — les URLs `raw.githubusercontent.com` sont fiables
  - **Pages officielles de marque/presse** — ont souvent des liens de téléchargement directs

### Étape 3 : Générer les 4 miniatures

Lancer le script de génération **4 fois en parallèle** — un pour chaque concept. Passer les images de référence via `--reference` et les miniatures exemples (de l'étape 1b) via `--examples`.

```bash
python3 .claude/skills/miniature-youtube/scripts/generate_thumbnail.py \
  --headshot ".claude/skills/miniature-youtube/assets/headshots/{photo-choisie}" \
  --reference "workspace/refs/{ref1}.png" "workspace/refs/{ref2}.png" \
  --examples "workspace/examples/{slug}-1.jpg" "workspace/examples/{slug}-2.jpg" "workspace/examples/{slug}-3.jpg" \
  --prompt "{prompt concept A}" \
  --output "workspace/{date-du-jour}/miniatures/{slug-video}/a.png"
```

```bash
python3 .claude/skills/miniature-youtube/scripts/generate_thumbnail.py \
  --headshot ".claude/skills/miniature-youtube/assets/headshots/{photo-choisie}" \
  --reference "workspace/refs/{ref1}.png" "workspace/refs/{ref3}.png" \
  --examples "workspace/examples/{slug}-1.jpg" "workspace/examples/{slug}-2.jpg" "workspace/examples/{slug}-3.jpg" \
  --prompt "{prompt concept B}" \
  --output "workspace/{date-du-jour}/miniatures/{slug-video}/b.png"
```

```bash
python3 .claude/skills/miniature-youtube/scripts/generate_thumbnail.py \
  --headshot ".claude/skills/miniature-youtube/assets/headshots/{photo-choisie}" \
  --reference "workspace/refs/{ref2}.png" \
  --examples "workspace/examples/{slug}-1.jpg" "workspace/examples/{slug}-2.jpg" "workspace/examples/{slug}-3.jpg" \
  --prompt "{prompt concept C}" \
  --output "workspace/{date-du-jour}/miniatures/{slug-video}/c.png"
```

```bash
python3 .claude/skills/miniature-youtube/scripts/generate_thumbnail.py \
  --headshot ".claude/skills/miniature-youtube/assets/headshots/{photo-choisie}" \
  --reference "workspace/refs/{ref1}.png" \
  --examples "workspace/examples/{slug}-1.jpg" "workspace/examples/{slug}-2.jpg" "workspace/examples/{slug}-3.jpg" \
  --prompt "{prompt concept D}" \
  --output "workspace/{date-du-jour}/miniatures/{slug-video}/d.png"
```

**Lancer les 4 en parallèle** pour gagner du temps.

### Étape 4 : Créer la grille de comparaison

Après la génération des 4 miniatures, les assembler en une image de comparaison 2x2 :

```bash
python3 .claude/skills/miniature-youtube/scripts/combine_thumbnails.py \
  --images "workspace/{date-du-jour}/miniatures/{slug-video}/a.png" \
           "workspace/{date-du-jour}/miniatures/{slug-video}/b.png" \
           "workspace/{date-du-jour}/miniatures/{slug-video}/c.png" \
           "workspace/{date-du-jour}/miniatures/{slug-video}/d.png" \
  --output "workspace/{date-du-jour}/miniatures/{slug-video}/comparaison.png" \
  --labels "A" "B" "C" "D"
```

### Étape 5 : Présenter à l'utilisateur

Montrer la grille de comparaison et décrire chaque concept :
- **A :** {brève description du concept A}
- **B :** {brève description du concept B}
- **C :** {brève description du concept C}
- **D :** {brève description du concept D}

Demander quelle direction ils préfèrent, ou s'ils veulent mélanger des éléments de différentes options.

### Étape 6 : Itérer

Une fois que l'utilisateur choisit une direction (ex : "J'aime B mais avec les couleurs de D"), générer une version affinée en passant la miniature choisie comme image de référence :

```bash
python3 .claude/skills/miniature-youtube/scripts/generate_thumbnail.py \
  --headshot ".claude/skills/miniature-youtube/assets/headshots/{photo-choisie}" \
  --reference "workspace/{date-du-jour}/miniatures/{slug-video}/b.png" \
  --prompt "{prompt d'édition combinant les retours de l'utilisateur}" \
  --output "workspace/{date-du-jour}/miniatures/{slug-video}/v2.png"
```

Continuer avec v3, v4, etc. jusqu'à satisfaction.

---

## Guide de Style

**IMPORTANT :** Toujours lire `CLAUDE.md` à la racine du projet avant de créer les prompts. Il contient les préférences de style de l'utilisateur (couleurs, composition, ton visuel) qui doivent informer chaque miniature.

Le style par défaut est professionnel, à fort contraste, conçu pour se démarquer dans les résultats de recherche YouTube.

### Composition
- **Personne :** Côté droit du cadre, occupant ~40% de la largeur. Épaules ou taille vers le haut. Légèrement orienté vers la caméra ou vers les éléments visuels. Éclairage naturel et dramatique sur le visage.
- **Émotion du visage :** Doit correspondre au ressenti que le spectateur aurait en regardant la vidéo. Pour les petites chaînes, l'émotion > la reconnaissance. Toujours spécifier l'émotion explicitement dans les prompts.
- **Éléments visuels :** Côté gauche du cadre. Icônes d'apps, tableaux de bord, captures d'écran ou imagerie pertinente. Légèrement superposés pour la profondeur.
- **Texte (si présent) :** Gras, grand, lisible. Généralement en haut ou intégré dans la composition. Blanc sur fond sombre. Doit compléter (sans répéter) le titre de la vidéo.
- **Coin bas-droit :** Garder libre — l'horodatage YouTube couvre cette zone.
- **Nombre d'éléments :** Maximum 3 éléments distincts.
- **Test de taille :** Chaque élément doit être lisible à 320x180px (taille mobile). Dans le doute, aller plus grand.

### Fond
- **Jamais un vide noir uni.** Le fond doit être une scène réelle assombrie, un environnement ou un décor texturé — pas une couleur sombre uniforme. Penser au retouche cinématographique, pas aux aplats de couleur.
- Sombre et atmosphérique dans l'ensemble.
- Jamais lumineux, blanc ou pastel.
- Dégradé subtil, texture ou détail environnemental pour ajouter de la profondeur.
- Pas d'effets de lueur. Utiliser des reflets subtils et des éléments d'accentuation pour la profondeur.

### Palette de couleurs
- **Fond :** Scène réelle assombrie — sombre dans l'ensemble mais avec vraie texture et profondeur.
- **Couleurs d'accent :** Choisir des couleurs qui correspondent au sujet de la vidéo et créent du contraste visuel. Pas de couleur de marque fixe — choisir ce qui fait ressortir la miniature dans le feed.
- **Texte :** Blanc `#FFFFFF` par défaut pour presque tout le texte.
- **Fort contraste** entre les éléments de premier plan et le fond sombre.
- **Couleurs sémantiques :** Utiliser le vert pour représenter les résultats positifs et le rouge pour les négatifs.

### Typographie
- **Titres :** Gras, sans-serif lourd et moderne. Décrire comme "police sans-serif grasse, lourde et moderne" dans les prompts.
- **Texte d'accent :** Serif italique de poids moyen. Décrire comme "serif italique élégant" dans les prompts.
- Note : Gemini ne peut pas rendre des polices spécifiques. Décrire le *style* dans les prompts.

### Texte sur les miniatures
- Maximum 3-5 mots. Moins c'est mieux.
- Doit être lisible à 320x180px.
- Ne PAS superposer le texte sur le visage de la personne.
- **Doit compléter le titre, jamais le répéter.**
  - Bien : Titre = "Comment écrire un script percutant" → Texte miniature = "presque de la triche"
  - Mal : Titre = "Comment écrire un script percutant" → Texte miniature = "Guide d'écriture de script"
- Les grands chiffres ronds sont des aimants à attention — les utiliser quand c'est pertinent.

### Spécifications techniques
- **Format :** 16:9 (standard YouTube)
- **Résolution minimale :** 1280x720
- **Format de sortie :** PNG

---

## Template de Prompt

Utiliser ceci comme point de départ pour chacun des 4 concepts. Personnaliser fortement — chaque concept doit ressembler à une direction de design différente, pas à une légère variation.

```
Une miniature YouTube professionnelle en format 16:9.

IMAGES ATTACHÉES :
- Image 1 (photo) : Photo de référence de la personne à inclure. Utiliser sa ressemblance exacte.
{descriptions_images_référence}

PERSONNE :
Utiliser la ressemblance de la photo (Image 1). La placer sur le côté droit du cadre, occupant environ 40% de la largeur. La montrer de la taille ou des épaules vers le haut. Elle doit avoir un éclairage dramatique et naturel sur son visage avec le fond sombre derrière elle. Elle regarde [vers la caméra / légèrement vers les éléments de gauche]. Son expression est [confiant / excité / curieux / sérieux].

FOND :
Fond sombre, atmosphérique, cinématographique — PAS un vide noir uni. Utiliser une scène ou un environnement réel assombri correspondant au sujet de la vidéo. La scène doit ressembler à une photographie nocturne dramatique ou à un étalonnage cinématographique poussé — sombre dans l'ensemble mais avec de vrais détails environnementaux, de la texture et de la profondeur. Tons {direction_couleur}. Pas d'effets de lueur. Pas de fonds lumineux ou blancs.

ÉLÉMENTS VISUELS (côté gauche) :
{description_éléments_visuels}
Lors des références aux images attachées, être explicite : "Utiliser le [logo/capture/icône] de l'Image N comme [description de l'élément], placé en [position]."
Exemples :
- "Utiliser le logo Claude Code de l'Image 2, flottant en haut à gauche avec une ombre subtile"
- Deux icônes d'apps flottant en haut à gauche avec un symbole "+" entre elles
- Une capture d'écran de tableau de bord en bas à gauche, légèrement inclinée

TEXTE :
"{texte_miniature}" en texte blanc, gras et grand. Placé {position_texte}. Police sans-serif propre, lourde et moderne. Fort contraste sur le fond sombre. Doit être clairement lisible.

STYLE :
Professionnel, fort contraste, design épuré. Similaire aux meilleures miniatures de chaînes YouTube tech/business. Éclairage dramatique sur la personne. Profondeur subtile avec des éléments superposés. Soigné et moderne — pas encombré.
```

### Idées pour varier les 4 concepts

| Dimension | Concept A | Concept B | Concept C | Concept D |
|-----------|-----------|-----------|-----------|-----------|
| **Angle boucle de désir** | État final (montrer le résultat) | Processus (montrer la méthode) | Avant → Après (transformation) | Point de douleur (montrer le problème) |
| **Focus visuel** | Icônes + logo | Tableau de bord/données | Code/terminal | Maquette produit |
| **Texte** | Mot de ressenti percutant | Pas de texte (visuel seulement) | Grand chiffre ou montant en euros | Mot déclencheur de douleur |
| **Couleurs** | Sombre + accent chaud (orange, or) | Sombre + accent froid (bleu, cyan) | Sombre + rouge/magenta vif | Sombre + blanc/minimal + fort contraste |
| **Émotion de la personne** | Sourire confiant (succès) | Choqué/surpris (découverte) | Curieux, pointant (enseignement) | Sérieux, direct (autorité) |
| **Mise en page** | Asymétrique (règle des tiers) | Symétrique (centré) | Split A→B (transformation) | Minimal, beaucoup d'espace négatif |
| **Éléments d'accroche** | Visage + graphique + texte | Visage + grand chiffre | Visage + design collage | Graphique percutant + texte (sans visage) |

---

## Checklist de qualité

Vérifier après chaque génération :

### Qualité technique
- [ ] **La personne est reconnaissable** — visage clair, bien éclairé, non déformé
- [ ] **La personne est à droite** — correctement positionnée, ~40% du cadre
- [ ] **Le visage a une émotion claire** — correspond au ressenti de la vidéo
- [ ] **Le fond est sombre** — atmosphérique, pas lumineux ou distrayant
- [ ] **Les éléments visuels sont présents** — icônes, tableaux de bord ou autres éléments à gauche
- [ ] **Maximum 3 éléments** — pas trop encombré
- [ ] **Le texte est lisible** — lisible à 320x180px ?
- [ ] **Le texte ne chevauche pas le visage** — séparation nette
- [ ] **Bas-droit libre** — aucun élément important caché sous l'horodatage YouTube
- [ ] **Fort contraste** — les éléments de premier plan ressortent sur le fond
- [ ] **Format 16:9** — proportions correctes

### Vérification du parcours psychologique
- [ ] **Accroche visuelle** — est-ce que ça stopperait un scroll ? Est-ce que ça ressort dans un feed de miniatures concurrentes ?
- [ ] **Chasse à la valeur** — est-ce que la miniature donne envie de lire le titre ?
- [ ] **Validation visuelle** — après avoir lu le titre, est-ce que la miniature RENFORCE la promesse ?

### Vérification stratégique
- [ ] **Le texte complète le titre** — ajoute une nouvelle information ou émotion, ne répète pas le titre
- [ ] **La boucle de désir est claire** — les éléments visuels représentent l'état final, le processus, la transformation ou le point de douleur
- [ ] **L'émotion est intentionnelle** — l'expression du visage, les choix de couleurs et le texte servent tous la même direction émotionnelle

---

## Résolution de problèmes

| Problème | Solution |
|----------|----------|
| "Could not process image" lors de la lecture d'une référence téléchargée | Le fichier téléchargé est du HTML, pas une image — le site bloque le hotlinking. Lancer `file <chemin>` pour confirmer. Le supprimer et télécharger depuis une autre source. |
| search_examples.py "out of credits" ou "Invalid API key" | L'API Scrape Creators a besoin de crédits. Sauter l'étape 1b et générer sans `--examples`. |
| Aucune image retournée | Simplifier le prompt. Supprimer tout contenu potentiellement signalé. Réessayer. |
| La personne ne ressemble pas à la photo | Ajouter une instruction plus explicite : "Utiliser la ressemblance exacte de la photo de référence attachée." |
| Le texte est illisible ou déformé | Le rendu de texte de Gemini n'est pas parfait. Envisager de générer sans texte et de l'ajouter en post-production (Figma, Canva, etc.). |
| Mauvais format | Le script définit automatiquement le 16:9. Si le résultat semble incorrect, vérifier les dimensions du fichier sauvegardé. |
| Erreur API ou timeout | Vérifier que GEMINI_API_KEY est défini. Vérifier la connexion internet. Réessayer. |
| Une des 4 générations échoue | Les 3 autres sont sauvegardées. Relancer uniquement celle qui a échoué. |

---

## Format de sortie

Utiliser la date du jour (format AAAA-MM-JJ) pour le dossier de date. Chaque sujet de vidéo a son propre dossier sous `workspace/{date-du-jour}/miniatures/` :

```
workspace/{date-du-jour}/miniatures/{slug-video}/
  a.png
  b.png
  c.png
  d.png
  comparaison.png
  v2.png
  v3.png
```

Les scripts créent automatiquement les dossiers via `mkdir -p`.
