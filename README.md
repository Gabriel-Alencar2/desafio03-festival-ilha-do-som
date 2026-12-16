


# 🎵 Desafio 03 — O Mistério do Festival Ilha do Som

## 📌 Sobre o projeto

O projeto tem como objetivo investigar os fatores que contribuíram para o prejuízo de aproximadamente 25% nas operações de bares e alimentação do Festival Ilha do Som, realizado em São Luís - MA, apesar do esgotamento dos ingressos.

A análise busca identificar problemas relacionados a filas, estoque e pagamentos, cruzando os relatos do público com os dados de vendas dos dias 14 e 15 de novembro de 2026.

## 👥 Integrantes da equipe

| Integrante | Trilha |
|---|---|
| Gabriel de Alencar Araujo | Ciência de Dados |
| Mário Henrique Bezerra Rocha | Ciência de Dados |
| Adriele Frazão Gonçalves | Ciência de Dados |
| Deborah Clarice Lima Silva | Ciência de Dados |
| Joalisson Fonteles | Automação e IA |
| Glenda Tereza Matos Ribeiro | Automação e IA |

## 🛠️ Tecnologias utilizadas

- Python
- Pandas
- Matplotlib
- Seaborn
- OpenPyXL
- Google Colab
- Google Sheets
- GitHub

## 🔗 Planilha integrada do Squad

[Acessar a planilha integrada do Squad](https://docs.google.com/spreadsheets/d/1W8wAsautAbSz0mfe8f1ipkcfVwPBbOHIKEblHu594bQ/edit?usp=drivesdk)

## ⚙️ Metodologia

A análise foi desenvolvida em Python, utilizando as seguintes etapas:

1. Importação, limpeza e padronização da base de vendas.
2. Remoção de duplicidades e validação dos registros.
3. Utilização de relatos fictícios para validação inicial da metodologia.
4. Importação e tratamento dos relatos reais coletados pela equipe de Automação.
5. Classificação dos relatos por local, faixa horária e motivo.
6. Cruzamento dos dados de vendas e reclamações dos dois dias do festival.
7. Construção dos mapas de calor.
8. Cálculo das variações percentuais de faturamento.
9. Identificação do ponto crítico e elaboração de recomendações.
10. Desenvolvimento de análises complementares.

## 📊 Resultados do tratamento dos dados

| Indicador | Resultado |
|---|---:|
| Registros originais de vendas | 134 |
| Registros após tratamento | 128 |
| Registros removidos | 6 |
| Duplicidades restantes | 0 |
| Pontos de venda | 4 |
| Faixas horárias | 4 |
| Faturamento total | R$ 225.993,47 |
| Transações recusadas | 339 |
| Total de relatos reais | 49 |
| Reclamações válidas | 39 |
| Relatos não classificados como problemas | 10 |
| IDs de relatos duplicados | 0 |
| Datas inválidas | 0 |
| Registros do cruzamento | 16 |

### Distribuição das reclamações por motivo

| Motivo | Quantidade |
|---|---:|
| Fila | 14 |
| Pagamento | 13 |
| Estoque | 12 |
| **Total** | **39** |

## 🗺️ Mapas de calor

### Mapa de calor — Vendas

Distribuição do faturamento por ponto de venda e faixa horária, considerando os dois dias do festival.

![Mapa de calor de vendas](imagens/mapa_vendas.png)

### Mapa de calor — Reclamações

Distribuição das reclamações reais por local e faixa horária.

![Mapa de calor de reclamações](imagens/mapa_relatos.png)

## 🔍 Respostas às perguntas do desafio

### 1. Onde e quando ocorreram mais reclamações?

A Praça de Alimentação apresentou a maior concentração de reclamações em uma única faixa horária, com 10 registros entre 20h e 22h, representando aproximadamente 25,64% das 39 reclamações válidas.

Considerando todas as faixas horárias, o Bar Central apresentou o maior número de reclamações, totalizando 12 registros.

### 2. Qual foi o principal motivo de reclamação em cada local?

| Local | Fila | Estoque | Pagamento | Principal motivo | Total |
|---|---:|---:|---:|---|---:|
| Bar Central | 5 | 4 | 3 | Fila | 12 |
| Bar Lagoa | 3 | 1 | 3 | Fila / Pagamento | 7 |
| Bar Palco Principal | 3 | 2 | 4 | Pagamento | 9 |
| Praça de Alimentação | 3 | 5 | 3 | Estoque | 11 |
| **Total** | **14** | **12** | **13** | — | **39** |

### 3. Onde as reclamações coincidiram com quedas nas vendas?

Foram identificadas cinco situações em que as reclamações coincidiram com reduções no faturamento em relação à faixa horária anterior.

| Local | Horário | Reclamações | Variação nas vendas |
|---|---|---:|---:|
| Praça de Alimentação | 20h - 22h | 10 | -18,53% |
| Bar Central | 22h - 00h | 5 | -33,90% |
| Bar Palco Principal | 22h - 00h | 3 | -20,02% |
| Praça de Alimentação | 22h - 00h | 1 | -20,97% |
| Bar Lagoa | 22h - 00h | 1 | -13,74% |

O principal ponto crítico identificado foi a Praça de Alimentação, entre 20h e 22h, por apresentar a maior quantidade de reclamações entre os locais e horários com queda no faturamento.

O faturamento passou de R$ 33.803,26 para R$ 27.538,66, representando uma redução de 18,53%, equivalente a R$ 6.264,60.

Nesse período, foram registradas quatro reclamações relacionadas ao estoque, três relacionadas a filas e três relacionadas a pagamentos.

## ⭐ Análises complementares — Bônus

### Bônus 1 — Média de avaliações por local e horário

A Praça de Alimentação apresentou média de 1,60 estrela entre 20h e 22h, reforçando a identificação desse período como ponto crítico.

A menor média registrada foi de 1,33 estrela no Bar Palco Principal, entre 22h e 00h.

![Mapa de calor das avaliações](imagens/bonus_media_estrelas.png)

### Bônus 2 — Concentração de reclamações por autor

Foram identificados 39 autores distintos entre as 39 reclamações válidas.

Cada autor registrou apenas uma reclamação, representando aproximadamente 2,56% do total.

Portanto, não foi identificada concentração de reclamações em um único autor.

### Bônus 3 — Evolução do faturamento

O maior faturamento ocorreu entre 20h e 22h, totalizando R$ 76.324,11.

| Faixa horária | Faturamento |
|---|---:|
| 16h - 18h | R$ 29.467,78 |
| 18h - 20h | R$ 60.887,22 |
| 20h - 22h | R$ 76.324,11 |
| 22h - 00h | R$ 59.314,36 |

![Evolução do faturamento](imagens/bonus_vendas_horario.png)

### Bônus 4 — Correlação entre reclamações e queda nas vendas

O coeficiente de correlação de Pearson foi de 0,2858, indicando uma associação linear positiva fraca entre a quantidade de reclamações e a intensidade das quedas no faturamento.

Foram analisadas 12 combinações de local e faixa horária com faturamento anterior disponível. As faixas com crescimento receberam intensidade de queda igual a zero.

A correlação não implica causalidade.

![Correlação entre reclamações e vendas](imagens/bonus_correlacao.png)

## 🚨 Resumo integrado

| Campo | Resultado definitivo |
|---|---|
| ponto_critico | Praça de Alimentação - 20h às 22h |
| principal_motivo | Estoque |
| qtd_relatos_ponto_critico | 10 |
| variacao_vendas | -18,53% |
| recomendacoes | Monitoramento de estoque, otimização do atendimento e melhoria dos sistemas de pagamento. |

## 💡 Recomendações de melhoria

1. **Monitoramento de estoque:** implementar alertas de disponibilidade e reposição preventiva de produtos, especialmente na Praça de Alimentação antes das 20h.

2. **Otimização do atendimento:** reforçar as equipes e aumentar a disponibilidade de caixas nos períodos de maior demanda, reduzindo filas e desistências.

3. **Melhoria dos sistemas de pagamento:** monitorar transações recusadas, garantir a estabilidade das maquininhas e disponibilizar alternativas de pagamento.

## 📝 Conclusão

A análise integrada dos dados de vendas e dos relatos do público identificou problemas operacionais relacionados a estoque, filas e pagamentos.

A Praça de Alimentação, entre 20h e 22h, foi identificada como o principal ponto crítico, concentrando 10 reclamações e apresentando uma redução de 18,53% no faturamento em relação à faixa horária anterior.

Os resultados indicam que melhorias na gestão de estoque, na capacidade de atendimento e na infraestrutura de pagamentos podem contribuir para reduzir problemas operacionais em futuras edições do festival.

Embora os dados demonstrem coincidências entre reclamações e quedas no faturamento, não é possível atribuir integralmente o prejuízo do evento a esses fatores sem informações adicionais.



