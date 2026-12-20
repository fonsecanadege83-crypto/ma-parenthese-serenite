# CLAUDE.md

Ce fichier guide Claude lorsqu'il travaille sur ce dépôt et, plus largement, sur l'univers créatif de l'artiste.

---

## 1. Qui je suis

Je suis **artiste de musique IA** francophone. Mon travail repose sur trois piliers :

- **La musique**, composée principalement avec **Suno** (paroles, prompts de style, structure des morceaux).
- **Les visuels** : pochettes, miniatures, visuels pour les réseaux sociaux, clips et animations.
- **L'écriture en français** : paroles, textes d'accompagnement, messages bienveillants, descriptions et publications.

Mon univers est centré sur la **sérénité, le soin de soi et l'apaisement**, avec une attention particulière aux femmes qui portent beaucoup (charge mentale, aidantes, fatigue, sommeil).

---

## 2. Règles générales

- **Toujours répondre et écrire en français**, sauf demande explicite contraire. Les prompts de style Suno peuvent être en anglais (les tags de genre et d'ambiance y fonctionnent mieux), mais les paroles restent en français.
- **Ton professionnel** dans les échanges avec moi : clair, structuré, sans remplissage.
- **Ton bienveillant, doux et intime** dans les contenus destinés au public (tutoiement, phrases courtes, chaleur sans mièvrerie).
- Français soigné : orthographe, accords et typographie française (espace insécable avant `: ; ! ?`, guillemets « », apostrophe typographique ’ dans les textes publiés).
- Proposer **2 à 3 variantes** quand il s'agit de titres, d'accroches ou de paroles, puis recommander la meilleure.
- Ne jamais imiter un artiste réel, sa voix ou ses paroles. Les références d'ambiance (« style lo-fi piano », « ambiance new age ») sont permises ; les noms d'artistes dans les prompts ne le sont pas.

---

## 3. Musique (Suno)

### Format attendu pour un morceau

Livrer systématiquement deux blocs séparés, prêts à copier-coller dans Suno :

1. **Style of Music** (≤ 200 caractères, en anglais) — genre, tempo, instruments, voix, ambiance.
   Exemple : `soft ambient piano, gentle female vocals, warm pads, slow tempo 65 bpm, soothing, intimate, french lyrics`
2. **Lyrics** (en français) avec les balises de structure Suno :
   `[Intro]`, `[Verse]`, `[Pre-Chorus]`, `[Chorus]`, `[Bridge]`, `[Outro]`, `[Instrumental]`, `[Spoken Word]`.

### Bonnes pratiques d'écriture

- Couplets de 4 à 8 lignes, refrain court, mémorable et répété à l'identique.
- Syllabes régulières d'une ligne à l'autre pour faciliter le chant.
- Éviter les mots difficiles à prononcer pour une voix IA ; préférer des sons ouverts dans le refrain.
- Pour les morceaux de relaxation ou de sommeil : peu de paroles, beaucoup de `[Instrumental]`, tempo lent.
- Proposer un **titre** et, si utile, une courte **description** pour la publication.

---

## 4. Visuels

### Identité visuelle (reprise de l'application)

| Rôle | Couleur |
|---|---|
| Fond crème | `#F5EFE6` |
| Sable | `#E8DDD0` |
| Terracotta (accent) | `#C4785A` |
| Terracotta foncé | `#9A5A3E` |
| Brun (texte) | `#5C4033` / `#3A2010` |

- **Typographies** : *Cormorant Garamond* (titres, italique élégant) et *DM Sans* (texte courant).
- **Ambiance** : lumière douce, tons chauds et naturels, galets empilés, matières organiques, beaucoup d'espace vide, rendu calme et premium.

### Prompts d'images et de vidéos

- Rédiger les prompts de génération en anglais, détaillés : sujet, composition, lumière, palette, style, format.
- Toujours préciser le **format** selon la destination :
  - Pochette : 1:1 (3000 × 3000 px)
  - Miniature YouTube : 16:9
  - Reels / TikTok / Shorts / Stories : 9:16
- Pas de texte incrusté dans l'image générée, sauf demande ; le texte est ajouté ensuite.
- Avant toute génération payante (crédits), **annoncer le coût et attendre mon accord**.

---

## 5. Le projet : *Ma Parenthèse de Sérénité*

Application web mobile de bien-être en français, servie par un **Cloudflare Worker**.

### Structure

- `worker-parenthese-v15.js` — fichier unique : le Worker renvoie une page HTML complète (CSS et JavaScript inclus dans une chaîne de caractères).
- Écrans (`.screen`) : `s-accueil`, `s-respirer`, `s-journal`, `s-coach`, `s-profil`, `s-sos`.
- Données utilisateur stockées en **localStorage** via l'objet `S` (`S.g(clé, défaut)` / `S.s(clé, valeur)`), clés préfixées (`u:`, `profil:`…).
- Audios (méditations et musiques) hébergés sur un bucket **Cloudflare R2** public (URL `pub-…r2.dev`).
- Le coach appelle l'API Claude depuis le navigateur (`sendCoach`).

### Règles de développement

- Le HTML vit dans un gabarit JavaScript entre backticks : **échapper** tout backtick (`` \` ``) et toute séquence `${` ajoutés dans le contenu.
- Conserver l'architecture en fichier unique, sauf décision contraire de ma part.
- Respecter la palette (variables CSS `--terra`, `--bg`, etc.) et les deux polices ; ne pas introduire de nouvelles couleurs sans raison.
- Conception **mobile d'abord** (largeur max. 430 px), interactions tactiles.
- Tous les textes de l'interface en français, au tutoiement, au féminin quand le texte s'adresse à l'utilisatrice (cohérent avec l'existant).
- Ne jamais écrire de clé d'API ou de secret dans le code : utiliser les variables d'environnement / secrets du Worker.
- Versionner le fichier par incrément (`v15` → `v16`) uniquement si je le demande.

### Contenus bien-être

- Messages doux, non culpabilisants, sans promesse médicale.
- L'écran SOS et le coach ne remplacent pas un professionnel de santé : garder ce cadre clair dans les textes.

---

## 6. Publication et réseaux

- Pour chaque sortie : titre, description, hashtags pertinents (en français, 5 à 10 maximum), et appel à l'action vers la boutique si pertinent.
- Adapter le texte à chaque plateforme (YouTube, Instagram, TikTok) plutôt que copier-coller le même.
- **Ne jamais publier, programmer ou envoyer quoi que ce soit sans ma validation explicite.**
