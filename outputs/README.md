# Pasta outputs - Resultados gerados

## Visão geral

A pasta `outputs` recebe tudo o que os scripts produzem: figuras, tabelas e os documentos renderizados pelo Quarto. Nada aqui é editado à mão. Para atualizar um resultado, renderize de novo o script que o gera.

**O conteúdo desta pasta não é versionado no Git.** O `.gitignore` guarda só a estrutura de pastas e este README; a exceção é o `render/presentations/01_pitch.html`, adicionado de propósito.

## Estrutura

```text
outputs/
├── figures/                         # Gráficos e mapas (PNG)
│   ├── fig-tracados.png             # Traçado das 9 linhas por corredor
│   ├── fig-ordem.png                # Parâmetro de ordem r por hora do dia
│   ├── fig-epnb-tronco.png          # Tronco compartilhado da 373.2 e da 0.809
│   └── fig-sobreposicao-hora.png    # Sobreposição na EPNB por hora do dia
├── tables/                          # Tabelas e números (CSV, UTF-8)
│   ├── tbl-ciclos.csv               # Extensão do ciclo de cada linha
│   ├── tbl-sobreposicao.csv         # Encontros e sobreposição na EPNB
│   └── valores-texto.csv            # Números citados no texto do relatório
└── render/                          # Documentos renderizados pelo Quarto
    ├── presentations/               # Apresentações (HTML)
    └── scripts/                     # Relatórios dos scripts (PDF)
```

## Para que serve cada pasta

### `figures/` e `tables/`

São gerados pelo `scripts/kuramoto/kuramoto.qmd` a cada renderização: cada gráfico é salvo com `fig.savefig` e cada tabela com `to_csv`, já formatada como aparece no relatório. Assim, as apresentações e o artigo reaproveitam os mesmos resultados, sem refazer as contas.

O `valores-texto.csv` tem duas colunas, `nome` e `valor`, com os números citados no texto, como o percentual de registros removidos (`removidos`) e a razão entre a sobreposição observada e a esperada (`razao_ida`, `razao_volta`). A apresentação `presentations/02_resultados.qmd` lê esse arquivo.

### `render/`

É a pasta de saída do Quarto, definida em `output-dir` no `_quarto.yml`. Ela repete a estrutura das pastas de origem: o `presentations/02_resultados.qmd` vira `render/presentations/02_resultados.html`, e o `scripts/kuramoto/kuramoto.qmd` vira `render/scripts/kuramoto/kuramoto.pdf`.

## Como gerar

Renderize o relatório antes das apresentações, porque elas dependem das figuras e tabelas:

```bash
quarto render scripts/kuramoto/kuramoto.qmd
quarto render presentations/02_resultados.qmd
```
