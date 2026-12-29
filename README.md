# Session 7 hands-on: the wedding guests fly home

Two notebooks, run on your own laptop. Nothing in them needs to be changed.

| Notebook | What it builds | About |
|---|---|---|
| `1_graph.ipynb` | The wedding as a graph, in Neo4j and Cypher (sections 1.1 and 1.2) | 35 min |
| `2_graph_rag.ipynb` | A rulebook, and rules read from airline notices into the graph (2.1 and 2.2) | 26 min |

Exercises are at the end of each notebook, for after class.

## Before class

Run every command below in this folder.

1. Install **Docker Desktop** and **[uv](https://docs.astral.sh/uv/getting-started/installation/)**. If you already have Python, this installs uv:

```powershell
pip install uv
```

2. Install what the notebooks need (Jupyter, the Neo4j driver and the Atliq SDK):

```powershell
uv sync
```

3. Get a free **Groq API key** at <https://console.groq.com/keys> (hands-on 2 only). Copy `.env.example` to `.env` and put your key in it.
4. Download Neo4j once, so class does not wait for it:

```powershell
docker pull neo4j:5-community
```

## In class

1. Open Docker Desktop and wait until it says it is running.
2. Start Neo4j. The notebooks do not start it for you:

```powershell
docker compose up -d --wait
```

3. Start Jupyter:

```powershell
uv run jupyter notebook
```

4. Open a notebook and run the cells from top to bottom.

To see the graph, open <http://localhost:7474> and log in with `neo4j` / `bakeyourtrip`.

## When you are done

```powershell
docker compose down
```

This stops Neo4j and clears the practice data. Run the `up` command again before you open a notebook another time.

## If something fails

- **`docker compose up` fails:** Docker Desktop is not running yet, or another program uses port 7474 or 7687.
- **`Couldn't connect to localhost:7687`:** Neo4j is not running. Run `docker compose up -d --wait`.
- **`No module named 'neo4j'`:** Jupyter was started some other way. Close it and use `uv run jupyter notebook`.
- **A syntax error near `$($link)`:** your Neo4j is older than 5.26. Run `docker pull neo4j:5-community`, then the `up` command again.
- **"The LLM did not answer":** check the key in `.env`, then restart the notebook. Without a key, hands-on 2 still runs and loads the approved rules.

BlueTara Airways is a made-up airline.
