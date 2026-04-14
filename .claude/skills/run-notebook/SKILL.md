# Run Notebook Skill

Executar notebooks Databricks via MCP.

---

## Trigger

Use esta skill quando:
- Precisar executar notebook existente
- Rodar análise parametrizada
- Validar notebook antes de agendar

---

## Pré-requisitos

1. Acesso ao MCP `databricks-notebooks`
2. Notebook existente no workspace Databricks
3. Cluster disponível ou permissão para criar

---

## Workflow

### Passo 1: Identificar Notebook

Pergunte ao usuário:
- Qual o path do notebook? (ex: `/Users/user@nubank.com.br/analysis`)
- Quais parâmetros passar?
- Qual cluster usar?

### Passo 2: Ler Notebook (Opcional)

Use o MCP para verificar o conteúdo:

```
Tool: databricks-notebooks.read_notebook
Parameters:
  workspace_path: /Users/user@nubank.com.br/analysis
```

### Passo 3: Listar Clusters Disponíveis

```
Tool: databricks-notebooks.run_code
Parameters:
  code: "dbutils.notebook.list()"
```

### Passo 4: Executar Notebook

```
Tool: databricks-notebooks.run_notebook
Parameters:
  workspace_path: /Users/user@nubank.com.br/analysis
  parameters:
    start_date: "2024-01-01"
    end_date: "2024-01-31"
  cluster_id: [cluster selecionado pelo usuário]
```

### Passo 5: Monitorar Execução

- Verificar status da execução
- Capturar outputs e erros
- Reportar progresso ao usuário

### Passo 6: Coletar Resultados

```
Tool: databricks-notebooks.get_run_output
Parameters:
  run_id: [id da execução]
```

---

## Tratamento de Erros

### Cluster Não Disponível

```
Se cluster estiver offline:
1. Informar usuário
2. Listar clusters alternativos disponíveis
3. Perguntar se deseja iniciar cluster ou usar outro
```

### Erro de Execução

```
Se notebook falhar:
1. Capturar mensagem de erro
2. Identificar célula que falhou
3. Sugerir correções
```

### Timeout

```
Se execução demorar muito:
1. Informar status atual
2. Perguntar se deseja cancelar
3. Sugerir otimizações
```

---

## Boas Práticas

1. **Sempre confirme cluster** com usuário antes de executar
2. **Valide parâmetros** antes de enviar
3. **Monitore custos** de cluster
4. **Salve outputs** importantes

---

## Exemplo de Uso

```
Usuário: Execute o notebook /Users/me/monthly_report com start_date=2024-01-01

Assistente:
1. Verifico os clusters disponíveis...
2. [Lista clusters]
3. Qual cluster deseja usar?

Usuário: Use o cluster "shared-analytics"

Assistente:
1. Executando notebook...
2. Status: Running (2 min)
3. Concluído com sucesso!
4. [Mostra outputs principais]
```

---

## Segurança

- ⚠️ Não execute notebooks que acessam dados sensíveis sem validação
- ⚠️ Confirme parâmetros antes de executar em produção
- ⚠️ Verifique permissões do cluster
