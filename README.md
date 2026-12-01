# Star Schema – Tabela de Finanças (Power BI)

## Objetivo

O desafio foi utilizar a tabela base de finanças do Power BI para criar tabelas com o objetivo de transformá-la em um schema estrela. A partir da tabela de finanças, foram criadas 5 tabelas dimensão e 1 tabela fato.

## Diagrama do modelo

![Diagrama do modelo estrela](https://github.com/TiagoFerreirago/DIO_DESAFIO_POWERBI_SCHEMA_STAR_FINANCAS/blob/main/FINANCAS_SCHEMA_STAR.png)

## Tabelas

### Fato

| Tabela | Descrição |
|---|---|
| **F_Vendas** | Tabela central do modelo. Reúne as vendas e os campos que a ligam às dimensões (produto, país, segmento, data e faixa de desconto). |

### Dimensões

| Tabela | Descrição |
|---|---|
| **D_Produtos** | Cadastro dos produtos (`id_Produto`) e indicadores de apoio, como média da manufatura e valores máximo e mínimo de venda. |
| **D_Descontos** | Faixas e valores de desconto (`Discount Band`, `Discounts`) por produto. |
| **D_Produto_Detalhes** | Detalhes do produto: preço de fabricação, preço de venda e unidades vendidas. |
| **D_Detalhes** | Detalhes das vendas: país, segmento, mês, custo (`COGS`) e preço de fabricação. |
| **D_Calendario** | Tabela de datas, com ano, mês, dia e número do mês, usada para análises ao longo do tempo. |

## Relacionamentos

A **F_Vendas** fica no centro e as cinco dimensões se conectam a ela:

| Dimensão | Cardinalidade com F_Vendas |
|---|---|
| D_Produtos | Um para muitos (1:N) |
| D_Calendario | Um para muitos (1:N) |
| D_Descontos | Muitos para muitos (N:N) |
| D_Produto_Detalhes | Muitos para muitos (N:N) |
| D_Detalhes | Muitos para muitos (N:N) |

Com essa estrutura, é possível analisar as vendas por produto, desconto, detalhes e período. A **D_Calendario** permite criar medidas e análises com base no tempo.
