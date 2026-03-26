---
name: installation
description: Utilise ce skill quand l'utilisateur tape /installation, veut configurer le projet pour la première fois, installer les dépendances, ou paramétrer sa chaîne YouTube. C'est le point de départ obligatoire avant d'utiliser /miniature-youtube. Déclenche aussi si l'utilisateur dit "je veux commencer", "comment ça marche", "setup", "configurer" ou "je viens de télécharger le dossier".
---

# Installation & Onboarding

## Étape 1 : Vérifier et installer les dépendances

Vérifier que les dépendances Python sont installées :

```bash
pip install -q -r requirements.txt
```

Si ça échoue, essayer avec pip3 :

```bash
pip3 install -q -r requirements.txt
```

Informer l'utilisateur que les dépendances sont installées.

---

## Étape 2 : Onboarding de personnalisation

Copier le fichier exemple :

```bash
cp CLAUDE.md.example CLAUDE.md
```

Puis poser les questions suivantes **une par une** dans le chat, attendre la réponse de l'utilisateur avant de passer à la suivante :

1. **"Quelle est l'URL de ta chaîne YouTube ?"**
2. **"C'est quoi la thématique principale de ta chaîne ?"** (ex : tech, business, gaming, lifestyle...)
3. **"Décris tes miniatures qui ont le mieux performé - qu'est-ce qui les rend efficaces selon toi ?"** *(tape "passer" si tu n'as pas encore de chaîne YouTube)*
4. **"As-tu des couleurs, un style ou des règles visuelles spécifiques à respecter ?"**

Une fois toutes les réponses collectées, lire le fichier `CLAUDE.md.example`, le dupliquer en `CLAUDE.md`, puis remplacer chaque champ avec les réponses de l'utilisateur. Ne pas inventer de contenu — uniquement ce que l'utilisateur a fourni. Si une question a été passée, laisser le champ vide ou indiquer "à renseigner".

---

## Étape 3 : Clés API

Créer le fichier `.env` depuis l'exemple :

```bash
cp .env.example .env
```

Puis dire à l'utilisateur :

**"Le fichier `.env` a été créé. Tu dois maintenant y coller tes clés API.**

**Pour l'ouvrir :**
- Sur **Mac** : `Cmd + Shift + .` dans le Finder pour afficher les fichiers cachés, puis ouvre `.env`
- Sur **PC** : Dans l'explorateur de fichiers, coche "Éléments masqués" dans l'onglet Affichage, puis ouvre `.env`

**Clés à renseigner :**
- `GEMINI_API_KEY` — obligatoire, clé gratuite sur https://aistudio.google.com/apikey
- `SCRAPECREATORS_API_KEY` — optionnel, pour rechercher des miniatures existantes sur YouTube

Une fois tes clés ajoutées, reviens ici et dis-moi que c'est fait."**

Attendre la confirmation de l'utilisateur avant de continuer.

---

## Étape 4 : Photos de profil

Expliquer à l'utilisateur comment préparer ses photos :

**"Dépose tes photos dans `.claude/skills/miniature-youtube/assets/headshots/`**

**Pour l'ouvrir :**
- Sur **Mac** : `Cmd + Shift + .` dans le Finder pour afficher les fichiers cachés
- Sur **PC** : Dans l'explorateur de fichiers, coche "Éléments masqués" dans l'onglet Affichage

**Conseils pour de meilleures miniatures :**
- Dépose **plusieurs photos** avec des expressions différentes
- Nomme-les selon l'expression pour les retrouver facilement : `prenom-content.png`, `prenom-etonne.png`, `prenom-serieux.png`, `prenom-curieux.png`...
- Préfère un **fond transparent ou uni** qui contraste bien avec toi
- Photos en **bonne qualité et grande taille** — au moins 1000px de large
- Évite les photos floues ou trop sombres

Reviens ici quand tes photos sont ajoutées."**

Attendre la confirmation de l'utilisateur avant de continuer.

---

## Étape 5 : Terminer

Informer l'utilisateur que tout est prêt. Il peut maintenant taper :

```
/miniature-youtube
```

Et fournir :
- **Le titre de sa vidéo** (obligatoire)
- **Son script** (optionnel — mais si fourni, le titre n'est pas nécessaire)
- **Une idée de miniature** s'il en a déjà une (optionnel)
