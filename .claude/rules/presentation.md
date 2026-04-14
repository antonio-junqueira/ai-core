# Presentation Rules

Regras para estruturação de insights em slides e relatórios.

---

## Princípio da Pirâmide

### Estrutura

1. **Conclusão/Recomendação** (primeiro!)
2. **Argumentos de Suporte**
3. **Dados e Evidências**

### Exemplo

❌ **Não faça:**
```
"Analisamos 1M de transações, calculamos métricas X, Y, Z, 
fizemos testes estatísticos, e concluímos que devemos 
investir no segmento A."
```

✅ **Faça:**
```
"Recomendamos investir no segmento A.
- Representa 40% da receita com apenas 15% dos clientes
- Crescimento de 25% YoY vs 10% de outros segmentos
- NPS 20 pontos acima da média"
```

---

## Estrutura de Slides

### Slide de Título

```markdown
# [Verbo de Ação] [Objeto] [Resultado/Impacto]

Exemplo:
"Expandir portfólio de crédito pode aumentar receita em R$50M"
```

### Slide de Análise

```
┌─────────────────────────────────────────────────┐
│ Título: Afirmação clara do insight              │
├─────────────────────────────────────────────────┤
│                                                 │
│    [Visualização Principal]                     │
│                                                 │
├─────────────────────────────────────────────────┤
│ Key takeaways:                                  │
│ • Ponto 1                                       │
│ • Ponto 2                                       │
│                                                 │
│ Fonte: dataset, período                         │
└─────────────────────────────────────────────────┘
```

### Slide de Recomendação

```
┌─────────────────────────────────────────────────┐
│ Recomendação: [Ação específica]                 │
├─────────────────────────────────────────────────┤
│                                                 │
│ Por quê:              │ Próximos passos:        │
│ • Razão 1             │ 1. Ação imediata        │
│ • Razão 2             │ 2. Ação curto prazo     │
│ • Razão 3             │ 3. Ação médio prazo     │
│                                                 │
│ Impacto esperado: R$ XXM / XX% improvement      │
└─────────────────────────────────────────────────┘
```

---

## Storytelling com Dados

### Framework SCQA

1. **Situation**: Contexto atual
2. **Complication**: O problema/oportunidade
3. **Question**: A pergunta a ser respondida
4. **Answer**: A recomendação

### Exemplo

```
SITUATION: "O segmento PJ representa 30% dos clientes."

COMPLICATION: "Mas contribui com apenas 10% da receita, 
e o churn é 2x maior que PF."

QUESTION: "Como podemos aumentar retenção e receita de PJ?"

ANSWER: "Três iniciativas: programa de fidelidade, 
crédito especializado, e atendimento dedicado."
```

---

## Visualizações para Apresentações

### Regras

- **Um insight por gráfico**
- **Destaque o que importa** (cores, anotações)
- **Remova ruído** (gridlines excessivas, legendas desnecessárias)
- **Título = Insight**, não descrição

### Títulos de Gráficos

❌ **Não faça:**
```
"Receita por Mês em 2024"
```

✅ **Faça:**
```
"Receita cresceu 15% em Q4, impulsionada por Dezembro"
```

---

## Formatação de Números

### Arredondamento

| Contexto | Precisão |
|----------|----------|
| Valores grandes | R$ 1.5M, R$ 350K |
| Percentuais | 12.3% (uma casa decimal) |
| Variações | +15%, -8% |
| Proporções | 3 em cada 10 |

### Comparações

```
✅ "Crescimento de 25% (vs meta de 20%)"
✅ "R$ 50M acima do esperado"
✅ "2x maior que período anterior"
```

---

## Executive Summary

### Estrutura

```markdown
## Sumário Executivo

### Objetivo
Uma frase sobre o propósito da análise.

### Principais Descobertas
1. [Insight principal com impacto]
2. [Segundo insight mais importante]
3. [Terceiro insight]

### Recomendações
1. [Ação prioritária] → Impacto: R$ XX
2. [Segunda ação] → Impacto: XX%

### Próximos Passos
- [ ] Ação imediata (esta semana)
- [ ] Validação com stakeholders
- [ ] Implementação piloto
```

---

## Apêndice e Backup

### O que incluir no Apêndice

- Metodologia detalhada
- Queries/código utilizados
- Tabelas completas de dados
- Análises complementares
- Limitações e caveats

### Estrutura

```
Slides Principais: 5-10 slides (storytelling)
Apêndice: Quantos forem necessários (backup)
```

---

## Checklist de Apresentação

### Antes de Apresentar

- [ ] Cada slide tem uma mensagem clara?
- [ ] Visualizações estão legíveis?
- [ ] Números estão formatados consistentemente?
- [ ] Fontes de dados estão citadas?
- [ ] Há backup para perguntas?
- [ ] Recomendações são acionáveis?

### Perguntas Frequentes para Preparar

1. "De onde vêm esses dados?"
2. "Qual o intervalo de confiança?"
3. "Por que não considerou X?"
4. "Qual o custo de implementar?"
5. "Qual o timeline?"

---

## Anti-Patterns

1. **Slides cheios de texto** - use bullet points concisos
2. **Gráficos sem contexto** - sempre inclua comparativo
3. **Conclusão no final** - comece com a recomendação
4. **Jargão excessivo** - adapte ao público
5. **Muitos decimais** - arredonde apropriadamente
6. **Falta de "so what"** - sempre explique a implicação
