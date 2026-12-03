# Pasta notes - Anotações de pesquisa

## Visão geral

A pasta `notes` reúne o registro do que aconteceu fora do código: pedidos de dados, respostas de órgãos públicos, decisões tomadas e documentos recebidos. Ela serve para que qualquer pessoa da equipe entenda de onde vieram os dados e por que certas escolhas foram feitas.

## Estrutura

```text
notes/
└── lai/                            # Pedido de acesso à informação à SEMOB-DF
    ├── README.md                   # Resumo do pedido, da resposta e da conferência dos dados
    ├── 2026-10-20_pedido.pdf       # Comprovante de protocolo do Participa DF
    ├── Despacho_218014831.pdf      # Despacho da SEMOB com o encaminhamento da resposta
    └── Envio_Dados.txt             # Mensagem da SEMOB com o link para os dados
```

## Conteúdo

### `lai/`

Histórico do pedido LAI-025010/2026, feito em 20/10/2026 pelo Participa DF, que pediu à SEMOB-DF as posições de GPS de nove linhas, o GTFS e os metadados. A SEMOB enviou só o GPS. O `lai/README.md` traz o texto do pedido, a resposta, a conferência do CSV recebido e os próximos passos.

## Como usar

- Crie uma subpasta por assunto (por exemplo, um novo pedido LAI), com um `README.md` que resuma o assunto.
- Comece o nome de documentos datados pela data (`AAAA-MM-DD_descricao.pdf`).
- Tarje e-mails, links privados e outros dados pessoais antes de versionar um documento.
