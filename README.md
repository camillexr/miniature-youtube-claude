# Miniature YouTube — Skill Claude Desktop

Génère des miniatures YouTube professionnelles directement depuis Claude Desktop. Produit 4 variations différentes en une fois + une grille de comparaison 2x2.

> Basé sur une version du travail de Tyler Germain, repris et modifié par Camille Roux pour l'adapter à son process.

---

## Prérequis

- Claude Desktop avec Claude Code activé
- Python 3.10+
- Clé API Gemini — gratuite sur https://aistudio.google.com/apikey
- Clé API ScrapeCreators — optionnel, pour s'inspirer des miniatures qui performent sur YouTube

---

## Installation

1. Télécharge ce dossier et décompresse-le sur ton ordi
2. Ouvre Claude Desktop et sélectionne ce dossier
3. Tape `/installation` — Claude s'occupe du reste

---

## Ce que fait `/installation`

- Installe les dépendances Python automatiquement
- Te pose quelques questions pour personnaliser le skill à ta chaîne
- Crée ton fichier de config `CLAUDE.md`
- Crée ton fichier `.env` et t'explique comment y ajouter tes clés API
- T'explique comment préparer tes photos de profil

---

## Utilisation

Une fois l'installation terminée, tape :

```
/miniature-youtube
```

Tu peux fournir :
- **Le titre de ta vidéo** (obligatoire, sauf si tu fournis un script)
- **Ton script** (optionnel — si fourni, le titre n'est pas nécessaire)
- **Une idée de miniature** si tu en as déjà une (optionnel)

Claude génère 4 concepts différents, les produit en parallèle et te présente une grille de comparaison. Tu choisis ta direction et itère jusqu'au résultat final.

---

## Licence

Basé sur MIT + Commons Clause. Utilisation et partage gratuit autorisés. Revente interdite.
