
# 🎵 Desafio 03 — O Mistério do Festival Ilha do Som

## 📌 Sobre o projeto

Este projeto foi desenvolvido com o objetivo de investigar os fatores que contribuíram para o prejuízo de aproximadamente 25% nas operações de bares e alimentação do Festival Ilha do Som, realizado em São Luís - MA, apesar do esgotamento dos ingressos.

A análise busca identificar problemas relacionados a filas, indisponibilidade de estoque e falhas de pagamento, cruzando os relatos do público com os dados de vendas do evento.

## 👥 Integrantes da equipe

| Integrante | Trilha |
|---|---|
| Gabriel de Alencar Araujo | Ciência de Dados |
| Adicionar integrante | Informar trilha |

## 🎯 Objetivos

- Identificar os locais e horários com maior concentração de reclamações.
- Identificar os principais motivos de reclamação em cada ponto de venda.
- Verificar a relação entre reclamações e quedas no faturamento.
- Identificar o ponto crítico da operação.
- Elaborar recomendações baseadas em dados.
- Integrar os resultados com a equipe de Automação.

## 🛠️ Tecnologias utilizadas

- Python
- Pandas
- Matplotlib
- Seaborn
- OpenPyXL
- Google Colab
- Google Sheets
- Git e GitHub

## 📂 Estrutura do repositório

​```
desafio03-festival-ilha-do-som/
│
├── dados/
│   ├── vendas_original.csv
│   ├── vendas_tratada.csv
│   └── relatos_teste.csv
│
├── analise/
│   ├── analise.ipynb
│   └── requirements.txt
│
├── imagens/
│   ├── mapa_vendas.png
│   ├── mapa_relatos_teste.png
│   ├── bonus_media_estrelas_teste.png
│   ├── bonus_vendas_horario.png
│   └── bonus_correlacao_teste.png
│
├── relatorios/
│
└── README.md
​```

## 🔗 Fontes de dados

- [Site oficial do festival](https://ilha-do-som.lovable.app/)
- [Página de feedback](https://ilha-do-som.lovable.app/feedback)
- [Base oficial de vendas](https://docs.google.com/spreadsheets/d/14GR12s0WB86Ew1_jHdAqYQtolxg8VNIOZexwCBgcTms/edit)
- [Base oficial de relatos](https://docs.google.com/spreadsheets/d/1Zz6Aa09Vd7Wtu05gt6RCZ0juXn0Z7IXGUIs82TMk29g/edit)
- [Planilha integrada do Squad](https://docs.google.com/spreadsheets/d/1CDWqYvMlq-CDENtBIW1eOqbKSEDw6ydz7UC6hai_NIQ/edit)

## ⚙️ Metodologia

O desenvolvimento do projeto foi dividido nas seguintes etapas:

1. Importação da base original de vendas.
2. Padronização dos dados e formatos monetários.
3. Identificação e remoção de registros duplicados.
4. Validação dos dados tratados.
5. Criação de relatos fictícios para testes.
6. Classificação dos relatos por local, horário e motivo.
7. Agrupamento e cruzamento das bases de vendas e reclamações.
8. Desenvolvimento de mapas de calor.
9. Cálculo das variações percentuais de faturamento.
10. Identificação do ponto crítico da operação.
11. Desenvolvimento de análises complementares.
12. Integração com a equipe de Automação.

## 📊 Resultados do tratamento de dados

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

### Faturamento por ponto de venda

| Ponto de venda | Faturamento |
|---|---:|
| Bar Central | R$ 43.726,36 |
| Bar Lagoa | R$ 39.048,40 |
| Bar Palco Principal | R$ 45.763,06 |
| Praça de Alimentação | R$ 97.455,65 |
| **Total** | **R$ 225.993,47** |

### Faturamento por faixa horária

| Faixa horária | Faturamento |
|---|---:|
| 16h - 18h | R$ 29.467,78 |
| 18h - 20h | R$ 60.887,22 |
| 20h - 22h | R$ 76.324,11 |
| 22h - 00h | R$ 59.314,36 |

## 🗺️ Mapas de calor

### Mapa de calor — Vendas

O mapa apresenta a distribuição do faturamento por ponto de venda e faixa horária, considerando os dois dias do festival.

![Mapa de vendas](imagens/mapa_vendas.png)

### Mapa de calor — Reclamações

O mapa apresenta a concentração de reclamações por local e horário, utilizando inicialmente uma base fictícia para validação da metodologia.

![Mapa de reclamações](imagens/mapa_relatos_teste.png)

## 🧪 Validação com relatos fictícios

Foram criados 15 relatos fictícios para testar o funcionamento da análise antes da integração com os dados reais da equipe de Automação.

| Indicador | Resultado |
|---|---:|
| Total de relatos fictícios | 15 |
| Reclamações válidas | 12 |
| Relatos excluídos da análise de problemas | 3 |
| Reclamações de estoque | 5 |
| Reclamações de fila | 4 |
| Reclamações de pagamento | 3 |

Os resultados desta etapa são exclusivamente demonstrativos e não representam as conclusões oficiais do festival.

## 🔍 Respostas às perguntas do desafio

### 1. Onde e quando ocorreram mais reclamações?

Durante os testes, a maior concentração de reclamações ocorreu na Praça de Alimentação, entre 20h e 22h, com quatro registros.

### 2. Qual foi o principal motivo de reclamação em cada local?

| Local | Principal motivo | Quantidade |
|---|---|---:|
| Bar Central | Fila | 2 |
| Bar Lagoa | Fila | 2 |
| Bar Palco Principal | Pagamento | 2 |
| Praça de Alimentação | Estoque | 4 |

### 3. Onde as reclamações coincidiram com quedas nas vendas?

Na simulação, o principal ponto crítico identificado foi a Praça de Alimentação, entre 20h e 22h, com quatro reclamações relacionadas ao estoque e uma redução de 18,53% no faturamento em relação à faixa horária anterior.

As vendas passaram de R$ 33.803,26 para R$ 27.538,66, representando uma redução de R$ 6.264,60.

**Atenção:** as respostas acima utilizam relatos fictícios e serão atualizadas após a integração dos dados reais.

## 📉 Variações negativas de faturamento

| Local | Faixa horária | Variação |
|---|---|---:|
| Bar Central | 22h - 00h | -33,90% |
| Bar Lagoa | 22h - 00h | -13,74% |
| Bar Palco Principal | 22h - 00h | -20,02% |
| Praça de Alimentação | 20h - 22h | -18,53% |
| Praça de Alimentação | 22h - 00h | -20,97% |

## ⭐ Análises complementares — Bônus

### Bônus 1 — Média de avaliações por local e horário

Análise da média de estrelas atribuídas aos pontos de venda, permitindo identificar períodos com menor satisfação do público.

![Média de avaliações](imagens/bonus_media_estrelas_teste.png)

### Bônus 2 — Concentração de reclamações por autor

Análise da frequência de reclamações por autor, permitindo identificar possíveis concentrações de registros em determinados usuários.

Na base de testes, foram identificados 12 autores distintos, sem repetição entre as reclamações válidas.

### Bônus 3 — Evolução do faturamento

Análise da evolução das vendas ao longo das faixas horárias do festival.

O maior faturamento ocorreu entre 20h e 22h, totalizando R$ 76.324,11.

![Evolução das vendas](imagens/bonus_vendas_horario.png)

### Bônus 4 — Correlação entre reclamações e queda nas vendas

Foi utilizado o coeficiente de correlação de Pearson para avaliar a associação entre a quantidade de reclamações e a intensidade das quedas no faturamento.

Na base de testes, foi obtido um coeficiente de aproximadamente 0,3530, indicando uma associação linear positiva de intensidade limitada.

A correlação não implica causalidade.

![Correlação](imagens/bonus_correlacao_teste.png)

## 🚨 Resumo integrado

A tabela abaixo apresenta os cinco campos destinados à integração com a equipe de Automação.

| Campo | Resultado provisório |
|---|---|
| ponto_critico | Praça de Alimentação - 20h às 22h |
| principal_motivo | Estoque |
| qtd_relatos_ponto_critico | 4 |
| variacao_vendas | -18,53% |
| recomendacoes | Monitoramento de estoque, reforço operacional e melhoria dos sistemas de pagamento |

Os valores acima foram obtidos durante os testes e não devem ser utilizados para o envio do relatório oficial à diretoria.

## 💡 Recomendações preliminares

### 1. Monitoramento de estoque

Implementar mecanismos de acompanhamento de estoque em tempo real, com alertas de disponibilidade e reposição preventiva nos horários de maior demanda.

### 2. Otimização do atendimento

Reforçar as equipes e a quantidade de caixas disponíveis nos períodos de maior movimento, reduzindo filas e possíveis desistências de compra.

### 3. Melhoria dos sistemas de pagamento

Monitorar transações recusadas, garantir a estabilidade da infraestrutura de pagamentos e disponibilizar alternativas em caso de falhas.

As recomendações definitivas serão revisadas após a análise dos relatos reais.

## 🤝 Integração com a Automação

A equipe de Ciência de Dados é responsável pelo tratamento, cruzamento e interpretação das informações.

A equipe de Automação é responsável pela coleta dos relatos reais e pela integração dos resultados com o fluxo automatizado de comunicação.

Após a disponibilização dos relatos reais, os resultados serão atualizados na aba Resumo da planilha integrada para o envio do relatório à diretoria.

## ▶️ Como executar o projeto

1. Clone ou baixe este repositório.
2. Instale as bibliotecas presentes no arquivo requirements.txt.
3. Abra o arquivo analise/analise.ipynb no Google Colab.
4. Disponibilize a base original de vendas no ambiente de execução.
5. Execute as células do notebook na ordem apresentada.

Instalação das dependências:

​```bash
pip install -r analise/requirements.txt
​```

## 📋 Status do projeto

- [x] Importação da base de vendas
- [x] Tratamento e validação dos dados
- [x] Criação dos relatos fictícios
- [x] Cruzamento das bases
- [x] Desenvolvimento dos mapas de calor
- [x] Identificação do ponto crítico simulado
- [x] Desenvolvimento dos quatro bônus
- [x] Organização do repositório
- [x] Documentação provisória
- [ ] Importação dos relatos reais
- [ ] Atualização dos gráficos e resultados
- [ ] Preenchimento da aba Resumo
- [ ] Integração final com a Automação
- [ ] Validação e entrega definitiva

## 🏁 Conclusão

O projeto demonstra como a análise de dados pode contribuir para a identificação de problemas operacionais, relacionando informações financeiras com a experiência do público.

A metodologia desenvolvida encontra-se validada por meio de testes, permitindo que os resultados sejam atualizados após a disponibilização dos relatos reais e utilizados como suporte à tomada de decisões.


