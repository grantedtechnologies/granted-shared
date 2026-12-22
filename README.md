# granted-shared

One copy of the code that both sides of the synonym table must agree on:

- `granted_shared/vectors.py`: the embedding model name and `embed_target`. The
  builder and the runtime must embed words the same way, or sense matching breaks.
- `granted_shared/cosmos_words.py`: the Cosmos word document shape. The runtime
  reads it; only the builder writes it.
- `granted_shared/lexicon.py`: which passage words count as "hard".
- `granted_shared/runpod_llm.py`: the RunPod Qwen client (builder sentence
  generation, runtime LLM joins).
- `reading_level/`: grade scoring and the word frequency table (WordGrade).

Used by:

- the GECToR adjust service (`gector`, runtime: reads words from Cosmos)
- GrantedReading (`rebuild_table/`, the offline builder; the app's grade scoring)

Install (editable, for local work):

    pip install -e /path/to/granted-shared

Tests: `python -m pytest reading_level/tests`
