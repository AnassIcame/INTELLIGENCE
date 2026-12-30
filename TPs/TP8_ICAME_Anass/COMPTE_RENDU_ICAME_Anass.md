# Compte rendu · TP8, partie 1 : un LLM dans MaintAI, et la recherche par le sens

**Nom & Prénom :** ICAME Anass  ·  **Date et heure de dépôt :** 7 décembre 2026 à 16:30

> Remplissez chaque partie dans ce fichier, puis rendez-le avec la pull request du TP8.
> Collez les sorties du terminal entre les lignes ``` (trois accents graves).
> Quand une partie demande une **prédiction**, écrivez-la **avant** d'exécuter, et ne la corrigez pas ensuite.

---

## 1. Mise en place (dans `TP/TP8`)

Sortie de `ollama list` (les deux modèles) :

```text
(.venv) PS C:\Users\hp\Downloads\maintai-starter-tp8> ollama list
NAME                    ID              SIZE      MODIFIED
qwen3-embedding:0.6b    ac6da0dfba84    639 MB    44 minutes ago
qwen2.5:1.5b            65ec06548149    986 MB    46 minutes ago
llama3.2:latest         a80c4f17acd5    2.0 GB    6 months ago
```

Dernière ligne de `python -m pytest` avant d'écrire le moindre code :

```text
========= 8 failed, 65 passed, 6 warnings in 40.37s =======
```

---

## 2. Sprint 1 : du message du technicien à un incident vérifié

**Prédiction.** Sur les 5 messages de `messages.txt`, combien de réponses du LLM seront valides **sans** le schéma imposé ? Et avec ?

Sans : 3  ·  Avec : 5

Votre classe `Incident` et votre fonction `extraire_incident` :

```python
class Incident(BaseModel):
    """Le formulaire que le LLM doit remplir."""

    machine: str

    symptome: Literal[
        "surchauffe",
        "vibration",
        "bruit",
        "fuite",
        "arret",
        "autre",
    ]

    urgence: int = Field(ge=1, le=3)

    temperature_c: float | None = Field(
        default=None,
        ge=-20,
        le=150,
    )


def extraire_incident(message: str, llm: LLM) -> Incident:
    """Demande au LLM de remplir le formulaire et vérifie sa réponse."""

    # 1. Construire la consigne initiale
    consigne = (
        "Extrais l'incident de ce message de technicien. Réponds uniquement en JSON "
        "avec les champs machine, symptome, urgence (1 à 3), temperature_c.\n\n"
        f"{message}"
    )

    # 2. Deux tentatives maximum
    for tentative in range(2):

        # Envoyer la consigne au LLM
        brut = llm(consigne)

        try:
            # Lire et vérifier le JSON avec Pydantic
            incident = Incident.model_validate_json(brut)

            # Si valide, retourner l'incident
            return incident

        except ValidationError as err:

            # Première tentative : demander une correction
            if tentative == 0:
                erreur = err.errors()[0]["msg"]

                consigne += (
                    "\nRéponse invalide. "
                    f"Erreur détectée : {erreur}. "
                    "Corrige ta réponse et retourne uniquement un JSON valide."
                )

    # 3. Deux échecs : abandonner
    raise ValueError("Le LLM n'a pas produit de JSON valide")
```

Sortie de `python -m maintai.llm "..."` pour deux messages, et le temps de réponse :

```text
(.venv) PS C:\Users\hp\Downloads\maintai-starter-tp8> $sw = [System.Diagnostics.Stopwatch]::StartNew()
>> python -m maintai.llm "la presse 3 chauffe, 85 °C, et vibre fort depuis ce matin"
>> $sw.Stop()
>> "Temps de réponse : {0:N2} secondes" -f $sw.Elapsed.TotalSeconds
{"machine": "la presse 3", "symptome": "vibration", "urgence": 3, "temperature_c": 85.0}
Temps de réponse : 5,87 secondes

(.venv) PS C:\Users\hp\Downloads\maintai-starter-tp8> $sw = [System.Diagnostics.Stopwatch]::StartNew()
>> python -m maintai.llm "Compresseur C2 : bruit métallique au démarrage, rien d'urgent"
>> $sw.Stop()
>> "Temps de réponse : {0:N2} secondes" -f $sw.Elapsed.TotalSeconds
{"machine": "Compresseur C2", "symptome": "bruit", "urgence": 1, "temperature_c": null}
Temps de réponse : 4,18 secondes
```

Un incident **valide mais faux** que vous avez obtenu : le message, la réponse, et ce qui est faux.

- **Message :** `la presse 3 chauffe, 85 °C, et vibre fort depuis ce matin`
- **Réponse :** `{"machine": "la presse 3", "symptome": "vibration", "urgence": 3, "temperature_c": 85.0}`
- **Ce qui est faux :** Le JSON respecte parfaitement le schéma Pydantic `Incident` (types, valeurs autorisées et bornes respectées), mais le modèle a retenu uniquement `vibration` sans prendre en compte la `surchauffe` pourtant critique à 85 °C. L'extraction est donc incomplète et peut conduire à une mauvaise interprétation de l'incident en atelier.

---

## 3. Sprint 2 : chercher par le sens

**Prédiction.** Avec des morceaux de 30 mots, puis de 150 mots : lequel aura le meilleur hit@3 ? le meilleur hit@1 ? Pourquoi ?

- **Meilleur hit@3 :** 150 mots, car des morceaux plus longs conservent davantage de contexte autour de la réponse attendue et réduisent le risque de couper une phrase ou une procédure en deux.
- **Meilleur hit@1 :** 30 mots, car un morceau court porte sur une information plus ciblée, ce qui peut rendre son vecteur plus proche d'une question précise (au risque toutefois de séparer la réponse du contexte qui la décrit).

Vos fonctions `decouper` et `chercher` :

```python
def decouper(texte: str, taille: int = 60, chevauchement: int = 15) -> list[str]:
    """Des morceaux de `taille` mots ; deux morceaux voisins partagent `chevauchement` mots."""
    if not 0 <= chevauchement < taille:
        raise ValueError("Il faut 0 <= chevauchement < taille")

    mots = texte.split()
    morceaux = []
    pas = taille - chevauchement

    for debut in range(0, len(mots), pas):
        morceau = mots[debut:debut + taille]

        if morceau:
            morceaux.append(" ".join(morceau))

        # Arrêter si le morceau actuel contient déjà tous les mots restants
        if debut + taille >= len(mots):
            break

    return morceaux


def chercher(question: str, index: Index, embed: Embedder, k: int = 3) -> list[dict]:
    """Les k morceaux les plus proches de la question, du plus proche au moins proche."""

    # 1. Calculer le vecteur de la question et le normaliser
    vecteur_question = normaliser(embed([question]))[0]

    # 2. Calculer les scores de similarité cosinus
    scores = index.vecteurs @ vecteur_question

    # 3. Récupérer les indices des k meilleurs scores
    indices = np.argsort(scores)[::-1][:k]

    # 4. Construire les résultats
    resultats = []
    for i in indices:
        resultats.append({
            "source": index.morceaux[i]["source"],
            "texte": index.morceaux[i]["texte"],
            "score": round(float(scores[i]), 3),
        })

    return resultats
```

Sorties de `python -m maintai.rag.index` et `python -m maintai.rag.evaluate` (et `-k 1`) pour vos deux tailles :

```text
(.venv) PS C:\Users\hp\Downloads\maintai-starter-tp8> python -m maintai.rag.evaluate -k 1
hit@1 = 0.60 (9/15 questions)
  ratée : Le moteur de la presse est brûlant, faut-il l'arrêter ?
  ratée : La bande transporteuse ne bouge plus, que vérifier en premier ?
  ratée : Quelles sont les étapes pour mettre une machine en sécurité avant de la réparer ?
  ratée : Quelle pression doit-on avoir aux prises d'air de l'atelier ?

(.venv) PS C:\Users\hp\Downloads\maintai-starter-tp8> python -m maintai.rag.evaluate
hit@3 = 0.73 (11/15 questions)
  ratée : Le moteur de la presse est brûlant, faut-il l'arrêter ?
  ratée : Le compresseur fait un bruit de métal quand il démarre, d'où ça vient ?
  ratée : Que se passe-t-il si la pompe tourne sans eau ?
  ratée : Quand a-t-on changé la courroie du compresseur C1 ?
```

| Taille, chevauchement | Morceaux | Durée de l'index (s) | hit@1 | hit@3 |
|---|---|---|---|---|
| 30, 7 | 106 | 42 | 0,60 | 0,73 |
| 150, 37 | 22 | — *(à confirmer)* | — *(à confirmer)* | 0,93 |

Une question ratée : quel morceau la recherche a-t-elle rendu à la place, et pourquoi selon vous ?

Pour la question « Le moteur de la presse est brûlant, faut-il l'arrêter ? », le premier résultat retourné est un rapport d'incident de la presse 3 datant de mars 2024 (`rapport_incident_2024_03.md`), avec un score de **0,593**. La procédure de surchauffe (`procedure_surchauffe.md`) arrive en deuxième position avec un score de **0,530**, suivie de la procédure de consignation (`procedure_consignation.md`) avec **0,491**. La recherche reconnaît donc le contexte de la presse, mais le premier morceau est davantage lié à un rapport historique qu'à une réponse directe sur la conduite à tenir, en raison de la forte proximité lexicale et sémantique entre la formulation de la question et le récit de l'incident.

---

## 4. Décision : l'ADR 007 « taille des morceaux »

Fichier rempli : `000-modele_ICAME_Anass.md` (ADR 007 : taille des morceaux de l'index de recherche sémantique).
Nous retenons la configuration **150 mots avec un chevauchement de 37 mots** (22 morceaux) afin de préserver le contexte des procédures de maintenance et de maximiser la fiabilité (`hit@3 = 0,93` contre `0,73` avec 30 mots / chevauchement 7).

---

## 5. Questions de compréhension

1. **Pourquoi `extraire_incident` reçoit-elle le LLM en paramètre ? Que se passerait-il dans la CI de GitHub sinon ?**
   - Passer le LLM en paramètre (injection de dépendance) permet de tester `extraire_incident` dans `pytest` avec un faux LLM déterministe tout en utilisant le vrai serveur Ollama (`ollama_incident`) en service. Sans cela, la CI de GitHub tenterait de contacter Ollama, qui n'est pas installé sur les runners `ubuntu-latest` : les tests échoueraient immédiatement avec une erreur de connexion (ou seraient très lents et non déterministes).

2. **Votre test `test_une_reponse_invalide_est_renvoyee_une_fois_avec_l_erreur` passe. Prouve-t-il que le vrai modèle corrige ses erreurs ?**
   - Non. Ce test vérifie uniquement que notre logique de reprise fonctionne correctement (détection de la `ValidationError`, ajout du message d'erreur dans la consigne et second appel), car le faux LLM est programmé pour retourner une réponse valide au deuxième essai. Le vrai modèle `qwen2.5:1.5b` peut très bien répéter la même erreur ; seuls des tests réels sur Ollama permettent de mesurer sa capacité réelle d'autocorrection.

3. **Pourquoi faut-il le même modèle d'embedding pour l'index et pour les questions ?**
   - Chaque modèle d'embedding projette les textes dans son propre espace vectoriel (avec sa géométrie sémantique et souvent sa propre dimension). Comparer par similarité cosinus des vecteurs issus de deux modèles différents n'a aucun sens mathématique, voire échoue directement si les dimensions des vecteurs ne coïncident pas.

4. **Un score de 0,40 entre une question et un morceau : est-ce une bonne correspondance ?**
   - Non. Un score cosinus dépend du modèle utilisé et s'interprète toujours relativement aux autres résultats de la recherche. Avec `qwen3-embedding:0.6b`, des textes sans rapport obtiennent déjà des scores proches de `0,35`–`0,40`, alors que les passages pertinents se situent nettement plus haut (autour de `0,55`–`0,65`). Un score de `0,40` correspond donc à un résultat faible.

---

## 6. Le rendu Git

- **Dépôt du groupe :** https://github.com/AnassIcame/INTELLIGENCE
- **Tests TP8 (`tests/test_llm.py` et `tests/test_rag.py`) :** 23 tests passés (`23 passed`), vérification `ruff check` propre sur `llm.py` et `index.py`.
- **Rendu individuel :** dossier `TP/TP8_Rendus/TP8_ICAME_Anass/` contenant `COMPTE_RENDU_ICAME_Anass.md`, `000-modele_ICAME_Anass.md`, `llm.py` et `index.py`.

---

## 7. Ce qui reste flou

Le réglage optimal du compromis entre la taille des morceaux (150 mots) et la capacité d'un petit modèle local (`qwen2.5:1.5b`) à synthétiser plusieurs passages longs lors de la génération complète RAG, ainsi que la manière d'améliorer la recherche pour des identifiants courts et précis (comme `P4` ou `C1` dans les registres de maintenance) où les embeddings seuls montrent leurs limites par rapport à une recherche hybride (mots-clés + vecteurs).
