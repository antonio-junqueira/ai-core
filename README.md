# AI Core

Repositório de templates e ferramentas de IA para análise de dados.

## Business Analyst Template

Template de Claude Code otimizado para análise de dados no contexto Nubank.

### Stack Principal

| Tecnologia | Uso | Prioridade |
|------------|-----|------------|
| **Spark Scala** | Processamento de dados, análises em notebooks Databricks | ⭐ Principal |
| **SQL** | Queries em Databricks/Unity Catalog | ⭐ Principal |
| **Python** | Pandas, NumPy, análise exploratória, visualizações | Secundário |
| **PySpark** | Alternativa ao Scala quando necessário | Secundário |

### Estrutura

```
.
├── CLAUDE.md              # Configuração principal do Claude Code
├── .claude/
│   ├── rules/             # Regras por contexto
│   └── skills/            # Skills de automação
├── .ai/
│   ├── private/           # Dados sensíveis (não commitados)
│   └── public/templates/  # Templates reutilizáveis
├── notebooks/             # Notebooks locais
├── queries/               # Queries SQL organizadas
└── scripts/               # Scripts utilitários
```

### Skills Disponíveis

| Skill | Descrição |
|-------|-----------|
| `/data-explore` | Workflow de exploração inicial de dados |
| `/run-notebook` | Executar notebooks Databricks |
| `/create-analysis` | Criar estrutura de nova análise |
| `/publish-slides` | Gerar slides com insights |
| `/data-quality-check` | Validar qualidade de dataset |
| `/sql-optimize` | Otimizar queries SQL |

### Como Usar

1. Clone este repositório
2. Abra no Cursor com Claude Code habilitado
3. Use as skills disponíveis para suas análises
