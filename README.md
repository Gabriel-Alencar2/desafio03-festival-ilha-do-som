

# 🎵 Desafio 03 — O Mistério do Festival Ilha do Som

## 📌 Sobre o projeto

O projeto tem como objetivo investigar os fatores que contribuíram para o prejuízo de aproximadamente 25% nas operações de bares e alimentação do Festival Ilha do Som, realizado em São Luís - MA, apesar do esgotamento dos ingressos.

A análise busca identificar problemas relacionados a filas, estoque e pagamentos, cruzando os relatos do público com os dados de vendas do evento.

## 👥 Integrantes da equipe

| Integrante | Trilha |
|---|---|
| Gabriel de Alencar Araujo | Ciência de Dados |
| Adicionar integrante | Informar trilha |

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

[ acessar a planilha integrada do Squad](https://docs.google.com/spreadsheets/d/1CDWqYvMlq-CDENtBIW1eOqbKSEDw6ydz7UC6hai_NIQ/edit?usp=sharing)

## ⚙️ Metodologia

A análise foi desenvolvida em Python, utilizando as seguintes etapas:

1. Importação, limpeza e padronização da base de vendas.
2. Remoção de duplicidades e validação dos registros.
3. Criação de relatos fictícios para validação da metodologia.
4. Classificação dos relatos por local, faixa horária e motivo.
5. Cruzamento dos dados de vendas e reclamações.
6. Construção dos mapas de calor.
7. Cálculo das variações percentuais de faturamento.
8. Identificação do ponto crítico e elaboração de recomendações.

## 📊 Resultados do tratamento dos dados

| Indicador | Resultado |
|---|---:|
| Registros originais | 134 |
| Registros após tratamento | 128 |
| Registros removidos | 6 |
| Duplicidades restantes | 0 |
| Pontos de venda | 4 |
| Faixas horárias | 4 |
| Faturamento total | R$ 225.993,47 |
| Transações recusadas | 339 |

## 🗺️ Mapas de calor

### Mapa de calor — Vendas

Distribuição do faturamento por ponto de venda e faixa horária, considerando os dois dias do festival.

![Mapa de vendas](imagens/mapa_vendas.png)

### Mapa de calor — Reclamações

Distribuição das reclamações por local e faixa horária, utilizando inicialmente relatos fictícios para validação da metodologia.

![Mapa de reclamações](imagens/mapa_relatos_teste.png)

## 🔍 Respostas às perguntas do desafio

> Os resultados desta seção são provisórios, obtidos a partir de 15 relatos fictícios, dos quais 12 foram classificados como reclamações válidas. Os resultados definitivos serão atualizados após a integração com a equipe de Automação.

### 1. Onde e quando ocorreram mais reclamações?

Na simulação, a Praça de Alimentação apresentou a maior concentração de reclamações, com quatro registros entre 20h e 22h.

### 2. Qual foi o principal motivo de reclamação em cada local?

| Local | Principal motivo | Quantidade |
|---|---|---:|
| Bar Central | Fila | 2 |
| Bar Lagoa | Fila | 2 |
| Bar Palco Principal | Pagamento | 2 |
| Praça de Alimentação | Estoque | 4 |

### 3. Onde as reclamações coincidiram com quedas nas vendas?

Na simulação, o principal ponto crítico identificado foi a Praça de Alimentação, entre 20h e 22h, com quatro reclamações relacionadas ao estoque.

O faturamento passou de R$ 33.803,26 para R$ 27.538,66, representando uma queda de 18,53%, equivalente a R$ 6.264,60.

## ⭐ Análises complementares — Bônus

### Bônus 1 — Média de avaliações por local e horário

Na base fictícia, a Praça de Alimentação apresentou média de 1,25 estrelas entre 20h e 22h.

![Média de avaliações](imagens/bonus_media_estrelas_teste.png)

### Bônus 2 — Concentração de reclamações por autor

Foram identificados 12 autores distintos entre as reclamações válidas da base fictícia, sem concentração de registros em um único autor.

### Bônus 3 — Evolução do faturamento

O maior faturamento ocorreu entre 20h e 22h, totalizando R$ 76.324,11.

![Evolução do faturamento](imagens/bonus_vendas_horario.png)

### Bônus 4 — Correlação entre reclamações e queda nas vendas

Na base fictícia, o coeficiente de correlação de Pearson foi de 0,3530, indicando uma associação linear positiva de intensidade limitada entre a quantidade de reclamações e a intensidade das quedas nas vendas.

A correlação não implica causalidade.

![Correlação](imagens/bonus_correlacao_teste.png)

## 🚨 Resumo integrado

| Campo | Resultado provisório |
|---|---|
| ponto_critico | Praça de Alimentação - 20h às 22h |
| principal_motivo | Estoque |
| qtd_relatos_ponto_critico | 4 |
| variacao_vendas | -18,53% |
| recomendacoes | Monitoramento de estoque, otimização do atendimento e melhoria dos sistemas de pagamento |

Os resultados acima são exclusivamente demonstrativos e serão substituídos pelos resultados obtidos com os relatos reais antes do preenchimento oficial da aba Resumo.

## 💡 Recomendações de melhoria

1. **Monitoramento de estoque:** implementar alertas de disponibilidade e reposição preventiva de produtos nos horários de maior demanda.

2. **Otimização do atendimento:** reforçar as equipes e a quantidade de caixas disponíveis nos períodos de maior movimento, reduzindo filas e desistências.

3. **Melhoria dos sistemas de pagamento:** monitorar transações recusadas, garantir a estabilidade dos sistemas e disponibilizar alternativas de pagamento.

As recomendações são preliminares e serão revisadas após a análise dos relatos reais.


