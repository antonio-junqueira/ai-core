# Publish Slides Skill

Gerar apresentação de slides com insights da análise.

---

## Trigger

Use esta skill quando:
- Análise concluída e pronta para apresentar
- Precisar compartilhar descobertas com stakeholders
- Documentar insights em formato visual

---

## Pré-requisitos

1. Acesso ao MCP `slides-writer`
2. Insights estruturados da análise
3. Visualizações exportadas (PNG)

---

## Workflow

### Passo 0: Solicitar Material de Referência (OBRIGATÓRIO)

Antes de qualquer ação, pergunte ao usuário:

> **Você tem uma apresentação de referência para seguir o padrão visual?**
> 
> 1. **Template estruturado** - Deck com placeholders para duplicar e substituir
> 2. **Deck de inspiração** - Apresentação para extrair cores/layouts
> 3. **Nenhum** - Usar padrão Nubank default

Aguarde a resposta e o link/URL da apresentação (se opção 1 ou 2).

#### Se opção 1 (Template estruturado):
- Obtenha URL/ID da apresentação template
- Liste os slides do template para mapear placeholders
- Workflow seguirá **Modo Duplicação** (ver Passo 0.2)

#### Se opção 2 (Deck de inspiração):
- Obtenha URL/ID da apresentação de referência  
- Execute extração de padrões visuais (ver Passo 0.1)
- Workflow seguirá **Modo Extração**

#### Se opção 3 (Nenhum):
- Informar que usará cores Nubank default (#820AD1, #1A1A1A, #FFFFFF)
- Workflow seguirá **Modo Default**

---

### Passo 0.1: Extração de Padrões Visuais (Modo Extração)

Se o usuário escolheu opção 2, extraia padrões da apresentação de referência:

```
Tool: slides-writer.slides_getSlideElements
Parameters:
  presentationId: [URL ou ID fornecido]
  slideIndex: 0  # Começar pela capa
```

Repita para slides 1-4 (ou até o total de slides).

#### Informações a Extrair:

1. **Cores**:
   - Background dos slides
   - Cor de texto principal
   - Cor de destaque/accent
   - Cores de gráficos (se houver)

2. **Layouts identificados**:
   - Capa: posição do título, subtítulo, logo
   - Conteúdo: posição do título, área de corpo
   - Dados: posição de gráficos, tabelas

3. **Padrões de texto**:
   - Tamanho de títulos
   - Tamanho de corpo
   - Alinhamentos

#### Documentar padrões extraídos:

```markdown
## Padrões Extraídos de [Nome do Deck]

### Cores
- Background: #FFFFFF
- Texto principal: #1A1A1A  
- Accent: #820AD1
- Secundário: #6B7280

### Layouts
- Título: topo, centralizado, 28pt
- Corpo: abaixo do título, esquerda, 14pt
- Rodapé: bottom-right, 10pt
```

---

### Passo 0.2: Modo Duplicação (Template Estruturado)

Se o usuário escolheu opção 1 (template com placeholders):

1. **Listar slides do template**:
```
Tool: slides-writer.slides_getSlideElements
Parameters:
  presentationId: [template_id]
  slideIndex: [0, 1, 2, ...]
```

2. **Identificar placeholders** (texto entre colchetes ou {{}}):
   - {{TITULO}}
   - {{DATA}}
   - {{INSIGHT_1}}
   - [GRAFICO_1]

3. **Duplicar slides do template para nova apresentação**:
```
Tool: slides-writer.slides_duplicateSlide
Parameters:
  presentationId: [template_id]
  slideIndex: [index]
```

4. **Substituir placeholders**:
```
Tool: slides-writer.slides_replaceAllText
Parameters:
  presentationId: [nova_apresentacao]
  findText: "{{TITULO}}"
  replaceText: "Análise de Churn Q4 2024"
```

5. **Substituir imagens placeholder**:
```
Tool: slides-writer.slides_replaceImage
Parameters:
  presentationId: [id]
  objectId: [placeholder_image_id]
  imageUrl: [url_do_novo_grafico]
```

---

### Passo 1: Coletar Informações

Pergunte ao usuário:
- Título da apresentação
- Público-alvo (executivo, técnico, misto)
- Principais insights a destacar
- Recomendações

**Confirme o modo de criação** (definido no Passo 0):
- [ ] Modo Duplicação (template estruturado)
- [ ] Modo Extração (deck de inspiração)
- [ ] Modo Default (padrão Nubank)

### Passo 2: Definir Estrutura

```markdown
1. **Capa**
   - Título
   - Autor
   - Data

2. **Agenda**
   - Contexto
   - Metodologia
   - Descobertas
   - Recomendações

3. **Contexto/Objetivo**
   - Por que essa análise?
   - Pergunta de negócio

4. **Metodologia** (opcional para técnico)
   - Dados utilizados
   - Abordagem

5-7. **Descobertas**
   - Um insight por slide
   - Visualização + takeaway

8. **Recomendações**
   - Ações propostas
   - Impacto esperado

9. **Próximos Passos**
   - Timeline
   - Responsáveis

10. **Apêndice**
    - Detalhes técnicos
    - Backup
```

### Passo 3: Preparar Conteúdo

Para cada slide de insight:

```markdown
## Título do Slide
[Afirmação clara do insight - não descrição]

### Visualização
[Caminho para imagem ou descrição do gráfico]

### Key Takeaways
- Ponto 1: [dado + interpretação]
- Ponto 2: [dado + interpretação]

### Speaker Notes
[Contexto adicional para apresentador]
```

### Passo 4: Criar Apresentação via MCP

```
Tool: slides-writer.create_presentation
Parameters:
  title: "Análise de Churn PJ - Q4 2024"
```

### Passo 5: Adicionar Slides

Para cada slide:

```
Tool: slides-writer.add_slide
Parameters:
  presentation_id: [id]
  layout: TITLE_AND_BODY
  title: "Clientes PJ de alto valor têm 2x mais churn"
  body: |
    • Segmento representa 15% dos clientes mas 40% da receita
    • Churn aumentou de 5% para 10% no último trimestre
    • Principal causa: falta de produtos específicos
```

### Passo 6: Adicionar Imagens

```
Tool: slides-writer.add_image
Parameters:
  presentation_id: [id]
  slide_index: 3
  image_path: "outputs/figures/churn_trend.png"
```

### Passo 7: Aplicar Formatação Final

#### Se Modo Duplicação:
- Formatação já vem do template original
- Verificar se todos os placeholders foram substituídos
- Remover slides não utilizados do template

#### Se Modo Extração:
Aplicar cores e estilos extraídos no Passo 0.1:

```
Tool: slides-writer.slides_updateShapeProperties
Parameters:
  presentationId: [id]
  objectId: [shape_id]
  fillColor: "[cor_accent_extraida]"
```

```
Tool: slides-writer.slides_replaceTextWithStyle
Parameters:
  presentationId: [id]
  findText: "[texto]"
  replaceText: "**[texto destacado]**"
```

#### Se Modo Default:
Aplicar paleta Nubank padrão:

| Elemento | Cor |
|----------|-----|
| Background | #FFFFFF |
| Accent/Destaque | #820AD1 (roxo Nubank) |
| Texto principal | #1A1A1A |
| Texto secundário | #6B7280 |

```
Tool: slides-writer.slides_updateShapeProperties
Parameters:
  presentationId: [id]
  objectId: [shape_id]
  fillColor: "#820AD1"
```

---

## Templates de Slides

### Slide de Insight

```
┌─────────────────────────────────────────────────┐
│ [Insight em forma de afirmação]                 │
├─────────────────────────────────────────────────┤
│                                                 │
│              [GRÁFICO/VISUAL]                   │
│                                                 │
├─────────────────────────────────────────────────┤
│ • Takeaway 1: dado + implicação                 │
│ • Takeaway 2: dado + implicação                 │
│                                           fonte │
└─────────────────────────────────────────────────┘
```

### Slide de Recomendação

```
┌─────────────────────────────────────────────────┐
│ Recomendação: [Ação em verbo imperativo]        │
├─────────────────────────────────────────────────┤
│                                                 │
│ Por quê:              │ Impacto esperado:       │
│ • Razão 1             │ • R$ XXM em receita     │
│ • Razão 2             │ • XX% redução churn     │
│ • Razão 3             │ • XX clientes retidos   │
│                                                 │
├─────────────────────────────────────────────────┤
│ Próximo passo imediato: [Ação específica]       │
└─────────────────────────────────────────────────┘
```

---

## Output

Ao final, forneça:
1. Link para a apresentação
2. Resumo dos slides criados
3. Sugestões de melhorias

---

## Exemplo de Uso

### Exemplo 1: Com Template Estruturado (Modo Duplicação)

```
Usuário: Crie slides com os insights da análise de churn

Assistente: Você tem uma apresentação de referência para seguir o padrão visual?
1. Template estruturado
2. Deck de inspiração  
3. Nenhum (padrão Nubank)

Usuário: 1, aqui está o link: https://docs.google.com/presentation/d/abc123

Assistente:
1. Analisando template... 8 slides encontrados
2. Placeholders identificados: 
   - {{TITULO}}, {{DATA}}, {{AUTOR}}
   - {{INSIGHT_1}}, {{INSIGHT_2}}, {{INSIGHT_3}}
   - [GRAFICO_1], [GRAFICO_2]
3. Duplicando estrutura do template...
4. Substituindo placeholders com insights da análise...
5. Inserindo visualizações nos locais marcados...
6. ✅ Apresentação criada
7. Link: [URL da nova apresentação]
```

### Exemplo 2: Com Deck de Inspiração (Modo Extração)

```
Usuário: Crie slides, use esse deck como referência visual: 
https://docs.google.com/presentation/d/xyz789

Assistente:
1. Extraindo padrões visuais do deck de referência...
   
   ## Padrões Extraídos
   - Cores: #820AD1 (accent), #1A1A1A (texto), #F5F5F5 (bg)
   - Layout títulos: topo-esquerda, bold, 24pt
   - Layout corpo: centralizado, 14pt
   
2. Coletando informações da análise...
3. Criando apresentação "Análise de Churn PJ - Q4 2024"
4. Aplicando padrões visuais extraídos...
5. 9 slides criados seguindo o estilo de referência
6. Link: [URL da apresentação]
```

### Exemplo 3: Sem Referência (Modo Default)

```
Usuário: Crie slides com os insights da análise de churn

Assistente: Você tem uma apresentação de referência?

Usuário: 3 (nenhum)

Assistente:
1. Usando padrão visual Nubank default
   - Accent: #820AD1 (roxo)
   - Texto: #1A1A1A
   - Background: #FFFFFF
2. Criando apresentação "Análise de Churn PJ - Q4 2024"
3. Slides criados:
   - Capa
   - Agenda  
   - Contexto
   - 4 slides de descobertas
   - Recomendações
   - Próximos passos
4. Link: [URL da apresentação]
```

---

## Boas Práticas

1. **Um insight por slide** - não sobrecarregue
2. **Títulos são afirmações** - não descrições
3. **Visualizações simples** - fácil de entender em 5 segundos
4. **Quantifique impactos** - sempre que possível
5. **Prepare backup** - antecipe perguntas
