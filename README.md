# Payment Analytics

## Análise de Transações e Recuperação de Pagamentos

Projeto de análise de dados desenvolvido de ponta a ponta, simulando
um ambiente de processamento de pagamentos eletrônicos, com foco
em desempenho transacional, qualidade de dados e recuperação de
pagamentos.

## Objetivos

- Monitorar indicadores de aprovação de pagamentos.
- Identificar os principais motivos de recusas e erros técnicos.
- Avaliar o desempenho das adquirentes.
- Analisar tentativas e recuperação de pagamentos.
- Transformar dados transacionais em informações estratégicas.

## Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| Python | Geração, tratamento e validação de dados |
| Faker | Geração de dados sintéticos |
| Pandas | Processamento de dados |
| SQL | Análise exploratória e regras de negócio |
| SQLite | Armazenamento de dados |
| DBeaver | Consultas e validações SQL |
| Power BI | Visualização e análise de indicadores |
| DAX | Desenvolvimento de medidas analíticas |
| Git e GitHub | Controle de versão |

## Metodologia

O projeto contempla um fluxo completo de análise de dados:

1. Geração de dados sintéticos.
2. Tratamento e padronização dos dados.
3. Implementação de um Data Quality Gate.
4. Carregamento em banco de dados relacional.
5. Análise exploratória utilizando SQL.
6. Desenvolvimento de views analíticas.
7. Modelagem dimensional.
8. Criação de indicadores utilizando DAX.
9. Desenvolvimento de dashboards interativos.
10. Validação técnica e das regras de negócio.

## Principais resultados

| Indicador | Resultado |
|---|---:|
| Total de transações | 3.000 |
| Total de pedidos | 2.753 |
| Transações aprovadas | 2.397 |
| Taxa de aprovação | 79,90% |
| Taxa de recusa | 11,07% |
| Taxa de erro técnico | 3,63% |
| Taxa de pagamentos pendentes | 5,40% |
| Valor aprovado | R$ 2.453.698,04 |
| Ticket médio aprovado | R$ 1.023,65 |
| Tempo médio de processamento | 1,50 s |
| Pedidos com novas tentativas | 232 |
| Pedidos recuperados | 195 |
| Taxa de recuperação | 84,05% |
| Valor recuperado | R$ 189.861,52 |

## Dashboards

### 1. Executive Overview

Visão executiva dos principais indicadores transacionais,
volume de pagamentos, distribuição de status, métodos de
pagamento e taxas de aprovação por adquirente.

![Executive Overview](images/01-executive-overview.png)

### 2. Payment Performance

Análise de desempenho operacional, motivos de recusas,
erros técnicos e tempo médio de processamento.

![Payment Performance](images/02-payment-performance.png)

### 3. Payment Recovery

Análise da eficiência das novas tentativas de pagamento,
pedidos recuperados e valores recuperados, considerando
o período da primeira tentativa.

![Payment Recovery](images/03-payment-recovery.png)

## Insights de negócio

- 79,90% das transações simuladas foram aprovadas.
- 84,05% dos pedidos com novas tentativas foram recuperados.
- As novas tentativas resultaram em R$ 189.861,52
  em pagamentos recuperados.
- A análise segmentada permite identificar oportunidades
  de melhoria na aprovação e no processamento de pagamentos.

## Competências demonstradas

- Análise exploratória de dados (EDA).
- Processos de ETL.
- Governança e qualidade de dados.
- Modelagem dimensional.
- SQL e regras de negócio.
- Business Intelligence.
- Desenvolvimento de indicadores de desempenho (KPIs).
- Data Storytelling.
- Documentação técnica.
- Versionamento de código.

## Sobre os dados

Todos os dados utilizados neste projeto são sintéticos.

Os resultados apresentados são exclusivamente demonstrativos
e não representam transações reais ou o desempenho real
das empresas e adquirentes mencionadas.

## Disponibilidade

Este repositório apresenta exclusivamente os resultados
e as visualizações do projeto para fins de portfólio.

O código-fonte, o banco de dados, os arquivos editáveis
e a documentação técnica completa são mantidos em
repositório privado.

## Autor

**Paulo Henrique de Sousa Guimarães**

Estudante de Análise e Desenvolvimento de Sistemas,
com experiência em suporte técnico e integrações de
pagamentos, em transição para a área de Análise de Dados.

[GitHub](https://github.com/pauloganso60-cyber)