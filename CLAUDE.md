# Business Analyst Template - Análise de Dados

Este workspace é configurado para análise de dados e negócios no contexto Nubank.

---

## Seção 0: Acesso Restrito

⚠️ **NUNCA acesse ou modifique arquivos em `.ai/private/`**

Esta pasta contém dados sensíveis, credenciais e informações confidenciais que não devem ser expostas ou modificadas.

---

## Seção 1: Contexto do Workspace

Este é um workspace de **análise de dados e negócios** focado em:

- Exploração e análise de datasets
- Criação de relatórios e dashboards
- Geração de insights para stakeholders
- Documentação de descobertas e recomendações
- Automação de análises recorrentes

### Stack Principal

| Tecnologia | Uso | Prioridade |
|------------|-----|------------|
| **Spark Scala** | Processamento de dados, análises em notebooks Databricks | ⭐ Principal |
| **SQL** | Queries em Databricks/Unity Catalog | ⭐ Principal |
| **Python** | Pandas, NumPy, análise exploratória, visualizações | Secundário |
| **PySpark** | Alternativa ao Scala quando necessário | Secundário |
| **Databricks** | Notebooks, clusters, Delta Lake | Infraestrutura |
| **Visualização** | Matplotlib, Plotly, Seaborn | Complementar |

> **Nota**: Spark Scala é a linguagem preferencial para notebooks Databricks no Nubank, devido à performance nativa com o Spark e convenções estabelecidas.

---

## Seção 2: Guidelines Operacionais

### 2.1 Exploração Antes de Implementar

1. **Sempre explore os dados primeiro** antes de criar análises complexas
2. Verifique schema, tipos de dados e cardinalidade
3. Identifique valores nulos, outliers e inconsistências
4. Documente hipóteses antes de validá-las

### 2.2 Validação de Qualidade

- Verifique a completude dos dados (% de nulls)
- Valide ranges e distribuições esperadas
- Identifique duplicatas e anomalias
- Documente premissas sobre a qualidade

### 2.3 Documentação de Descobertas

- Registre hipóteses testadas (confirmadas e refutadas)
- Documente metodologia e premissas
- Inclua limitações e caveats das análises
- Mantenha histórico de decisões

### 2.4 Reprodutibilidade

- Use seeds para operações aleatórias
- Versione queries e notebooks
- Documente dependências de dados (tabelas, datas)
- Registre parâmetros de filtros aplicados

---

## Seção 3: Regras por Contexto

Consulte as regras específicas em `.claude/rules/`:

| Contexto | Arquivo de Regras | Prioridade |
|----------|-------------------|------------|
| **Spark Scala** | `spark-scala.md` | ⭐ Principal |
| **SQL/Queries** | `sql-analysis.md` | ⭐ Principal |
| Python/Pandas | `python-analysis.md` | Secundário |
| PySpark | `pyspark.md` | Secundário |
| Databricks | `databricks.md` | Infraestrutura |
| Qualidade de Dados | `data-quality.md` | Transversal |
| Visualizações | `visualization.md` | Complementar |
| Estatística | `statistics.md` | Complementar |
| Métricas de Negócio | `business-metrics.md` | Transversal |
| Apresentações | `presentation.md` | Complementar |
| Segurança/LGPD | `security-data.md` | Transversal |

---

## Seção 4: Conteúdo AI para Outputs

### Relatórios e Slides

Ao gerar conteúdo para apresentações:

1. **Estruture em pirâmide invertida**: conclusão → suporte → detalhes
2. **Use visualizações claras**: prefira gráficos simples e diretos
3. **Inclua context e so what**: não apenas "o que" mas "por que importa"
4. **Quantifique impactos**: sempre que possível, traduza em números de negócio

### Templates Disponíveis

Consulte `.ai/public/templates/` para:

- `analysis-template.md` - Estrutura padrão de análise
- `data-dictionary.md` - Template para dicionário de dados
- `findings-report.md` - Template para relatório de descobertas
- `slide-deck.md` - Estrutura para apresentação de insights

---

## Seção 5: Ferramentas de Dados

### MCP Servers Disponíveis

| Ferramenta | Uso |
|------------|-----|
| **Databricks MCP** | Executar notebooks, ler/escrever dados |
| **Google Slides MCP** | Criar apresentações de insights |
| **Google Sheets MCP** | Exportar dados tabulares |
| **Glean** | Buscar documentação e contexto de negócio |
| **ISA Catalog** | Consultar serviços e endpoints de dados |

### Workflow Típico

```
1. Explorar dados (Databricks)
2. Validar qualidade (data-quality-check)
3. Analisar e documentar (notebooks)
4. Gerar visualizações (Python)
5. Publicar resultados (Slides/Sheets)
```

---

## Seção 6: Estrutura de Diretórios

```
.
├── CLAUDE.md                    # Este arquivo
├── .claude/
│   ├── rules/                   # Regras por contexto
│   ├── skills/                  # Skills de automação
│   └── settings.json            # Configurações
├── .ai/
│   ├── private/                 # ⚠️ RESTRITO - não acessar
│   └── public/
│       ├── templates/           # Templates reutilizáveis
│       ├── input/               # Datasets de entrada
│       ├── output/              # Resultados de análises
│       └── notebooks/           # Notebooks de referência
├── notebooks/                   # Notebooks locais
├── queries/                     # Queries SQL organizadas
└── scripts/                     # Scripts Python utilitários
```

---

## Quick Reference

### Comandos Frequentes (Scala)

```scala
// Setup padrão - rodar imports compartilhados
%run "/Users/seu.email@nubank.com.br/Imports_Scala"

// Carregar tabela
val df = spark.table("br__dataset.table_name")

// Exploração rápida
df.limit(100).d

// Filtrar e agregar
df.filter($"event_date" >= "2024-01-01")
  .groupBy("category")
  .agg(countDistinct($"customer__id").as("customers"))
  .orderBy(desc("customers"))
  .d
```

### Comandos Frequentes (SQL)

```sql
-- Verificar estrutura de tabela
DESCRIBE TABLE catalog.schema.table_name;

-- Exploração rápida
SELECT * FROM table LIMIT 100;

-- Contagem de nulls
SELECT COUNT(*) - COUNT(column) as nulls FROM table;
```

### Skills Disponíveis

- `/data-explore` - Workflow de exploração inicial
- `/run-notebook` - Executar notebooks Databricks
- `/create-analysis` - Criar estrutura de nova análise
- `/publish-slides` - Gerar slides com insights
- `/data-quality-check` - Validar qualidade de dataset
- `/sql-optimize` - Otimizar queries SQL
