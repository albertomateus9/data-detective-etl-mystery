# Data Detective ETL Mystery

Data mystery game where teams inspect synthetic CSV/JSON clues, find inconsistencies, clean records and export an evidence report.

> Educational project inspired by EETEPA Vilhena Alves. It is not an official institutional system and does not use real student data.

## Overview

**Code:** L-04  
**Discipline focus:** Data Science, ETL, and Programming Logic  
**Format:** Teacher-led classroom web game  
**Suggested duration:** 25 to 35 minutes  
**Public demo:** https://albertomateus9.github.io/data-detective-etl-mystery/

This project turns a technical lesson into a guided mission. The teacher creates fictional teams, starts a timer, reveals mission phases, scores evidence and exports a classroom report.

## Classroom Flow

- **Collect The Clues:** Identify which fields are CSV-like and which are JSON-like.
- **Clean The Evidence:** Name three data quality problems and propose one fix for each.
- **Reveal The Pattern:** Choose the most likely pattern and defend it using the clues.

## Competencies

- data cleaning
- evidence reading
- quality audit
- data storytelling

## Run Locally

Open `index.html` directly or serve the folder:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Data Policy

- Uses synthetic missions and fictional teams only.
- Stores state only in browser `localStorage`.
- Has no login, backend, external API or real student record.

---

# Data Detective ETL Mystery

Data mystery game where teams inspect synthetic CSV/JSON clues, find inconsistencies, clean records and export an evidence report.

> Projeto educacional inspirado na EETEPA Vilhena Alves. Nao e sistema oficial institucional e nao usa dados reais de estudantes.

## Visao Geral

**Codigo:** L-04  
**Foco disciplinar:** Ciencia de Dados, ETL e Logica de Programacao  
**Formato:** jogo web conduzido pelo professor  
**Tempo sugerido:** 25 a 35 minutos  
**Demo publica:** https://albertomateus9.github.io/data-detective-etl-mystery/

Este projeto transforma uma aula tecnica em uma missao guiada. O professor cria equipes ficticias, inicia cronometro, revela fases, pontua evidencias e exporta um relatorio da aula.

## Dinamica De Aula

- **Collect The Clues:** Identify which fields are CSV-like and which are JSON-like.
- **Clean The Evidence:** Name three data quality problems and propose one fix for each.
- **Reveal The Pattern:** Choose the most likely pattern and defend it using the clues.

## Competencias

- data cleaning
- evidence reading
- quality audit
- data storytelling

## Como Rodar

Abra `index.html` diretamente ou sirva a pasta:

```bash
python -m http.server 8000
```

Depois abra `http://localhost:8000`.

## Politica De Dados

- Usa apenas missoes sinteticas e equipes ficticias.
- Guarda estado apenas no `localStorage` do navegador.
- Nao possui login, backend, API externa ou registro real de estudante.

## License

MIT. See [LICENSE](LICENSE).
