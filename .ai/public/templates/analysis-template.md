# [Nome da Análise]

## Metadata

| Campo | Valor |
|-------|-------|
| **Autor** | nome@nubank.com.br |
| **Data de Criação** | YYYY-MM-DD |
| **Última Atualização** | YYYY-MM-DD |
| **Status** | Em Progresso / Concluída / Arquivada |
| **Stakeholders** | Nomes dos interessados |

---

## 1. Contexto e Objetivo

### Contexto de Negócio

[Descreva o contexto que motivou esta análise. Qual problema de negócio estamos tentando resolver?]

### Pergunta Principal

> [Qual é a pergunta central que esta análise busca responder?]

### Perguntas Secundárias

1. [Pergunta secundária 1]
2. [Pergunta secundária 2]
3. [Pergunta secundária 3]

### Hipóteses Iniciais

1. **H1**: [Hipótese 1]
2. **H2**: [Hipótese 2]

---

## 2. Dados Utilizados

### Fontes de Dados

| Tabela | Descrição | Período | Granularidade |
|--------|-----------|---------|---------------|
| catalog.schema.table1 | Descrição | 2024-01-01 a 2024-01-31 | Transação |
| catalog.schema.table2 | Descrição | 2024-01-01 a 2024-01-31 | Cliente |

### Filtros Aplicados

- **Período**: [datas]
- **Segmento**: [filtros de segmento]
- **Outros**: [outros filtros relevantes]

### Qualidade dos Dados

| Métrica | Valor | Status |
|---------|-------|--------|
| Completude | X% | ✅ |
| Duplicatas | X | ✅ |
| Outliers | X | ⚠️ |

### Limitações

- [Limitação 1 dos dados]
- [Limitação 2 dos dados]

---

## 3. Metodologia

### Abordagem

[Descreva a abordagem metodológica utilizada]

### Etapas da Análise

1. **Exploração Inicial**: Entendimento da estrutura dos dados
2. **Limpeza**: Tratamento de nulls, outliers, duplicatas
3. **Análise**: [Tipo de análise realizada]
4. **Validação**: Verificação de resultados

### Ferramentas

- PySpark para processamento
- Python/Pandas para análise
- Matplotlib/Plotly para visualização

### Métricas Definidas

| Métrica | Definição | Fórmula |
|---------|-----------|---------|
| Métrica 1 | O que mede | Como calcular |
| Métrica 2 | O que mede | Como calcular |

---

## 4. Análise e Descobertas

### Visão Geral

[Resumo de alto nível das descobertas]

### Descoberta 1: [Título]

**Insight**: [Descrição clara do insight]

**Evidência**:
- [Dado/métrica que suporta]
- [Visualização ou tabela]

**Implicação**: [O que isso significa para o negócio]

### Descoberta 2: [Título]

**Insight**: [Descrição clara do insight]

**Evidência**:
- [Dado/métrica que suporta]

**Implicação**: [O que isso significa para o negócio]

### Descoberta 3: [Título]

**Insight**: [Descrição clara do insight]

**Evidência**:
- [Dado/métrica que suporta]

**Implicação**: [O que isso significa para o negócio]

---

## 5. Hipóteses: Validação

| Hipótese | Resultado | Evidência |
|----------|-----------|-----------|
| H1: [descrição] | ✅ Confirmada / ❌ Refutada | [Resumo da evidência] |
| H2: [descrição] | ⚠️ Parcialmente confirmada | [Resumo da evidência] |

---

## 6. Recomendações

### Recomendação 1: [Ação específica]

- **Por quê**: [Justificativa baseada em dados]
- **Impacto esperado**: [Quantificação se possível]
- **Próximo passo**: [Ação imediata]

### Recomendação 2: [Ação específica]

- **Por quê**: [Justificativa baseada em dados]
- **Impacto esperado**: [Quantificação se possível]
- **Próximo passo**: [Ação imediata]

---

## 7. Próximos Passos

- [ ] [Ação 1] - Responsável - Prazo
- [ ] [Ação 2] - Responsável - Prazo
- [ ] [Ação 3] - Responsável - Prazo

---

## 8. Apêndice

### A. Queries Principais

```sql
-- Query principal
SELECT ...
```

### B. Código Relevante

```python
# Código de análise
...
```

### C. Visualizações Adicionais

[Gráficos e tabelas de suporte]

### D. Glossário

| Termo | Definição |
|-------|-----------|
| Termo 1 | Definição |
| Termo 2 | Definição |

---

## Histórico de Revisões

| Data | Autor | Alteração |
|------|-------|-----------|
| YYYY-MM-DD | nome@nubank.com.br | Criação inicial |
| YYYY-MM-DD | nome@nubank.com.br | Adicionado X |
