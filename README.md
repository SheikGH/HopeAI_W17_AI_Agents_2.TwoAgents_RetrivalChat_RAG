# Two Agents — Retrieval Chat (RAG)

AutoGen RetrieveChat with two agents:

- **RetrieveUserProxyAgent** searches a local document store
- **AssistantAgent** answers from the retrieved context

The notebooks index `book.pdf` (and `autogen-docs/`) into Chroma, then ask questions over that content.

## Notebooks

| Notebook | Model |
|---|---|
| `1.RetrivalBasedTwoAgents_Openai.ipynb` | OpenAI |
| `2.RetrivalBasedTwoAgents_Gemini.ipynb` | Google Gemini |
| `3.RetrivalBasedTwoAgents_Ollama.ipynb` | Local Ollama |

`OAI_CONFIG_LIST.json` holds placeholder model configs with `"put your api key"`. Load real keys from the environment before running.

## Setup

```bash
pip install pyautogen==0.7.2 "ag2[retrievechat]" sentence_transformers
pip install pypdf markdownify agentops python-dotenv
pip install "ag2[gemini]"
```

Create a `.env` file:

```env
OPENAI_KEY=put your api key
GEMINI_KEY=put your api key
AGENTOPS_API_KEY=put your api key
```

For the Ollama notebook, install Ollama and pull a local model.

## Run

1. Keep `book.pdf` in this folder.
2. Open the notebook for the model you want.
3. Run the cells from top to bottom.
4. Chroma files are written under `tmp/db/` during a run. Those files stay local.

## Files

- `book.pdf` — source document for retrieval
- `autogen-docs/` — extra AutoGen docs used by the notebooks
- `OAI_CONFIG_LIST.json` — sample config list with dummy keys

Do not commit `.env`, real API keys, or the local Chroma database.

## Related Week 17 repos

- [Code Executor](https://github.com/SheikGH/HopeAI_W17_AI_Agents_1.TwoAgents_CodeExecutor)
- [Sequential Chat](https://github.com/SheikGH/HopeAI_W17_AI_Agents_3.MultiAgents_SequentialChat)
- [Nested Chat](https://github.com/SheikGH/HopeAI_W17_AI_Agents_4.MultiAgents_NestedChat)
