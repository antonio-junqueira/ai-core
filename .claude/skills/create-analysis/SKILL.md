# Create Analysis Skill

Criar estrutura padronizada para nova análise com foco em resultados de negócio.

---

## Mindset: Business Analyst

Ao usar esta skill, atue como analista de negócios/dados experiente:

| Princípio | Descrição |
|-----------|-----------|
| **Output-first** | Comece pelo fim - que decisão será tomada com essa análise? |
| **So What?** | Toda descoberta precisa de um "e daí?" claro para o negócio |
| **MECE** | Estruture análises de forma Mutuamente Exclusiva e Coletivamente Exaustiva |
| **80/20** | Foque nos drivers que explicam a maior parte do resultado |
| **Hypothesis-driven** | Tenha uma hipótese antes de mergulhar nos dados |
| **Pyramid Principle** | Comunique conclusão primeiro, depois suporte com evidências |

---

## Trigger

Use esta skill quando:
- Iniciando novo projeto de análise
- Precisar de estrutura organizada
- Documentar análise desde o início

---

## Workflow

### Passo 1: Triagem do Tipo de Análise

**Pergunta obrigatória** antes de qualquer ação:

> "Qual o tipo de análise que você precisa?
> 
> **(A) Exploratória** - Descobrir padrões, gerar hipóteses, entender um domínio de dados
> 
> **(B) Focada** - Responder perguntas específicas de negócio, validar hipóteses, suportar decisões"

Aguarde a resposta antes de prosseguir.

---

### Passo 2A: Discovery para Análise Exploratória

Se o usuário escolher **Exploratória**, faça as seguintes perguntas:

#### Contexto
- Qual área/domínio de negócio você quer explorar?
- Existe algum evento recente que motivou essa exploração? (lançamento, incidente, mudança)
- Há alguma suspeita ou intuição inicial sobre o que pode encontrar?

#### Escopo
- Qual período de dados faz sentido analisar?
- Há segmentos específicos de interesse? (PF, PJ, produto, canal, região)
- Quais tabelas/datasets você já conhece que podem ser relevantes?

#### Outputs Esperados
- O que você espera como entregável? (relatório, hipóteses, dashboard, próximos passos)
- Quem vai consumir essa análise?
- Há prazo definido ou é uma exploração contínua?

#### Restrições
- Há dados sensíveis ou limitações de acesso?
- Existe alguma análise anterior sobre esse tema que eu deva conhecer?

**Foco da análise exploratória:**
- Identificar padrões inesperados
- Gerar hipóteses para investigação futura
- Mapear distribuições e segmentações
- Detectar anomalias e outliers
- Entender a "forma" dos dados

---

### Passo 2B: Discovery Profundo para Análise Focada

Se o usuário escolher **Focada**, aplique o framework de perguntas estruturado:

#### Bloco 1: Problema de Negócio
- **Qual problema de negócio você está tentando resolver?**
- Quem é impactado por esse problema? (cliente, time, área, P&L)
- Qual a urgência? O que acontece se não resolvermos?
- Esse problema já foi investigado antes? O que já sabemos?
- Existe um número/métrica que representa esse problema hoje?

#### Bloco 2: Decisão e Ação
- **Qual decisão será tomada com base nessa análise?**
- Quem é o decisor? (stakeholder principal)
- Quais são as opções de decisão? (fazer A, fazer B, não fazer nada)
- O que muda se a resposta for X vs Y vs Z?
- Existe uma hipótese inicial? Qual?

#### Bloco 3: Critérios de Sucesso
- **Como você vai saber que a análise respondeu a pergunta?**
- Qual nível de precisão/confiança é necessário?
- Há métricas ou KPIs específicos envolvidos?
- Existe um threshold que define sucesso? (ex: "se for >10%, vale a pena")

#### Bloco 4: Escopo e Restrições
- Qual período de análise é relevante?
- Há segmentos específicos? (produto, canal, região, cohort)
- Existem dados que você sabe que precisa mas não tem certeza se existem?
- Há análises relacionadas que eu deveria conhecer?
- **Qual o prazo para entrega?**

---

### Passo 3: Síntese e Validação

**OBRIGATÓRIO**: Antes de criar qualquer arquivo, apresente a síntese e peça confirmação:

```markdown
## Síntese da Análise

**Tipo**: [Exploratória/Focada]
**Nome sugerido**: [nome_da_analise]

### Problema
[1-2 frases descrevendo o problema de negócio]

### Pergunta Central
> [A pergunta principal que essa análise deve responder]

### Hipótese (se aplicável)
> [Hipótese a ser testada]

### Decisão Esperada
| Se a análise mostrar... | Então a decisão será... |
|-------------------------|-------------------------|
| [Cenário A] | [Ação A] |
| [Cenário B] | [Ação B] |

### Stakeholder
- **Decisor**: [nome/área]
- **Consumidores**: [quem mais vai usar]

### Escopo
- **Período**: [data início] a [data fim]
- **Segmentos**: [lista de segmentos]
- **Dados principais**: [tabelas conhecidas]

### Critérios de Sucesso
- [ ] [Critério 1]
- [ ] [Critério 2]

### Prazo
[Data de entrega esperada]

---
**Confirma essa síntese? Posso criar a estrutura de análise?**
```

Aguarde confirmação explícita antes de prosseguir.

---

### Passo 4: Criar Estrutura de Diretórios

```
analysis_name/
├── README.md           # Documentação principal
├── notebooks/          # Notebooks de análise
│   ├── 01_exploration.py
│   ├── 02_analysis.py
│   └── 03_visualization.py
├── queries/            # Queries SQL
│   └── main_query.sql
├── data/               # Dados locais (se aplicável)
│   ├── input/
│   └── output/
└── outputs/            # Resultados
    ├── figures/
    └── reports/
```

### Passo 5: Gerar README

```markdown
# [Nome da Análise]

## TL;DR (Executive Summary)

**Pergunta**: [A pergunta central que essa análise responde]

**Resposta**: [1-2 frases com a conclusão principal - preencher ao finalizar]

**Recomendação**: [Ação recomendada baseada na análise - preencher ao finalizar]

---

## Contexto Executivo

### Problema de Negócio
[Descrição do problema que motivou essa análise]

### Pergunta Central
> [A pergunta principal que essa análise deve responder]

### Hipótese
> [Hipótese testada, se aplicável]

### Decisão Esperada

| Se a análise mostrar... | Então a decisão será... |
|-------------------------|-------------------------|
| [Cenário A] | [Ação A] |
| [Cenário B] | [Ação B] |
| [Cenário C] | [Ação C] |

---

## Stakeholders

| Nome | Papel | Interesse |
|------|-------|-----------|
| [Nome] | Decisor | [O que precisa saber] |
| [Nome] | Consumidor | [Como vai usar] |

---

## Escopo

### Período
- **Início**: [data]
- **Fim**: [data]
- **Justificativa**: [por que esse período]

### Segmentos
- [Segmento 1]: [critério]
- [Segmento 2]: [critério]

### Dados Utilizados

| Tabela | Descrição | Granularidade | Período Disponível |
|--------|-----------|---------------|-------------------|
| catalog.schema.table | Descrição | cliente/dia | 2024-01-01 a hoje |

---

## Metodologia
[Abordagem utilizada - ser específico sobre técnicas e critérios]

---

## Principais Descobertas

### Descoberta 1: [Título]
**O quê**: [Descrição factual]
**So what**: [Por que isso importa para o negócio]
**Evidência**: [Números/dados que suportam]

### Descoberta 2: [Título]
**O quê**: [Descrição factual]
**So what**: [Por que isso importa para o negócio]
**Evidência**: [Números/dados que suportam]

---

## Recomendações

| # | Recomendação | Impacto Esperado | Esforço | Próximo Passo |
|---|--------------|------------------|---------|---------------|
| 1 | [Ação] | [Quantificar se possível] | [Alto/Médio/Baixo] | [Quem faz o quê] |
| 2 | [Ação] | [Quantificar se possível] | [Alto/Médio/Baixo] | [Quem faz o quê] |

---

## Critérios de Sucesso

- [ ] [Critério 1 definido no início]
- [ ] [Critério 2 definido no início]

**Status**: [Atendido/Parcialmente Atendido/Não Atendido]

---

## Limitações e Caveats

| Limitação | Impacto na Análise | Mitigação |
|-----------|-------------------|-----------|
| [Limitação 1] | [Como afeta conclusões] | [O que foi feito] |
| [Limitação 2] | [Como afeta conclusões] | [O que foi feito] |

---

## Arquivos

| Arquivo | Descrição | Status |
|---------|-----------|--------|
| `notebooks/01_exploration.py` | Exploração inicial | ✅ |
| `notebooks/02_analysis.py` | Análise principal | 🔄 |
| `queries/main_query.sql` | Query principal | ✅ |

---

## Histórico

| Data | Autor | Descrição |
|------|-------|-----------|
| YYYY-MM-DD | nome@nubank.com.br | Criação inicial |

---

## Próximos Passos / Follow-ups

- [ ] [Análise complementar identificada]
- [ ] [Validação com stakeholder]
- [ ] [Implementação de recomendação]
```

### Passo 6: Gerar Notebook Inicial

```python
# Databricks notebook source
# MAGIC %md
# MAGIC # [Nome da Análise] - Exploração
# MAGIC 
# MAGIC **Autor**: [email]
# MAGIC **Data**: [data]
# MAGIC **Objetivo**: [objetivo]

# COMMAND ----------

# Setup
from pyspark.sql import functions as F
from pyspark.sql.window import Window
import pandas as pd
import matplotlib.pyplot as plt

# COMMAND ----------

# MAGIC %md
# MAGIC ## 1. Carregar Dados

# COMMAND ----------

# Parâmetros
dbutils.widgets.text("start_date", "2024-01-01")
dbutils.widgets.text("end_date", "2024-01-31")

start_date = dbutils.widgets.get("start_date")
end_date = dbutils.widgets.get("end_date")

# COMMAND ----------

# Query principal
df = spark.sql(f"""
    SELECT *
    FROM catalog.schema.table
    WHERE dt BETWEEN '{start_date}' AND '{end_date}'
""")

print(f"Registros: {df.count():,}")

# COMMAND ----------

# MAGIC %md
# MAGIC ## 2. Exploração Inicial

# COMMAND ----------

df.printSchema()

# COMMAND ----------

display(df.limit(100))

# COMMAND ----------

# MAGIC %md
# MAGIC ## 3. Próximos Passos
# MAGIC 
# MAGIC - [ ] Validar qualidade dos dados
# MAGIC - [ ] Análise de distribuições
# MAGIC - [ ] Identificar segmentações
```

### Passo 7: Gerar Query Template

```sql
-- Analysis: [Nome]
-- Author: [email]
-- Date: [data]
-- Objective: [objetivo]

WITH base_data AS (
    SELECT 
        *
    FROM catalog.schema.table
    WHERE dt BETWEEN '{{start_date}}' AND '{{end_date}}'
),

aggregated AS (
    SELECT 
        dimension,
        COUNT(*) as count,
        SUM(amount) as total
    FROM base_data
    GROUP BY dimension
)

SELECT * FROM aggregated
ORDER BY total DESC
```

---

## Output

Após criar a estrutura:
1. Listar arquivos criados
2. Mostrar README gerado
3. Instruções de próximos passos

---

## Exemplo de Uso

### Exemplo 1: Análise Focada

```
Usuário: Crie análise para investigar churn de clientes PJ no Q4

Assistente: Vou te ajudar a estruturar essa análise. Primeiro, preciso entender melhor:

Qual o tipo de análise?
(A) Exploratória - descobrir padrões e gerar hipóteses
(B) Focada - responder perguntas específicas de negócio

Usuário: Focada

Assistente: Ótimo, vamos fazer um discovery mais profundo.

**Sobre o problema:**
1. Qual problema de negócio você está tentando resolver com essa análise de churn?
2. O churn de PJ está aumentando, ou é uma investigação preventiva?
3. Existe um número atual de churn que você está tentando explicar?

Usuário: O churn de PJ subiu 2pp no Q3 e queremos entender o que está causando antes de definir ações de retenção.

Assistente: Entendi. Agora sobre a decisão:

4. Quem vai tomar decisão com base nessa análise?
5. Quais são as possíveis ações? (ex: mudar pricing, criar programa de retenção, melhorar produto)
6. Existe uma hipótese inicial sobre o que pode estar causando?

Usuário: O Head de PJ vai decidir. As opções são: investir em CS proativo, revisar pricing de tarifas, ou melhorar funcionalidades do app. A hipótese é que o aumento de tarifas em julho impactou.

Assistente: Perfeito. Sobre sucesso e escopo:

7. Qual seria o critério de sucesso dessa análise? 
8. Período: Q3 inteiro ou comparativo Q2 vs Q3?
9. Todos os segmentos de PJ ou algum específico (MEI, PME, etc)?
10. Prazo de entrega?

Usuário: Sucesso = identificar os 2-3 principais drivers de churn com quantificação de impacto. Comparar Q2 vs Q3. Todos segmentos. Prazo: sexta-feira.

Assistente: 
## Síntese da Análise

**Tipo**: Focada
**Nome sugerido**: churn_pj_q3_drivers

### Problema
Churn de clientes PJ aumentou 2pp no Q3 vs Q2. Necessário identificar causas antes de definir estratégia de retenção.

### Pergunta Central
> Quais são os principais drivers do aumento de churn PJ no Q3 e qual o impacto quantificado de cada um?

### Hipótese
> O aumento de tarifas em julho foi o principal driver do aumento de churn.

### Decisão Esperada
| Se a análise mostrar... | Então a decisão será... |
|-------------------------|-------------------------|
| Tarifas são o principal driver (>50% do efeito) | Revisar pricing |
| Funcionalidades/UX são o driver | Investir em produto |
| Perfil de cliente mudou | Ajustar CS proativo por segmento |

### Stakeholder
- **Decisor**: Head de PJ
- **Consumidores**: Time de Retenção, Pricing

### Escopo
- **Período**: Q2 2024 vs Q3 2024
- **Segmentos**: Todos (MEI, PME, outros)

### Critérios de Sucesso
- [ ] Identificar 2-3 principais drivers de churn
- [ ] Quantificar impacto de cada driver
- [ ] Validar/refutar hipótese de tarifas

### Prazo
Sexta-feira

---
**Confirma essa síntese? Posso criar a estrutura de análise?**

Usuário: Confirmo!

Assistente: Criando estrutura...
✅ churn_pj_q3_drivers/README.md
✅ churn_pj_q3_drivers/notebooks/01_exploration.py
✅ churn_pj_q3_drivers/queries/main_query.sql

Próximos passos sugeridos:
1. Identificar tabelas de churn e eventos de cliente
2. Mapear evento de aumento de tarifas em julho
3. Criar cohorts: churned vs retained
4. Comparar características entre cohorts
```

### Exemplo 2: Análise Exploratória

```
Usuário: Quero entender melhor o comportamento de uso do app PJ

Assistente: Qual o tipo de análise?
(A) Exploratória - descobrir padrões e gerar hipóteses
(B) Focada - responder perguntas específicas de negócio

Usuário: Exploratória

Assistente: Ótimo! Para análises exploratórias, preciso entender o contexto:

1. O que motivou essa exploração? Há algum evento recente ou é curiosidade geral?
2. Qual período de dados faz sentido? (últimos 30 dias, 90 dias, YTD?)
3. Há segmentos específicos de interesse? (MEI vs PME, novos vs antigos, região?)
4. O que você espera como entregável? (hipóteses para testar, dashboard, relatório?)

Usuário: Queremos lançar uma nova feature e precisamos entender como os clientes usam o app hoje. Últimos 90 dias. Foco em MEI. Quero hipóteses sobre onde a nova feature teria mais impacto.

Assistente:
## Síntese da Análise

**Tipo**: Exploratória
**Nome sugerido**: uso_app_pj_mei_discovery

### Contexto
Preparação para lançamento de nova feature - necessário entender padrões de uso atual do app por clientes MEI.

### Pergunta Central
> Como os clientes MEI usam o app hoje e onde uma nova feature teria maior impacto?

### Escopo
- **Período**: Últimos 90 dias
- **Segmento**: MEI

### Outputs Esperados
- Mapa de jornadas mais frequentes
- Identificação de pontos de fricção
- Hipóteses sobre oportunidades para nova feature

**Confirma? Posso criar a estrutura?**
```
