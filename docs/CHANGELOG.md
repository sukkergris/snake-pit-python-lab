<!-- markdownlint-disable-file MD024 -->
# Changelog

Ændringer i dette lab: devcontainer, editor-opsætning, docs og notebooks.
Formatet følger [Keep a Changelog](https://keepachangelog.com/da/1.1.0/).
Nyeste står øverst. "Ikke udgivet" er ændringer, der ikke er committed endnu.

## [Ikke udgivet]

### Tilføjet

- Plan for streams tilføjet i `notebooks/base/streams.ipynb`.
- `docs/python-uv.md`: Python-versioner og `uv`.

## 2026-12-04

### Tilføjet

- Dockerfile: `bash-completion` til Tab-completion i bash.
- Dockerfile: `zsh-autosuggestions` og `zsh-syntax-highlighting`. Din `.zshrc`
  fra dotfiles loader dem fra `/usr/share/`. Det kræver et rebuild.
- Dockerfile: `less` som pager (fx til `git log`).
- `docs/CHANGELOG.md`.

### Rettet

- `Complete-Python-3-Bootcamp/` var committed som et gitlink (en tom pegepind
  til et andet repo) i stedet for som filer. Mappens filer er nu en del af repoet.
- `.gitignore` ignorerer nu `.ipynb_checkpoints/`.

## 2026-12-03

### Tilføjet

- `docs/vscode-intellisense.md` og en notebook om filhåndtering.

## 2026-11-24 – 2026-12-01

### Tilføjet

- Notebooks om strings, floats, lists, tuples, sets, dictionaries og streams.

## 2026-11-23

### Tilføjet

- Dockerfile: `locales` med `en_US.UTF-8` (fjerner perl's locale-advarsel).
- Ruff som formatter for Python og notebooks, når du gemmer.

## 2026-11-22

### Tilføjet

- Dockerfile: task runner (`task`).

### Ændret

- Copilot slået fra i `.vscode/settings.json`.

## 2026-11-17 – 2026-11-18

### Tilføjet

- Første devcontainer: Debian trixie slim, docker-compose og `post-create.sh`.
- Scripts til SSH-filer, `UseKeychain` og Node-version.
- Dockerfile: `openssh-client`, C-compiler (`gcc`, `libc6-dev`, `make`) til nvim.
- Docs: dotfiles-fejlsøgning, Debian-fixes, nvim-compiler og navigation
  mellem paneler.
- Python-interpreter sat til `notebooks/.venv` og script til Anaconda.
