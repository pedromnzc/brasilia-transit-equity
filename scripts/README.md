# Pasta scripts - Tratamento e análise dos dados

## Visão geral

A pasta `scripts` guarda os documentos Quarto (`.qmd`) que tratam e analisam os dados. Cada script mistura texto e código Python: o R, por meio do pacote `reticulate`, cria o ambiente Python e executa os chunks. O resultado de cada script é um relatório em PDF.

## Estrutura

```text
scripts/
├── _metadata.yml          # Formato PDF comum a todos os scripts
├── etl/
│   └── etl.qmd            # Limpeza das posições de GPS
└── kuramoto/
    └── kuramoto.qmd       # Análise de sincronização (relatório completo)
```

## Funcionalidade de cada arquivo

### `_metadata.yml`

Define o PDF de todos os scripts: XeLaTeX, classe `scrreprt`, sumário, seções numeradas, margens, fonte TeX Gyre Pagella e cabeçalho "Relatório Técnico | UniCEUB - PI II".

### `etl/etl.qmd`

Primeira etapa. Baixa o CSV de GPS (se ainda não estiver em `data/raw/csv/`) e faz a limpeza:

1. remove as mensagens repetidas (mesmo ônibus, horário e posição);
2. corrige a operadora 3450, que grava o sentido e a velocidade em colunas trocadas;
3. converte para km/h as velocidades enviadas em m/s e trata o valor 99,99 como ausente;
4. mantém só as colunas do projeto, com nomes claros.

- **Lê:** `data/raw/csv/posicoesLai.csv`
- **Gera:** `data/processed/parquet/posicoes_limpas.parquet`

### `kuramoto/kuramoto.qmd`

Relatório completo da análise de sincronização, com base no modelo de Kuramoto:

1. remove as posições fora do itinerário (faixa de 100 m em volta do traçado oficial);
2. calcula a fase de cada ônibus ao longo do ciclo da linha;
3. mede o agrupamento com o parâmetro de ordem $r$, comparado com o acaso;
4. avalia a sobreposição entre as linhas 373.2 e 0.809 no tronco da EPNB.

- **Lê:** `data/processed/parquet/posicoes_limpas.parquet` e `data/raw/gtfs/`
- **Gera:** o PDF em `outputs/render/scripts/kuramoto/`, as figuras em `outputs/figures/`, as tabelas e os números do texto em `outputs/tables/`

## Ambiente Python

Os dois primeiros chunks de cada script, em R, preparam o Python sozinhos:

1. encontram a raiz do repositório com `here::here()`;
2. criam o ambiente virtual `.venv` na raiz, com o Python 3.14 (`py -3.14`), se ele ainda não existir;
3. instalam os pacotes Python que faltarem (`py_pkgs`).

Não é preciso ativar o ambiente à mão.

## Ordem de execução

```bash
quarto render scripts/etl/etl.qmd
quarto render scripts/kuramoto/kuramoto.qmd
```

O `etl.qmd` só precisa rodar de novo se o CSV bruto mudar.
