# EchoTag AI

Assistant d'annotation échocardiographique multimodale (Bootcamp AI for All — IndabaX Sénégal 2026).

## Stack
- **Vision / Tracking :** SAM 2 (`sam2.1_hiera_tiny`)
- **RAG / Mémoire clinique :** FAISS
- **LLM & Guardrails :** Llama 3.2 & Purple Llama (`Llama-Guard-3-1B`)
- **Interface :** Gradio

## Structure
- `data/clips/` : courts clips échocardiographiques (`.mp4`, ignorés par Git)
- `data/guidelines/` : fiches cliniques de référence (`.txt` / `.md`)
- `src/segmentation.py` : segmentation vidéo avec SAM 2
- `src/rag_llama.py` : indexation FAISS + génération JSON via Llama
- `src/guardrails.py` : filtrage entrée/sortie avec Llama-Guard
- `app.py` : interface Gradio
