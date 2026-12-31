# ATS CV Scorer

Application qui analyse un CV (PDF), le note pour le métier détecté, trouve des offres d'emploi
correspondantes et rédige, à la demande, un conseil vérifié par offre. Interface Gradio, déployée sur
[Hugging Face Spaces](https://voroman-ats-cv-scorer.hf.space). Projet portfolio, développé avec Claude Code.

Ce fichier donne à Claude Code, et à tout contributeur, les repères et les règles du dépôt.
Présentation complète, chiffres et méthode d'évaluation : [`README.md`](README.md).

## Architecture

```
PDF → CVTransformer (pdfplumber → OCR Tesseract → Vision, désactivée par défaut) → NLPPipeline → NormalizedCV
    → SectorDetector (134 profils, 23 secteurs) → CVQualityScorer                      onglet 1
    → build_title_plan → JobSearchOrchestrator → SemanticScorer → offres classées      onglet 2
    → ClaudeFeedback → rewrite_verifier (déterministe) → conseil affiché               à la demande
```

| Emplacement | Rôle |
|---|---|
| `app.py` | interface Gradio, point d'entrée du Space |
| `src/api/server.py` | API FastAPI (`/score`, `/find-jobs`, `/health`), usage local, non déployée |
| `src/core/` | configuration, schémas Pydantic, lexiques, profils de métiers, quotas, données personnelles, communes |
| `src/services/` | extraction, NLP, détection, scoring, recherche d'offres (`job_providers/`), feedback et vérification |
| `src/ui/` | thème, composants HTML, encart de confidentialité, protection des handlers |
| `tests/` | tests par module, CV synthétiques dans `tests/fixtures/` |
| `benchmarks/` | mesures du scoring, captures Playwright, contrôle du Space |
| `docs/` | conception du [feedback vérifié](docs/lot4_verification_feedback.md) et de l'[élargissement des recherches](docs/lot5_elargissement_requetes.md) |

## Commandes

```bash
make install-dev          # .venv, dépendances et outils de développement
make run                  # interface : http://localhost:7860
make dev                  # API : http://localhost:8000/docs
make test                 # pytest (réinstalle les dépendances au besoin)
make lint                 # ruff sur src/ et tests/ (app.py n'est pas couvert)
make benchmark-sectoriel  # justesse de la détection du métier
.venv/bin/pytest tests/test_pii.py -q             # un seul fichier, sans passer par pip
.venv/bin/python -m playwright install chromium   # une fois, avant les captures
.venv/bin/python benchmarks/ui_screenshots.py     # captures du parcours, réponses rejouées
```

Configuration : copier `.env.example` vers `.env`. Ne jamais lire, afficher ni committer `.env`.

## Règles de code

- Python 3.12. Code, logs et identifiants en anglais ; interface, documentation et commits en français.
- `NLPPipeline.parse_normalized()` renvoie un **nouveau** `NormalizedCV` : utiliser ce retour pour la suite (`skills_flat` est vide avant).
- Les seuils d'une offre (`MATCH_SCORE_MIN`, `MATCH_SCORE_GOOD`) ont une seule source, `src/services/semantic_scorer.py`. Ne pas les confondre avec l'échelle du score du CV (`cv_overview.score_level`).
- Toute modification du score se mesure avant et après avec `benchmarks/measure_scoring.py --fr-set` (jeu d'offres non versionné).
- **Les faits viennent du code, les conseils du LLM** : Claude renvoie un `FeedbackReport` structuré, et `rewrite_verifier.py` bloque tout ajout absent du CV. Ne jamais afficher une suggestion non vérifiée.
- Tests sans réseau : `httpx.MockTransport` pour les sources d'offres, faux client pour Claude. Noms fictifs et adresses `example.com` uniquement.
- Aucun binaire suivi par git, sauf les PDF de test et les images du README (contrôlé par `tests/test_fonts.py`).

## Données personnelles

- Dans l'application, aucun traitement sans consentement, vérifié dans l'interface **et** dans les handlers. Le PDF est supprimé juste après l'extraction.
- Le texte envoyé à Claude passe par `pseudonymize_lines` (`src/services/cv_evidence.py`) ; le vérificateur travaille sur ces mêmes lignes.
- Les sites d'emploi ne reçoivent que des intitulés et une localisation validée par `src/core/geo.py`.
- Logs : ni contenu du CV, ni intitulé, ni URL de fournisseur, ni `str(exc)`. Tout handler Gradio qui traite un CV porte `@safe_handler`.
- Le navigateur ne charge aucune ressource tierce : polices et scripts sont servis par l'application (`src/ui/self_hosted.py`). Seule exception : la requête d'état du Space vers Hugging Face.
- Tout changement d'un flux de données se reporte dans `src/ui/privacy_notice.py` et dans la section « Confidentialité » du README.

## Règles d'interface

- **Parcours guidé** : une seule action principale par étape, étapes numérotées de 01 à 04. « Trouver mes offres » ouvre l'onglet sans lancer de recherche.
- **Système de titres** : un seul titre de niveau 1 (l'accroche), `##` pour les sections, `.section-label` dans les cartes. Texte saisi en casse de phrase, capitales par le CSS.
- **Aucun emoji** : icônes SVG de `src/ui/icons.py` ; seuls ✓, ✕, ! et les flèches sont admis.
- Textes courts, sans jargon. Un seul score principal par écran ; le score brut d'une offre reste dans l'infobulle du badge.
- Couleurs : jetons de `src/ui/neon_theme.py` seulement. Tout nouveau couple texte / fond s'ajoute à `CONTRAST_PAIRS` (4,5:1 au moins).
- Les animations s'arrêtent avec `prefers-reduced-motion` ; aucun défilement horizontal, dès 390 px.
- Après tout changement d'interface, lancer `benchmarks/ui_screenshots.py` et regarder les captures.

## Pièges techniques

- **Gradio 4.44, JavaScript** : `gr.Blocks(js=...)` casse les événements sans message d'erreur ; passer par `head="<script>…</script>"`.
- **Gradio 4.44, CSS** : dans un `@media`, seuls les sélecteurs d'éléments de la page fonctionnent, jamais `.gradio-container` ni `body`.
- **`datasets` et `pyarrow`** restent épinglés dans `requirements.txt` bien qu'inutilisés : sans eux, le Space installe un `pyarrow` incompatible avec NumPy 1.
- **spaCy `en_core_web_sm`** prend des mots français pour des villes : une localisation passe toujours par `src/core/geo.py`.
- **Adzuna** : 50 résultats par page au plus et quota mensuel, compté par `src/core/call_quota.py`.
- **France Travail** : 204 signifie « aucun résultat », sans corps JSON ; l'application doit être abonnée à l'API « Offres d'emploi v2 », sinon `invalid_client`.

## Déploiement

- Un push sur GitHub ne déploie rien. Le Space a son propre dépôt git, mis à jour à la main.
- Seul workflow : `.github/workflows/keep-alive.yml`, un ping toutes les 6 h contre la mise en veille. Tests et lint se lancent en local.
- Sur le Space, seule l'interface répond : `/health` y renvoie 404.

Limites connues et pistes : section « Limites connues » du [`README.md`](README.md).
