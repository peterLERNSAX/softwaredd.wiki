[Home](Home)
## Installation

- Erstellen eines virtual environments
- Es sollte möglicht ganz oben in der Ordnerhierarchie erstleet werden

```bash
python -m venv .env
```

- Wenn git mehrer tausend untracked files erkennt, dann war das nicht ganz oben

- virtual environment aktivieren

```bash
source .env/bin/activate
```

- benötigte Pakete installieren

```bash
pip install -r requirements.txt
```
- `.env` sollte beim Arbeiten immer aktiviert sein
- der Prompt sollte wie folgt aussehen:

```bash
(.env) hostname
```