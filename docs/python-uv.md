# Python og uv i devcontaineren

## Hvad er uv?

`uv` (fra Astral) styrer Python-versioner, virtuelle miljøer og pakker.
[Dockerfile](../.devcontainer/debian/Dockerfile.debian) installerer kun `uv`,
ikke Python. Derfor findes `python3` ikke i terminalens `PATH`.

- `pyproject.toml`: det, du beder om (Python-version og pakker).
- `uv.lock`: de præcise versioner, `uv` har valgt.
- `.venv/`: det virtuelle miljø.

Dokumentation: <https://docs.astral.sh/uv/>

## Se Python-versionen

```sh
uv python list --only-installed                  # alle versioner, uv har installeret
/xyz/notebooks/.venv/bin/python --version        # den, notebooks bruger
```

Vil du kunne skrive `python3` direkte, kan du aktivere miljøet:

```sh
source /xyz/notebooks/.venv/bin/activate
python3 --version
deactivate
```

## Installere en nyere version (fx 3.15)

```sh
uv python install 3.15
uv run --no-project --python 3.15 python --version   # prøv den uden at røre projektet
```

Skal notebooks bruge den, skal projektet også skifte:

```sh
cd /xyz/notebooks
uv python pin 3.15
uv sync
```

Når `.venv` bliver lavet på ny, skal `pyvenv.cfg` rettes igen. Se "Kendte
problemer" i [CLAUDE.md](../CLAUDE.md).

## Åbent punkt: `pyproject.toml` ligger forkert

Løs dette, før du skifter version i projektet.

`pyproject.toml` ligger i `notebooks/base/`, mens `uv.lock`, `.venv` og
`.python-version` ligger i `notebooks/`.
[post-create.sh](../.devcontainer/scripts/post-create.sh) kører
`uv sync --project notebooks`, så det ventes at fejle ved næste rebuild (ikke
afprøvet).

Se, hvornår filen blev flyttet:

```sh
git log --stat --follow --oneline -- notebooks/base/pyproject.toml
```
