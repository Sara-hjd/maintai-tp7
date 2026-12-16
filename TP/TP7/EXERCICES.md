# Exercices · Séance 9 · Intégrer, déployer, surveiller

**Nom :** Sara Hajdaoui  ·  Dépôt personnel : https://github.com/Sara-hjd/maintai-tp7  ·  Branche `exos`, dans `TP/TP7`.

> Pour chaque exercice : **(a) Prédiction**, écrite avant d'exécuter ; **(b) Sorties**, collées ; **(c) Écart** entre
> prédiction et mesure, et pourquoi. Machine : macOS, Docker Desktop 29.8, Python 3.11.
> Sur ce PC, les ports 8000 et 8501 sont pris : l'API Docker répond sur **8010**, l'interface sur **8511**
> (fichier `compose.local.yaml`, hors dépôt). La clé API de démonstration est `demo-tp7`.

---

## Prédictions (écrites avant toute exécution)

**Ex. 1.** Chaque variante diffère du `ci.yml` correct par une seule ligne.

| Variante | Ligne fausse | Ce que montrera l'onglet « Actions » | Test de `test_ci.py` qui échouera |
|---|---|---|---|
| A | l. 16 : `working-directory: TP/tp7` (minuscules) | job `test` : checkout et setup-python verts, puis la 1ʳᵉ étape `run` (`pip install`) rouge : dossier `TP/tp7` introuvable (Linux distingue les majuscules) ; étapes suivantes et job `image` *skipped* | `test_workflow_works_in_the_project_folder` |
| B | l. 42 manquante : `needs: test` | les deux jobs démarrent **en même temps** ; tout vert (les tests du sprint 2 passent) | `test_image_is_built_only_after_green_tests` (KeyError `needs`) |
| C | l. 51 : `if: startsWith(github.ref, 'refs/heads/v')` | sur la PR : tout vert, « Publier l'image » *skipped* comme d'habitude | `test_image_is_published_only_for_version_tags_without_a_written_password` |
| D | l. 33 : une **tabulation** avant `- run: python -m pytest` | aucun job : « Invalid workflow file », erreur YAML, le run échoue tout de suite | les 5 tests qui lisent `ci.yml` (erreur YAML `found character '\t'`) ; seul `test_deploy_compose_pulls_the_published_image` passe |

PR d'apparence normale : **B et C** (le run est vert). Le jour d'un tag `v*` : avec **C**, la condition est fausse
(`refs/tags/v0.5.0` ne commence pas par `refs/heads/v`) : l'image **n'est jamais publiée**, sans aucun rouge ; on s'en
aperçoit au déploiement (`manifest unknown`). Avec **B**, le job `image` n'attend pas les tests : une image peut être
**publiée alors que les tests sont rouges**. La plus dangereuse est **B** : elle met en service du code non testé ;
C, au pire, ne publie rien (l'ancienne version continue de tourner).

**Ex. 2.** Entraînement : moyenne 59,8 °C, σ = 10 °C. 50 normaux (moyenne ≈ 59,8) puis k chauds (moyenne ≈ 74,8) :
moyenne reçue ≈ 59,8 + 15k/(50+k), donc **écart(k) = 1,5k / (50+k)**. Alarme si écart > 0,5 ⇔ 1,5k > 25 + 0,5k ⇔ k > 25 :
**k = 26** (k = 25 donne exactement 0,50, et la règle est « > »). Avec 500 normaux : 1,5k > 250 + 0,5k ⇔ **k = 251**.

**Ex. 3.** 200 normaux puis 40 chauds (+15 °C) ; écart ≈ 1,5 × (part de chauds dans la fenêtre) :
tout le journal 40/240 → **0,25** ; `--last 100` 40/100 → **0,60** ; `--last 50` 40/50 → **1,20** ;
`--last 30` (que des chauds) → **1,50**. Classement : 30 > 50 > 100 > tout le journal ; seul « tout le journal » reste sous 0,5.

**Ex. 4.** `tests/test_api.py::test_health` échouera : il compare **toute** la réponse à
`{"status": "ok", "model_loaded": True}` ; un champ de plus rend l'égalité fausse. Après le retour à v0.5.0,
`/health` répond `{"status":"ok","model_loaded":true}`, **sans** `version` : c'est l'ancienne image qui tourne.

**Ex. 5.** Deux erreurs invisibles pour pytest : (1) une commande `CMD` fausse dans le Dockerfile (module mal nommé) ;
(2) une bibliothèque oubliée dans `requirements-docker.txt` (pytest utilise `requirements.txt`, pas celui de l'image).
Avec `maintai.main:app`, pytest restera **vert** (50 passed) ; en CI, le test de fumée échouera à l'attente de `/health`,
car uvicorn s'arrête au démarrage (`Could not import module "maintai.main"`), et l'image ne sera pas publiée.

**Ex. 6.** Le maximum sera **loin** de la moyenne : moyenne ≈ 2 ms, maximum de l'ordre de 10 à 50 ms. La plus lente sera
la **première** prédiction (premiers appels à pandas et scikit-learn, mise en cache, allocations).

**Ex. 7.** La préproduction révèle ce que la CI ne voit pas : (1) l'image publiée réellement téléchargée de ghcr.io
démarre-t-elle avec un vrai `.env` et le vrai modèle monté ? (2) le réseau (port, pare-feu, autre PC) et le comportement
sur des relevés réels (latence, dérive). Les quatre critères passeront. La production n'est **pas** interrompue pendant
les essais (autre machine) ; seulement quelques secondes au moment de la bascule.

**Ex. 8.** Trois explications d'une hausse des alertes la nuit, et le chiffre qui confirmerait chacune :
(1) la machine chauffe vraiment (usure, refroidissement) → la moyenne horaire de `temperature_c` **et** de
`vibration_mm_s` monte ensemble ; (2) le capteur de température dérive ou se décale → seule `temperature_c` monte,
d'un coup (marche) ou en rampe régulière, les autres capteurs restent au niveau du jour ;
(3) la nuit, la machine change de régime (charge plus forte) → `load_pct` moyen plus élevé la nuit.

---
## Exercice 1 · La CI en panne

**(a)** Voir le tableau des prédictions. Pour trouver la ligne fausse : `diff variantes/ci_A.yml variantes/ci_B.yml`
(chaque variante est le `ci.yml` correct avec une seule ligne changée).

**(b)** Chaque variante copiée à la place de `.github/workflows/ci.yml`, puis `python -m pytest tests/test_ci.py` :

```
===== Variante A
E           AssertionError: assert 'TP/tp7' == 'TP/TP7'
FAILED tests/test_ci.py::test_workflow_works_in_the_project_folder - Assertio...
1 failed, 5 passed in 0.05s
===== Variante B
E       KeyError: 'needs'
FAILED tests/test_ci.py::test_image_is_built_only_after_green_tests - KeyErro...
1 failed, 5 passed in 0.05s
===== Variante C
tests/test_ci.py:54: AssertionError        (assert "refs/tags/v" in push["if"])
FAILED tests/test_ci.py::test_image_is_published_only_for_version_tags_without_a_written_password
1 failed, 5 passed in 0.05s
===== Variante D
E       yaml.scanner.ScannerError: while scanning for the next token
E       found character '\t' that cannot start any token
E         in "<unicode string>", line 33, column 1:
FAILED tests/test_ci.py::test_workflow_runs_on_push_and_pull_request - yaml.s...
FAILED tests/test_ci.py::test_workflow_works_in_the_project_folder - yaml.sca...
FAILED tests/test_ci.py::test_workflow_lints_tests_and_builds_the_image - yam...
FAILED tests/test_ci.py::test_image_is_built_only_after_green_tests - yaml.sc...
FAILED tests/test_ci.py::test_image_is_published_only_for_version_tags_without_a_written_password
5 failed, 1 passed in 0.23s
```

Variante poussée avec une pull request : **(à compléter : lien de la PR et du run, voir plus bas)**.

**(c)** Les deux PR d'apparence normale sont **B** et **C** : leur run est vert, car seul `pytest` *sur nos PC*
(avec `test_ci.py`) voit l'erreur ; GitHub, lui, exécute le fichier tel quel sans le juger.
- **C** (`refs/heads/v`) : sur une PR, « Publier l'image » est *skipped*, comme avec le bon fichier. Le jour d'un tag,
  `github.ref` vaut `refs/tags/v0.5.0` : la condition est encore fausse, l'étape encore *skipped*, le run vert…
  et **aucune image n'est publiée**. On le découvre au déploiement (`docker compose up` : `manifest unknown`).
- **B** (sans `needs`) : `test` et `image` démarrent en parallèle. Le jour d'un tag, l'image est **publiée même si
  les tests échouent** : une version cassée part sur ghcr.io avec un tag qui inspire confiance.

**La plus dangereuse un jour de tag : B.** C ne publie rien (la production reste sur l'ancienne version, testée) ;
B publie du code non vérifié. A et D, elles, se voient tout de suite (run rouge ou invalide).

**Écart avec la prédiction :** aucun. Les quatre lignes et les tests en échec étaient ceux prévus ; pour D, un seul
test survit (`test_deploy_compose_pulls_the_published_image`), car il lit `deploy/compose.yaml` et non `ci.yml`.

---

## Exercice 2 · Combien de relevés chauds pour l'alarme ?

**(a)** μ = 59,8 °C, σ = 10 °C (vérifié : `entraînement : moyenne 59.80  écart-type 10.00`).
Avec 50 normaux (moyenne ≈ μ) et k relevés à +15 °C (moyenne ≈ μ + 15) :

  moyenne reçue = μ + 15k/(50+k)  ⇒  **écart(k) = (15k/(50+k)) / 10 = 1,5k/(50+k)**

Alarme si écart > 0,5 ⇔ 1,5k > 0,5(50+k) ⇔ k > 25 ⇒ **k = 26**.

**(b)** Journal vidé (`rm logs/predictions.jsonl`) avant chaque essai, puis
`simulate --n 50` et `simulate --n k --hotter 15 --seed 2`, puis `drift` :

```
== k=26
26 relevés envoyés à http://localhost:8010 : 7 alertes
76 relevés reçus, comparés à 5000 relevés d'entraînement
  temperature_c    écart  0.52   DÉRIVE
Dérive sur : temperature_c. Vérifiez les capteurs, puis réentraînez si besoin.     code de sortie : 1
== k=25
25 relevés envoyés à http://localhost:8010 : 12 alertes
75 relevés reçus, comparés à 5000 relevés d'entraînement
  temperature_c    écart  0.49   ok                                                code de sortie : 0
```

**(c) D'où vient l'écart entre formule et mesure ?** La formule suppose que les 50 normaux ont exactement la moyenne
59,8 et les chauds exactement 74,8. En réalité ce sont des **échantillons** :

```
50 normaux seed 1 : moyenne 59.64        (0,16 °C de moins que prévu)
k=25 chauds seed 2 : moyenne 74.91       k=26 : 75.21   (un peu plus que 74,8)
```

Formule : écart(25) = 0,500 et écart(26) = 0,513. Mesure : 0,49 et 0,52 (calcul exact : 0,493 et 0,517). Les deux
erreurs d'échantillonnage se compensent presque : ici le seuil tombe pile sur k = 26. Avec d'autres graines il
pourrait tomber sur 24 ou 28 : le bruit d'une moyenne de n relevés est σ/√n ≈ 10/√50 ≈ 1,4 °C, soit 0,14 σ.

**Avec 500 relevés normaux :** formule 1,5k > 0,5(500+k) ⇒ k > 250 ⇒ **k = 251** ; mesuré (mêmes graines,
mêmes fonctions que `drift`) : **k = 258** (écart 0,502). Écart de 7 relevés, pour la même raison (moyenne de
l'échantillon normal un peu sous 59,8).

**Conclusion.** Sur tout le journal, l'alarme dépend de l'**historique** : plus il y a de relevés normaux anciens,
plus il faut de relevés chauds pour la déclencher (26 après 50 normaux, ~250 après 500). Une machine qui tourne
depuis des mois ne déclenchera jamais l'alarme à temps : il faut comparer une **fenêtre récente** (exercice 3).

---

## Exercice 3 · Une fenêtre récente

Code ajouté dans `maintai/drift.py` :

```python
    p.add_argument("--last", type=int, default=None, metavar="N",
                   help="ne comparer que les N derniers relevés reçus (défaut : tout le journal)")
    ...
    current = load_predictions(settings.predictions_log)
    if args.last:
        current = current.tail(args.last)       # le journal est dans l'ordre d'arrivée
```

Test ajouté dans `tests/test_monitoring.py` :

```python
def test_drift_on_the_last_readings_only(settings_env):
    """200 normaux puis 40 chauds : noyés dans tout le journal, visibles dans les 40 derniers."""
    ...
    assert drift_main() == 0                    # écart ≈ 0,25 sur tout le journal
    assert drift_main(["--last", "40"]) == 1    # écart ≈ 1,5 sur les 40 derniers
```

```
$ python -m pytest -q tests/test_monitoring.py
7 passed in 6.79s
```

**(a) Classement prévu** (écart ≈ 1,5 × part des chauds dans la fenêtre) : `--last 30` (1,50) > `--last 50` (1,20)
> `--last 100` (0,60) > tout le journal (0,25).

**(b) Mesure** (journal vidé, `simulate --n 200`, puis `simulate --n 40 --hotter 15 --seed 2`) :

```
200 relevés envoyés à http://localhost:8010 : 26 alertes
40 relevés envoyés à http://localhost:8010 : 13 alertes
```

| Fenêtre | Relevés | Prévu | Mesuré | Résultat | Code |
|---|---|---|---|---|---|
| tout le journal | 240 | 0,25 | **0,21** | ok | 0 |
| `--last 100` | 100 | 0,60 | **0,59** | DÉRIVE | 1 |
| `--last 50` | 50 | 1,20 | **1,19** | DÉRIVE | 1 |
| `--last 30` | 30 | 1,50 | **1,53** | DÉRIVE | 1 |

Écart avec la prédiction : le classement est exact. L'écart le plus grand est sur tout le journal (0,21 au lieu de
0,25) : les 200 normaux ont une moyenne de 59,26 °C, 0,54 °C sous 59,8 ; ce biais pèse sur 200/240 du journal. Dans
les petites fenêtres il compte moins, et les 40 chauds (moyenne 75,04) donnent même un peu plus que prévu (1,53).

**(c) Une machine qui envoie un relevé par minute.** Je choisirais **N = 60** (la dernière heure), et jamais moins
de 30 (`MIN_ROWS`).
- **Pour une petite fenêtre :** la dérive est vue **vite**. Avec N = 60, une machine 15 °C plus chaude déclenche
  l'alarme en ≈ 20 minutes (il faut que les chauds dépassent 1/3 de la fenêtre) ; sur tout le journal d'un mois
  (43 200 relevés), il faudrait des semaines.
- **Pour une grande fenêtre :** la moyenne est plus **stable** (bruit σ/√N : 0,18 σ pour N = 30, 0,05 σ pour
  N = 500), donc moins de fausses alarmes dues à un pic isolé ou à un cycle normal (démarrage, nuit/jour).
  Une fenêtre d'une journée (1 440) couvre un cycle complet jour/nuit.

Compromis : deux fenêtres, une courte (1 h) pour réagir vite, une longue (24 h) pour confirmer.

---
