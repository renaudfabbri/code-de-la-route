# Quiz – L'Essentiel du Code de la Route 2026 (A2)

Quiz interactif HTML autonome pour les stagiaires FLE de niveau **A2** du FJT-Tarbes.

**Source pédagogique :** infographie *L'Essentiel du Code de la Route 2026*.

L'infographie reste **consultable à tout moment** pendant les questions, via un panneau dépliable en haut de l'écran.

---

## 🎯 Aperçu

- **20 questions** à choix multiples (A / B / C / D)
- **4 thèmes** :
  - 🛡️ Équipements et documents obligatoires
  - 🚗 Limites de vitesse
  - 🚸 Comprendre les panneaux
  - 🍷 Alcool au volant et priorités
- **Infographie intégrée en base64** — accessible pendant tout le quiz, ouverte par défaut, pliable d'un clic
- Saisie obligatoire du **nom et prénom** avant de commencer
- **Feedback pédagogique immédiat** après chaque réponse (avec explication)
- **Score détaillé par thème** à la fin
- **Envoi automatique** des résultats à `r.fabbri@fjt-tarbes.fr` via `mailto:`
- 100 % responsive — optimisé mobile / tablette / desktop
- Aucune dépendance serveur, aucun cookie

## 🚀 Déploiement sur GitHub Pages

1. Créer un nouveau dépôt sur GitHub — par exemple : `quiz-code-route-a2`
2. Glisser-déposer `index.html` (et `README.md` si désiré) dans le dépôt
3. Dans **Settings → Pages**, sélectionner :
   - **Source** : `Deploy from a branch`
   - **Branch** : `main` · `/ (root)`
4. Sauvegarder. L'URL du quiz sera :
   `https://<votre-pseudo>.github.io/quiz-code-route-a2/`
5. Partager cette URL aux stagiaires (lien direct, QR code, ou intégration dans Lectio).

> ⚠️ Le fichier `index.html` fait environ **700 Ko** (l'infographie est intégrée en base64). Aucune image externe n'est nécessaire — tout le quiz tient dans ce seul fichier.

## 📧 Envoi des résultats

À la fin du quiz, le bouton **« Envoyer mes résultats au formateur »** ouvre l'application mail du stagiaire avec un message pré-rempli :

```
Sujet : [Quiz Code Route A2] Prénom Nom - XX%
Corps :
  Résultats du quiz - Code de la Route 2026 (A2)
  Source : infographie L'Essentiel du Code de la Route

  Apprenant : Prénom Nom
  Date : JJ/MM/AAAA
  Score global : X / 20 (XX%)

  Détail par thème :
    - Équipements et documents : X/5
    - Limites de vitesse        : X/5
    - Comprendre les panneaux   : X/6
    - Alcool et priorités       : X/4
```

Destinataire : **r.fabbri@fjt-tarbes.fr**

## 🛠️ Structure technique

| Fichier      | Rôle                                                      |
|--------------|-----------------------------------------------------------|
| `index.html` | Le quiz complet — un seul fichier autonome                |
| `build.py`   | Script de génération (réutilisable pour mises à jour)     |
| `README.md`  | Ce fichier                                                |

### Caractéristiques

- **HTML5 / CSS3 / JS vanilla** (pas de framework)
- **Polices** : Google Fonts (DM Sans + Playfair Display)
- **Palette** : bleu / bleu marine (module Code de la route)
- **Image** : intégrée en base64, optimisée à 900px de large
- **Distribution des bonnes réponses** : 5×A, 5×B, 5×C, 5×D — équilibrée et vérifiée
- **Pas de 3 bonnes réponses identiques consécutives**

## 🎓 Public visé

Stagiaires adultes en formation FLE, niveau A2 CECRL, contexte GRETA-Lectio.

## 📝 Pour régénérer le quiz

```bash
# Avoir l'image source dans le dossier (sous le nom Essentiel_Code_de_la_Route.png)
python3 build.py
```

Le script :
1. Redimensionne et recompresse l'image en JPEG 900px / qualité 85
2. Encode l'image en base64
3. Génère un plan ABCD équilibré et vérifié
4. Assemble le fichier `index.html` final

Pour modifier les questions, éditer la liste `RAW` dans `build.py`.

---

*Conçu pour le FJT-Tarbes · Renaud Fabbri · 2026*
