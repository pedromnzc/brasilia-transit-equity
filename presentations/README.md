# Pasta presentations - Apresentações

## Visão geral

A pasta `presentations` guarda as apresentações do projeto, escritas em Quarto (`.qmd`) e renderizadas como slides em HTML (Reveal.js). Os arquivos são numerados na ordem em que foram apresentados.

## Estrutura

```text
presentations/
├── _metadata.yml          # Formato comum a todas as apresentações
├── 01_pitch.qmd           # Pitch: problema, eixos do projeto e dados previstos
└── 02_resultados.qmd      # Resultados do Projeto Integrador II
```

## Funcionalidade de cada arquivo

### `_metadata.yml`

Define o formato de todos os `.qmd` desta pasta: slides Reveal.js com o tema `simple`, numeração de slides e `embed-resources`, que junta imagens, fontes e scripts num único HTML para compartilhar sem depender de outros arquivos.

### `01_pitch.qmd`

Apresentação inicial do projeto: o problema da espera pelo ônibus em Brasília, os três eixos da pesquisa (sincronização, forma urbana e dados) e os resultados esperados. Não executa código.

### `02_resultados.qmd`

Resultados do Projeto Integrador II: tratamento dos dados de GPS, fase dos ônibus, parâmetro de ordem e sobreposição entre linhas no corredor da EPNB.

Esta apresentação **não refaz as análises**. Ela lê o que o `scripts/kuramoto/kuramoto.qmd` salvou em `outputs/`:

- as figuras de `outputs/figures/`, inseridas como imagens;
- as tabelas de `outputs/tables/`, exibidas com `knitr::kable`;
- os números de `outputs/tables/valores-texto.csv`, inseridos no texto com `` `r v[["nome"]]` ``.

Por isso, renderize o `kuramoto.qmd` antes desta apresentação.

## Como renderizar

```bash
quarto render presentations/01_pitch.qmd
quarto render presentations/02_resultados.qmd
```

Os HTML vão para `outputs/render/presentations/`. As citações usam o banco de referências da pasta `ABNT/`.
