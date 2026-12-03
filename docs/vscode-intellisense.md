# IntelliSense i VS Code: signatur og dokumentation for Python

Dette dokument viser, hvordan du får signaturen og dokumentationen for en
funktion frem i VS Code. Det virker både i `.py`-filer og i notebooks.

---

## Ordforklaring

- **IntelliSense**: VS Code's samlede navn for hjælp, mens du skriver:
  forslag til navne, signaturer og dokumentation.
- **Signatur**: en funktions "underskrift", altså hvilke parametre den tager,
  og hvad de hedder. Eksempel: `open(file, mode='r', encoding=None, ...)`.
- **Parameter hints**: den lille boks, der viser signaturen, mens du skriver
  inde i parentesen.
- **Hover**: den boks med dokumentation, der dukker op, når du holder musen
  over et navn.
- **Pylance**: den extension, der analyserer din Python-kode og leverer
  IntelliSense. Den skal bruge en gyldig interpreter (`notebooks/.venv`).

---

## Genveje

| Genvej                | Hvad den gør                                                              |
| --------------------- | ------------------------------------------------------------------------- |
| `Ctrl+Shift+Space`    | Viser signaturen. Markøren skal stå inde i parentesen, fx `open(▮`        |
| `Ctrl+K`, så `Ctrl+I` | Viser dokumentationen for ordet under markøren (hover uden mus)           |
| `Ctrl+Space`          | Viser forslag til navne (autocomplete)                                    |
| `F12`                 | Går til definitionen af navnet                                            |
| Mus over et navn      | Viser dokumentationen                                                     |

Signaturen kommer normalt også frem af sig selv, når du skriver `(` efter et
funktionsnavn. Du kan bruge `Ctrl+Shift+Space` til at få den frem igen, hvis den
er forsvundet.

---

## Hvorfor virker Shift+Tab ikke?

I Jupyter i browseren (Jupyter Notebook/JupyterLab) viser `Shift+Tab` en
tooltip med signaturen. I VS Code har `Shift+Tab` en anden funktion: den rykker
linjen ét indrykningsniveau til venstre.

Extension `jupyter-keymap` overfører kun genveje til celler (fx `A`, `B` og
`DD`). Den tager ikke tooltip-genvejen med. Brug `Ctrl+Shift+Space` i stedet.

---

## Hvis der ikke kommer nogen signatur

1. Se, om kernel-vælgeren øverst til højre i notebooken peger på
   `notebooks/.venv`.
2. Se efter fejlen "Invalid Python interpreter". Løsningen står under
   "Kendte problemer" i `CLAUDE.md`.
3. Kør **Developer: Reload Window** (`Ctrl+Shift+P`).
