# O Mistério do Festival Ilha do Som

## Integrantes

Gabriel de Alencar Araujo - Ciência de Dados

## Sobre o projeto

Este projeto foi desenvolvido como parte do Desafio 03: O Mistério do Festival Ilha do Som.

O objetivo é investigar os dados de vendas de um festival de música, identificar possíveis problemas operacionais e desenvolver uma rotina em Python para automatizar a geração de relatórios.

## Tecnologias utilizadas

- Python
- Pandas
- Google Colab
- Excel e CSV
- GitHub

## Base de dados

A análise contempla os dias 14 e 15 de novembro de 2026, considerando informações de quatro setores do festival:

- Bar Central
- Bar Lagoa
- Bar Palco Principal
- Praça de Alimentação

A base original continha 134 registros e 9 colunas.

### Tratamento dos dados

Foram realizadas as seguintes operações:

1. Identificação e remoção de 6 registros duplicados.
2. Padronização dos nomes dos setores.
3. Padronização das faixas horárias.
4. Normalização das informações de estoque.
5. Conversão dos valores monetários para formato numérico.
6. Identificação e preservação de 6 registros sem quantidade de vendas informada.

Após o tratamento, a base ficou com 128 registros.

## Principais resultados

| Indicador | Resultado |
|---|---:|
| Faturamento total | R$ 225.993,47 |
| Vendas registradas | 8.772 |
| Transações recusadas | 339 |
| Registros com estoque zerado | 30 |

### Faturamento por setor

| Setor | Faturamento |
|---|---:|
| Praça de Alimentação | R$ 97.455,65 |
| Bar Palco Principal | R$ 45.763,06 |
| Bar Central | R$ 43.726,36 |
| Bar Lagoa | R$ 39.048,40 |

### Principais descobertas

**1. Concentração de problemas após as 20h**

O período entre 20h e 22h apresentou o maior faturamento e concentrou 176 transações recusadas.

**2. Problemas de abastecimento**

A Praça de Alimentação apresentou 16 dos 30 registros de estoque zerado, representando 53,3% das ocorrências.

**3. Transações recusadas**

O Bar Palco Principal apresentou 109 recusas, sendo o setor com maior número de ocorrências.

**4. Comparação entre os dias**

No segundo dia, as transações recusadas aumentaram aproximadamente 24,5%, enquanto o faturamento apresentou redução de 1,25%.

## Recomendações

Com base nos resultados, recomenda-se:

- Revisar o planejamento de abastecimento antes dos horários de pico.
- Investigar os motivos das transações recusadas.
- Avaliar o dimensionamento dos caixas nos períodos de maior movimento.
- Monitorar os indicadores operacionais em intervalos de 30 minutos.

Essas recomendações são baseadas em associações observadas nos dados, sem estabelecer causalidade.

## Automação dos relatórios

Foi desenvolvida uma função em Python que gera automaticamente três relatórios CSV:

- `relatorio_setores.csv`
- `relatorio_horarios.csv`
- `relatorio_dias.csv`

A rotina utiliza a biblioteca Pandas para agrupar os dados e calcular os indicadores.

A geração é executada por meio do notebook no Google Colab. Não foi implementado agendamento automático.

## Como executar

1. Abra o notebook disponível na pasta `notebooks`.
2. Execute as células na ordem apresentada.
3. Carregue a planilha original quando necessário.
4. Execute o tratamento e as análises.
5. Execute a função `gerar_relatorios(df_final)`.
6. Consulte os arquivos CSV gerados na pasta `/content/relatorios`.

## Limitações

- Seis registros não possuem quantidade de vendas informada. Portanto, o total de vendas é parcial.
- As transações recusadas não comprovam perda definitiva de receita.
- Os registros de estoque zerado representam intervalos com indicação de ruptura, não necessariamente eventos independentes.
- A análise foi realizada com os dados disponíveis para os dois dias do festival.
- A automação gera relatórios sob demanda, sem atualização programada.

