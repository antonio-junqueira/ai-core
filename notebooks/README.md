# Notebooks

Este diretório contém notebooks de análise locais.

## Estrutura

```
notebooks/
├── exploration/     # Notebooks de exploração inicial
├── analysis/        # Notebooks de análise principal
└── adhoc/           # Análises pontuais
```

## Convenções

### Nomenclatura

```
[número]_[descrição]_[data].py

Exemplos:
01_exploration_customers_2024-01.py
02_analysis_churn_2024-01.py
```

### Estrutura de Notebook

```python
# Databricks notebook source
# MAGIC %md
# MAGIC # Título
# MAGIC 
# MAGIC **Autor**: nome@nubank.com.br
# MAGIC **Data**: YYYY-MM-DD
# MAGIC **Objetivo**: [descrição]

# COMMAND ----------

# Setup e imports

# COMMAND ----------

# Parâmetros

# COMMAND ----------

# Carregamento de dados

# COMMAND ----------

# Análise

# COMMAND ----------

# Conclusões
```

## Boas Práticas

1. **Documente o propósito** no início do notebook
2. **Use parâmetros** via widgets para flexibilidade
3. **Versione no git** após cada mudança significativa
4. **Limpe outputs** antes de commitar
5. **Nomeie células** com %md para contexto
