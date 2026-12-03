# Pasta data - Dados da pesquisa

## Visão geral

A pasta `data` guarda os dados usados nas análises: os arquivos brutos, como foram recebidos, e os arquivos tratados, prontos para a análise. Os scripts leem e escrevem aqui a partir da raiz do repositório, então os caminhos não mudam de um computador para outro.

**Nada desta pasta é versionado no Git**, por causa do tamanho dos arquivos. O `.gitignore` guarda só a estrutura de pastas e este README. Cada pessoa precisa ter os arquivos na própria máquina (veja "Como obter os dados").

## Estrutura

```text
data/
├── raw/                          # Dados brutos, nunca editados à mão
│   ├── csv/
│   │   └── posicoesLai.csv       # Posições de GPS da frota (SEMOB-DF, via LAI)
│   └── gtfs/                     # Rede das 9 linhas no formato GTFS
│       ├── agency.txt
│       ├── calendar.txt
│       ├── feed_info.txt
│       ├── routes.txt
│       ├── shapes.txt            # Traçado oficial de cada linha e sentido
│       ├── stop_times.txt
│       ├── stops.txt             # Paradas e terminais (TERM_01 a TERM_08)
│       └── trips.txt
└── processed/
    └── parquet/
        └── posicoes_limpas.parquet   # GPS tratado, saída do scripts/etl/etl.qmd
```

## Para que serve cada pasta

### `raw/`: dados brutos

Arquivos como foram recebidos ou montados, sem tratamento. Servem de ponto de partida para tudo e não devem ser alterados à mão.

- **`csv/posicoesLai.csv`** (cerca de 274 MB): registros de GPS das linhas 2201, 2301, 0.385, 0.306, 373.2, 0.809, 106.2, 0.114 e 0.116, de 17 a 31 de agosto de 2026. Foram enviados pela SEMOB-DF em resposta ao pedido LAI-025010/2026 (detalhes em `notes/lai/`).
- **`gtfs/`**: a SEMOB-DF não enviou o GTFS pedido, então a rede foi montada a partir do GeoServer público da SEMOB-DF, consultado em 01/12/2026. Os traçados (`shapes.txt`) e os terminais (`stops.txt`) são usados no `kuramoto.qmd`. O GeoServer só tem a versão vigente: os itinerários de 0.306, 0.114, 0.116 e 106.2 mudaram depois de agosto de 2026.

### `processed/`: dados tratados

Arquivos gerados pelos scripts a partir de `raw/`. Podem ser apagados e gerados de novo a qualquer momento.

- **`parquet/posicoes_limpas.parquet`**: o GPS depois da limpeza feita no `scripts/etl/etl.qmd` (mensagens repetidas removidas, colunas trocadas da operadora 3450 corrigidas e velocidade convertida para km/h). As colunas são `linha`, `onibus`, `operadora`, `data_hora`, `latitude`, `longitude`, `sentido` e `velocidade_kmh`.

## Fluxo dos dados

```text
raw/csv/posicoesLai.csv ──► scripts/etl/etl.qmd ──► processed/parquet/posicoes_limpas.parquet ──┐
                                                                                                ├──► scripts/kuramoto/kuramoto.qmd
raw/gtfs/*.txt ─────────────────────────────────────────────────────────────────────────────────┘
```

## Como obter os dados

- **GPS:** o `scripts/etl/etl.qmd` baixa o `posicoesLai.csv` automaticamente na primeira execução, se ele ainda não estiver em `raw/csv/`.
- **GTFS:** os arquivos de `raw/gtfs/` não são gerados por este repositório. Copie-os para essa pasta antes de rodar o `kuramoto.qmd`.
