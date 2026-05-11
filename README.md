# Detetives de Dados: Mistério ETL

Jogo de Ciência de Dados em que equipes investigam pistas sintéticas, encontram inconsistências e exportam um relatório de evidências.

> Projeto educacional inspirado na EETEPA Vilhena Alves. Não é sistema oficial institucional e não usa dados reais de estudantes.

## Visão Geral

**Código:** L-04  
**Foco disciplinar:** Ciência de Dados, ETL e Lógica de Programação  
**Formato:** jogo web conduzido pelo professor  
**Tempo sugerido:** 25 a 35 minutos  
**Demonstração pública:** https://albertomateus9.github.io/data-detective-etl-mystery/

Este projeto transforma uma aula técnica em uma experiência de jogo educacional. A fantasia central é: Mural investigativo com pistas CSV/JSON, registros suspeitos e lupa de inconsistências.

## Como Conduzir A Dinâmica

- **Verbo de jogo:** montar o laudo de dados.
- **Mecânica:** A equipe prende pistas no mural, limpa inconsistências e defende uma conclusão baseada nos dados.
- **Papel da equipe:** Conduza como investigação: as equipes precisam explicar que evidência sustentou cada limpeza.
- **Recompensa da rodada:** Laudo aceito.
- **Registro final:** exporte o relatório para guardar pontuação, evidências e próximos passos.

## Roteiro Do Professor

- **Objetivo:** Mostrar ETL como investigação: coletar, limpar, interpretar e comunicar.
- **Preparação:** Explique campos, registros, chaves e valores ausentes com exemplos curtos.
- **Condução:** Faça as equipes justificar cada limpeza antes de revelar a próxima pista.
- **Fechamento:** Valorize a história de dados: contagem, contexto e ação recomendada.
- **Critérios:** use a rubrica do app para pontuar evidência, colaboração, comunicação e melhoria.

## Missões

- **Coletar as Pistas (6 min):** Identificar quais campos parecem CSV e quais parecem JSON. Evidência: Classificação das fontes de dados.
- **Limpar as Evidências (9 min):** Nomear três problemas de qualidade e propor uma correção para cada um. Evidência: Lista de auditoria de qualidade.
- **Revelar o Padrão (8 min):** Escolher o padrão mais provável e defendê-lo com as pistas. Evidência: Relatório de evidências.

## Competências

- limpeza de dados
- leitura de evidências
- auditoria de qualidade
- narrativa com dados

## Como Rodar

Abra `index.html` diretamente ou sirva a pasta:

```bash
python -m http.server 8000
```

Depois abra `http://localhost:8000`.

## Política De Dados

- Usa apenas missões sintéticas e equipes fictícias.
- Guarda estado apenas no `localStorage` do navegador.
- Não possui login, servidor, API externa ou registro real de estudante.

## Licença

MIT. Consulte [LICENSE](LICENSE).
