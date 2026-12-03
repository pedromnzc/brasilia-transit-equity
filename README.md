# Sincronização do Transporte Coletivo e Desigualdade de Acessibilidade em Brasília

Projeto de pesquisa do UniCEUB que investiga como a dinâmica dos ônibus e a forma urbana de Brasília se combinam para produzir desigualdades de acesso entre as regiões do Distrito Federal.

> **Status:** primeira análise concluída (Projeto Integrador II). Os dados de GPS de nove linhas, recebidos via Lei de Acesso à Informação, já foram tratados, e o relatório com o modelo de Kuramoto e a apresentação dos resultados estão prontos. Os eixos de forma urbana e de acessibilidade ainda não começaram.

## O problema

Brasília é uma cidade planejada, mas dispersa: os empregos se concentram no Plano Piloto e a moradia nas regiões administrativas e no Entorno. Quem mora mais longe depende mais do ônibus, espera mais e faz mais baldeações. O tempo perdido na espera não é distribuído de forma igual.

## Pergunta de pesquisa

> Como a dinâmica de **sincronização dos ônibus** e a **forma urbana** de Brasília se combinam para produzir **desigualdades de acessibilidade** entre as regiões do DF?

## Eixos do projeto

### 1. Sincronização (modelo de Kuramoto)

Cada ônibus é tratado como um oscilador: a sua **fase** é a posição na rota e cada um tem um **ritmo natural**. Os ônibus se influenciam, pois um veículo atrasado encontra mais passageiros no ponto e fica ainda mais lento, enquanto o de trás encontra o ponto vazio e o alcança. O modelo de Kuramoto descreve esse fenômeno:

$$
\frac{d\theta_i}{dt} = \omega_i + \frac{K}{N}\sum_{j=1}^{N}\sin(\theta_j - \theta_i)
$$

O grau de sincronização de uma linha é medido pelo parâmetro de ordem $r$, que vai de 0 (ônibus espalhados pela rota) a 1 (ônibus todos juntos).

Nem toda sincronização é ruim:

- **Na mesma linha, é ruim:** ônibus andando juntos (*bus bunching*) aumentam o intervalo de espera.
- **Entre linhas diferentes, é boa:** chegadas coordenadas nos pontos de baldeação reduzem a espera de quem troca de ônibus.

O modelo clássico precisará ser adaptado, pois nos ônibus a influência é local e as linhas do DF não são circuitos fechados.

### 2. Forma urbana (Frederico de Holanda)

A obra de Frederico de Holanda, que analisa Brasília como uma cidade de **exceção** marcada pela segregação socioespacial, ajuda a explicar **por que** a desigualdade de acesso tem essa geografia. Imagens de satélite complementam a análise, mostrando onde a cidade cresceu e comparando essa expansão com a cobertura das linhas de ônibus.

### 3. Dados

| Tema | Fonte | Situação |
|---|---|---|
| Posição dos ônibus | GPS de nove linhas (2201, 2301, 0.385, 0.306, 373.2, 0.809, 106.2, 0.114 e 0.116), de 17 a 31/08/2026, enviado pela Semob-DF via LAI (pedido LAI-025010/2026) | Em uso |
| Rede planejada | Traçados, paradas e terminais das nove linhas, montados em GTFS a partir do GeoServer da Semob-DF | Em uso |
| Satélite e uso do solo | Sentinel-2, Landsat, CBERS-4A (INPE), ortofotos do Geoportal DF, MapBiomas | Candidata |
| Socioeconômicos | Censo 2022 (IBGE), PDAD (IPEDF), Projeto Acesso a Oportunidades (Ipea) | Candidata |

Os detalhes de cada arquivo estão em [`data/README.md`](data/README.md), e o histórico do pedido LAI em [`notes/lai/`](notes/lai/).

## Resultados esperados

- Um diagnóstico da sincronização das linhas do DF ao longo do dia
- Um mapa da desigualdade de tempo de espera e de acessibilidade
- Propostas de ajuste, como o espaçamento de linhas e a coordenação de baldeações
- Um artigo científico e um repositório reprodutível

## Estrutura do repositório

```text
.
├── ABNT/                      # Estilo de citação ABNT (.csl) e banco de referências (.bib)
├── data/                      # Dados (não versionados)
│   ├── raw/
│   │   ├── csv/               # GPS bruto recebido via LAI
│   │   └── gtfs/              # Rede das nove linhas em GTFS
│   └── processed/
│       └── parquet/           # GPS tratado
├── manuscript/                # Artigo científico (a escrever)
├── notes/                     # Anotações de pesquisa (pedido LAI)
├── outputs/                   # Resultados gerados (não versionados)
│   ├── figures/               # Gráficos (PNG)
│   ├── tables/                # Tabelas e números do texto (CSV)
│   └── render/                # Documentos renderizados pelo Quarto
├── presentations/             # Apresentações (Reveal.js)
│   ├── 01_pitch.qmd
│   └── 02_resultados.qmd
├── scripts/                   # Tratamento e análise (relatórios em PDF)
│   ├── etl/etl.qmd
│   └── kuramoto/kuramoto.qmd
└── _quarto.yml                # Configuração do projeto Quarto
```

Cada pasta tem um `README.md` que explica o seu conteúdo.

## Como usar

### O que é necessário

| Ferramenta | Para quê | Observação |
|---|---|---|
| [R](https://cran.r-project.org/) 4.x | Executa os documentos e chama o Python | Os pacotes `here`, `pacman` e `reticulate` são instalados sozinhos; `knitr` e `rmarkdown` vêm com o RStudio |
| [Python](https://www.python.org/) 3.14 | Faz o tratamento e as análises | No Windows, precisa responder ao comando `py -3.14` |
| [Quarto](https://quarto.org/) | Renderiza os `.qmd` | Já vem com o RStudio |
| TinyTeX | Gera os relatórios em PDF | Instale com `quarto install tinytex` |
| Dados GTFS | Traçados e terminais usados no `kuramoto.qmd` | Não são versionados; copie-os para `data/raw/gtfs/` |

O ambiente Python (`.venv`, na raiz) é criado e preenchido na primeira renderização de cada script, sem precisar ativar nada à mão. O CSV de GPS também é baixado sozinho pelo `etl.qmd`.

### Passo a passo

1. Clone o repositório e abra a pasta no RStudio (ou em outro editor com Quarto).
2. Copie os arquivos GTFS para `data/raw/gtfs/`.
3. Rode, na raiz do repositório, os documentos nesta ordem:

```bash
quarto render scripts/etl/etl.qmd               # baixa e limpa o GPS
quarto render scripts/kuramoto/kuramoto.qmd     # análise: PDF, figuras, tabelas e números
quarto render presentations/02_resultados.qmd   # slides com os resultados
```

A ordem importa: cada etapa usa o que a anterior salvou em `data/processed/` ou em `outputs/`. Depois da primeira vez, basta renderizar de novo o documento que mudou. O comando `quarto render`, sem argumentos, renderiza todos os documentos do projeto, mas segue a ordem das pastas (`presentations/` antes de `scripts/`); use-o só depois que os resultados já existirem em `outputs/`.

Tudo o que é gerado vai para `outputs/`. O relatório fica em `outputs/render/scripts/kuramoto/kuramoto.pdf` e as apresentações em `outputs/render/presentations/`.

## Equipe

- Pedro Muniz Cherulli
- Sofia de Carvalho Raimundo
- Rafael Rosa Alves
- Rodrigo Lucas Alves

## Referências

HOLANDA, Frederico de. **O espaço de exceção**. Brasília: Editora Universidade de Brasília, 2002.

HOLANDA, Frederico de. Inclusão e exclusão em Brasília. **urbe. Revista Brasileira de Gestão Urbana**, v. 12, e20190306, 2020.

KURAMOTO, Yoshiki. **Chemical Oscillations, Waves, and Turbulence**. Berlin: Springer-Verlag, 1984.
