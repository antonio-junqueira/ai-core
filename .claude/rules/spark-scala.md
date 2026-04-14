# Spark Scala Rules

Regras para análise de dados com Spark Scala em notebooks Databricks.

> **Baseado em**: Padrões observados nos notebooks Databricks da companhia (NF Web Deep Dive, OKRs, Bank Statement, Guardrails GBA, Rollout NF Customers, etc.)

---

## Índice

1. [Setup Padrão](#setup-padrão)
2. [Acesso a Dados](#acesso-a-dados)
3. [Transformações](#transformações)
4. [Joins](#joins)
5. [Agregações](#agregações)
6. [Window Functions](#window-functions)
7. [⚡ Otimizações de Performance](#-otimizações-de-performance) ← **IMPORTANTE**
8. [Funções Reutilizáveis](#funções-reutilizáveis)
9. [UDFs](#udfs-user-defined-functions)
10. [Persistência](#persistência)
11. [Anti-Patterns e Refatorações](#anti-patterns-e-refatorações)

---

## Setup Padrão

### Imports Compartilhados

Sempre inicie notebooks com o arquivo de imports padrão:

```scala
%run "/Users/seu.email@nubank.com.br/Imports_Scala"
```

### Imports Essenciais (se não usar arquivo compartilhado)

```scala
import java.sql.Date
import java.time.{LocalDate, LocalDateTime}
import java.time.temporal._

import org.apache.spark.sql.{Column, DataFrame, Dataset, SparkSession}
import org.apache.spark.sql.expressions.{Window, WindowSpec}
import org.apache.spark.sql.functions._
import org.apache.spark.sql.types._

import spark.implicits._
```

### Helper para Display

```scala
// Extensão para facilitar visualização
implicit class DFDisplayer(df: DataFrame) {
  def d = display(df)
  def head(n: Int = 5) = display(df.limit(n))
  def c = df.columns.sorted.foreach(println)
}
```

---

## Acesso a Dados

### Carregar Tabelas

```scala
// Padrão: usar spark.table com nome completo
val events = spark.table("br__dataset.pj_web_app_events")

val customers = spark.table("br__dataset.customer_key_integrity_company")

val nfs = spark.table("br__contract.nf_orchestrator__nfs")
```

### Seleção de Colunas

Use a sintaxe `$"column"` para referências a colunas:

```scala
val df = spark.table("br__dataset.table_name")
  .select($"customer__id", $"event_date", $"amount")
```

### Renomear Colunas

```scala
val partners = spark.table("br__dataset.pj_companies_partners_and_members")
  .select($"company__customer_id", $"person__customer_id")
  .withColumnRenamed("company__customer_id", "customer__id")
```

---

## Transformações

### Filtros

```scala
// Filtro simples
val filtered = events
  .filter($"event_name" === "webapp_account_selection_pj")
  .filter($"event_date" >= "2024-07-01")

// Filtro com múltiplas condições
val activeCustomers = customers
  .filter($"savings_account_current_status" =!= "savings_account_status__canceled")
  .filter($"customer_type" === "company")

// Filtro com contains
val smalls = df
  .filter($"richarlysson_segments".contains("Small"))

// Filtro com lista de valores
val testers = df
  .filter(col("customer__id").isin("uuid-1", "uuid-2", "uuid-3"))
```

### Transformações com withColumn

```scala
val transformed = df
  .withColumn("event_date", to_date($"created_at"))
  .withColumn("month", date_format($"event_date", "yyyy-MM"))
  .withColumn("year", year($"event_date"))
```

### Condicionais com when/otherwise

```scala
val withCategory = df
  .withColumn("customer__id", 
    when($"customer_id_pj" =!= "", $"customer_id_pj")
    .otherwise(when($"customer_id".isNotNull, $"customer_id")
    .otherwise("unknown")))

// Múltiplas condições
val withSegment = df
  .withColumn("segment",
    when($"revenue" > 100000, "Large")
    .otherwise(when($"revenue" > 10000, "Medium")
    .otherwise("Small")))
```

### Tratamento de Strings

```scala
// Normalização de acentos (padrão usado em endereços/cidades)
val normalized = df
  .withColumn("city", regexp_replace($"city", "á", "a"))
  .withColumn("city", regexp_replace($"city", "é", "e"))
  .withColumn("city", regexp_replace($"city", "í", "i"))
  .withColumn("city", regexp_replace($"city", "ó", "o"))
  .withColumn("city", regexp_replace($"city", "ú", "u"))
  .withColumn("city", regexp_replace($"city", "ã", "a"))
  .withColumn("city", regexp_replace($"city", "õ", "o"))
  .withColumn("city", regexp_replace($"city", "ç", "c"))
```

---

## Joins

### Inner Join

```scala
val result = events
  .join(customers, Seq("customer__id"), "inner")
```

### Left Join

```scala
val enriched = events
  .join(richarlysson, Seq("customer__id"), "left")
```

### Left Anti Join (exclusão)

```scala
// Clientes que NÃO estão no holdout
val treatment = allCustomers
  .join(holdout, Seq("customer__id"), "left_anti")
```

### Join com Colunas Diferentes

```scala
val joined = df
  .join(partners, $"user_id" === $"person__customer_id", "left")
```

---

## Agregações

### GroupBy Básico

```scala
val monthly = df
  .groupBy("month")
  .agg(countDistinct($"customer__id").as("customers"))
  .orderBy("month")
```

### Múltiplas Agregações

```scala
val summary = df
  .groupBy("category", "month")
  .agg(
    countDistinct($"customer__id").as("customers"),
    sum($"amount").as("total_amount"),
    avg($"amount").as("avg_amount"),
    count("*").as("transactions")
  )
  .orderBy(desc("total_amount"))
```

### Cálculo de Percentuais

```scala
val total = df.agg(countDistinct($"customer__id")).collect()(0).getLong(0)

val bySegment = df
  .groupBy("segment")
  .agg(countDistinct($"customer__id").as("customers"))
  .withColumn("percentage", $"customers" / total * 100)
  .orderBy(desc("percentage"))
```

### Agregação com Literal para Join

```scala
val withTotal = df
  .groupBy("category")
  .agg(countDistinct($"customer__id").as("customers"))
  .withColumn("to_join", lit(1))
  .join(
    totalDf.withColumn("to_join", lit(1)), 
    Seq("to_join"), 
    "left"
  )
  .withColumn("rate", $"customers" / $"total_customers" * 100)
```

---

## Window Functions

### Ranking

```scala
val windowSpec = Window.partitionBy("customer__id").orderBy(desc("event_date"))

val ranked = df
  .withColumn("rank", row_number().over(windowSpec))
  .filter($"rank" === 1)
```

### Running Total

```scala
val windowSpec = Window.partitionBy("customer__id").orderBy("event_date")

val withRunning = df
  .withColumn("running_total", sum($"amount").over(windowSpec))
```

### Lead/Lag para Sequência de Eventos

```scala
// Padrão usado em análise de funil (NF Web Deep Dive)
val windowSpec = Window.partitionBy("customer__id").orderBy("event_timestamp")

// ❌ EVITAR: Repetir lead() várias vezes manualmente
val dfManual = df
  .withColumn("next_event_1", lead($"event_name", 1).over(windowSpec))
  .withColumn("next_event_2", lead($"event_name", 2).over(windowSpec))
  .withColumn("next_event_3", lead($"event_name", 3).over(windowSpec))
  // ... repetindo N vezes

// ✅ MELHOR: Usar função para gerar colunas
def addLeadColumns(df: DataFrame, col: String, n: Int, windowSpec: WindowSpec): DataFrame = {
  (1 to n).foldLeft(df) { (accDf, i) =>
    accDf.withColumn(s"${col}_$i", lead(accDf(col), i).over(windowSpec))
  }
}

val dfOptimized = addLeadColumns(df, "event_name", 10, windowSpec)
```

---

## ⚡ Otimizações de Performance

### 1. Filter Pushdown - Filtre o Mais Cedo Possível

```scala
// ❌ LENTO: Filtrar depois de join grande
val slow = spark.table("br__dataset.pj_web_app_events")
  .join(customers, Seq("customer__id"))
  .filter($"event_date" >= "2024-07-01")

// ✅ RÁPIDO: Filtrar ANTES do join
val fast = spark.table("br__dataset.pj_web_app_events")
  .filter($"event_date" >= "2024-07-01")  // filtro primeiro!
  .join(customers, Seq("customer__id"))
```

### 2. Selecione Apenas Colunas Necessárias

```scala
// ❌ LENTO: Carregar todas as colunas
val slow = spark.table("br__dataset.customer_key_integrity_company")

// ✅ RÁPIDO: Selecionar apenas o necessário
val fast = spark.table("br__dataset.customer_key_integrity_company")
  .select($"customer__id", $"member__person_customer_id", $"savings_account_current_status")
```

### 3. Broadcast Join para Tabelas Pequenas

```scala
import org.apache.spark.sql.functions.broadcast

// ❌ SEM BROADCAST: Shuffle em ambas tabelas
val slow = eventsLarge
  .join(richarlysson, Seq("customer__id"), "left")

// ✅ COM BROADCAST: Tabela pequena vai para todos os executors
val fast = eventsLarge
  .join(broadcast(richarlysson), Seq("customer__id"), "left")

// Usar broadcast quando tabela lookup < 100MB
// Exemplos de tabelas pequenas no Nubank:
// - pj_richarlysson_segments (segmentação)
// - pj_cnae_frequency_tagging (mapeamento CNAE)
// - correios (CEP -> cidade)
```

### 4. Cache Estratégico de DataFrames Reutilizados

```scala
// ❌ SEM CACHE: Recomputa o mesmo DataFrame várias vezes
val base = spark.table("br__dataset.pj_web_app_events")
  .filter($"event_date" >= "2024-01-01")
  .join(customers, Seq("customer__id"))

val analysis1 = base.groupBy("month").agg(...)
val analysis2 = base.filter($"event_name" === "login").agg(...)
val analysis3 = base.filter($"event_name" === "nf_created").agg(...)

// ✅ COM CACHE: Computa uma vez, reutiliza
val base = spark.table("br__dataset.pj_web_app_events")
  .filter($"event_date" >= "2024-01-01")
  .join(customers, Seq("customer__id"))
  .cache()

// Força materialização do cache
base.count()

val analysis1 = base.groupBy("month").agg(...)
val analysis2 = base.filter($"event_name" === "login").agg(...)
val analysis3 = base.filter($"event_name" === "nf_created").agg(...)

// Limpar cache quando não precisar mais
base.unpersist()
```

### 5. Coalesce ao Invés de When/Otherwise Aninhado

```scala
// ❌ VERBOSE: When/otherwise aninhado para nulls
val verbose = df
  .withColumn("customer__id", 
    when($"customer_id_pj" =!= "", $"customer_id_pj")
    .otherwise(when($"customer_id".isNotNull, $"customer_id")
    .otherwise(when($"user_id".isNotNull, $"user_id")
    .otherwise("unknown"))))

// ✅ SIMPLES: Usar coalesce para sequência de fallbacks
val simple = df
  .withColumn("customer__id", 
    coalesce(
      when($"customer_id_pj" =!= "", $"customer_id_pj"),
      $"customer_id",
      $"user_id",
      lit("unknown")
    ))
```

### 6. Evite Collect em Dados Grandes

```scala
// ❌ PERIGOSO: Traz todos os dados para o driver
val dangerous = df.collect()  // OutOfMemoryError em datasets grandes

// ✅ SEGURO: Agregar primeiro, collect depois
val safe = df
  .groupBy("category")
  .agg(sum($"amount"))
  .collect()  // OK porque é agregado

// ✅ SEGURO: Usar take() com limite
val sample = df.take(100)
```

### 7. Repartition vs Coalesce

```scala
// Repartition: Shuffle completo (mais caro, mas equilibra partições)
// Usar quando precisa aumentar partições ou redistribuir
df.repartition(100)
df.repartition($"customer__id")  // reparticiona por coluna

// Coalesce: Sem shuffle (mais barato, mas pode desbalancear)
// Usar quando precisa DIMINUIR partições (ex: antes de salvar)
df.coalesce(10)
```

### 8. Otimização de Strings Repetitivas

```scala
// ❌ LENTO: Múltiplos regexp_replace encadeados
val slow = df
  .withColumn("city", regexp_replace($"city", "á", "a"))
  .withColumn("city", regexp_replace($"city", "é", "e"))
  .withColumn("city", regexp_replace($"city", "í", "i"))
  // ... mais 10 linhas

// ✅ RÁPIDO: UDF única ou translate
val accentMap = Map(
  'á' -> 'a', 'é' -> 'e', 'í' -> 'i', 'ó' -> 'o', 'ú' -> 'u',
  'ã' -> 'a', 'õ' -> 'o', 'ç' -> 'c'
)

val removeAccents = udf((s: String) => 
  if (s == null) null 
  else accentMap.foldLeft(s) { case (str, (from, to)) => str.replace(from, to) }
)

val fast = df.withColumn("city", removeAccents($"city"))

// ✅ ALTERNATIVA: Usar translate (built-in, mais rápido que UDF)
val fast2 = df.withColumn("city", 
  translate($"city", "áéíóúãõç", "aeiouaoc"))
```

### 9. Evite Joins Repetidos

```scala
// ❌ LENTO: Join com a mesma tabela múltiplas vezes
val step1 = events.join(partners, $"user_id" === $"person__customer_id", "left")
val step2 = step1.join(partners, $"customer_id" === $"person__customer_id", "left")

// ✅ MELHOR: Preparar lookup table uma vez
val partnersLookup = partners
  .select($"person__customer_id", $"company__customer_id")
  .cache()

val result = events
  .join(partnersLookup.withColumnRenamed("company__customer_id", "pj_from_user"), 
        $"user_id" === $"person__customer_id", "left")
  .join(partnersLookup.withColumnRenamed("company__customer_id", "pj_from_customer"), 
        $"customer_id" === $"person__customer_id", "left")
```

### 10. Persistir DataFrames Intermediários em Parquet

```scala
// Para análises muito grandes, salvar intermediário em S3
val heavyTransformation = spark.table("huge_table")
  .filter(...)
  .join(...)
  .groupBy(...)
  .agg(...)

// Salvar checkpoint
heavyTransformation.write
  .mode("overwrite")
  .parquet("s3://nu-tmp/momo/checkpoint_analysis.parquet")

// Ler checkpoint nas próximas células
val checkpoint = spark.read.parquet("s3://nu-tmp/momo/checkpoint_analysis.parquet")
```

---

## Funções Reutilizáveis

### Funções de Agregação com Intervalos de Confiança

```scala
// Padrão usado em Guardrails GBA
def metricsWithConfidence(
  groupCols: Seq[String], 
  metricCols: Seq[String], 
  stacked: Boolean = false
)(df: DataFrame): DataFrame = {
  val operations = Seq("avg", "stddev", "count", "sum")
  
  val exprs = metricCols.flatMap(c => Seq(
    avg(col(c)).alias(s"avg_$c"),
    stddev(col(c)).alias(s"stddev_$c"),
    count(col(c)).alias(s"count_$c"),
    sum(col(c)).alias(s"sum_$c")
  ))

  var result = df.groupBy(groupCols.map(col): _*).agg(exprs.head, exprs.tail: _*)

  if (stacked) {
    result = metricCols.foldLeft(result) { (df, metricCol) =>
      df
        .withColumn(s"stderror_$metricCol", col(s"stddev_$metricCol") / sqrt(col(s"count_$metricCol")))
        .withColumn(s"error_95ci_$metricCol", lit(1.96) * col(s"stderror_$metricCol"))
        .withColumn(s"lower_bound_$metricCol", col(s"avg_$metricCol") - col(s"error_95ci_$metricCol"))
        .withColumn(s"upper_bound_$metricCol", col(s"avg_$metricCol") + col(s"error_95ci_$metricCol"))
    }
  }
  
  result
}

// Uso
df.transform(metricsWithConfidence(Seq("variant"), Seq("amount"), stacked = true))
```

### Função para Proporções com IC

```scala
def metricsWithConfidenceProportion(
  groupCols: Seq[String], 
  numeratorCol: String, 
  denominatorCol: String
)(df: DataFrame): DataFrame = {
  df.groupBy(groupCols.map(col): _*)
    .agg(sum(col(numeratorCol)).as("success_sum"), sum(col(denominatorCol)).as("total_sum"))
    .withColumn("proportion", col("success_sum") / col("total_sum"))
    .withColumn("stderror_proportion", sqrt(col("proportion") * (lit(1) - col("proportion")) / col("total_sum")))
    .withColumn("error_95ci_proportion", lit(1.96) * col("stderror_proportion"))
    .withColumn("lower_bound_proportion", col("proportion") - col("error_95ci_proportion"))
    .withColumn("upper_bound_proportion", col("proportion") + col("error_95ci_proportion"))
}
```

### Função de Agregação por Cliente

```scala
def aggMetric(groupColumns: Seq[String], metricColumn: Column)(df: DataFrame): DataFrame = {
  df
    .groupBy((Seq(col("customer__id")) ++ groupColumns.map(col)): _*)
    .agg(sum(metricColumn).as("sum_metric"))
    .transform(metricsWithConfidence(groupColumns, Seq("sum_metric"), stacked = true))
}
```

### Função para Excluir Contas de Teste

```scala
val testAccounts = Seq(
  "6494461b-2d4d-4c11-ac68-63edf8305784",
  "64dd1dc6-042f-4d76-ab30-1eb52a10a2df"
)

def excludeTestAccounts(df: DataFrame, customerIdCol: String = "customer__id"): DataFrame = {
  df.filter(!col(customerIdCol).isin(testAccounts: _*))
}

// Uso
val cleanData = df.transform(excludeTestAccounts(_))
```

### Função para Classificação por When/Otherwise

```scala
// ❌ EVITAR: When/otherwise repetitivo
val manual = df
  .withColumn("action", when($"event".contains("nf"), "Nota fiscal")
    .otherwise(when($"event".contains("statement"), "Extrato")
    .otherwise(when($"event".contains("pix"), "Pix")
    .otherwise("Outro"))))

// ✅ MELHOR: Função genérica
def classifyByContains(
  inputCol: Column, 
  outputColName: String,
  mappings: Seq[(String, String)],
  default: String = "Outro"
): Column = {
  mappings.foldRight(lit(default): Column) { case ((pattern, label), acc) =>
    when(inputCol.contains(pattern), lit(label)).otherwise(acc)
  }
}

val improved = df.withColumn("action", 
  classifyByContains($"event", "action", Seq(
    "nf" -> "Nota fiscal",
    "statement" -> "Extrato",
    "pix" -> "Pix"
  )))
```

---

## UDFs (User Defined Functions)

### UDF Simples

```scala
val containsKeyWords = udf((emails: Seq[String]) => 
  emails.exists(email => 
    email.contains("contabil") || email.contains("contador")
  )
)

val withFlag = df
  .withColumn("flag_accountant", containsKeyWords(col("additional_emails")))
```

### UDF com Tipo Explícito

```scala
import org.apache.spark.sql.functions.udf

val normalizeCity: UserDefinedFunction = udf((city: String) => {
  if (city == null) null
  else city.toLowerCase
    .replace("á", "a")
    .replace("é", "e")
    .trim
})
```

---

## Persistência

### Criar Temp View para SQL

```scala
df.createOrReplaceTempView("temp_analysis")
```

```sql
%sql
SELECT * FROM temp_analysis WHERE amount > 1000
```

### Salvar em Parquet

```scala
df.write
  .mode("overwrite")
  .parquet("s3://nu-tmp/momo/my_analysis.parquet")
```

### Ler Parquet

```scala
val saved = spark.read.parquet("s3://nu-tmp/momo/my_analysis.parquet")
```

### Salvar em Tabela

```scala
df.write
  .mode("overwrite")
  .saveAsTable("antoniojunqueira.my_analysis_table")
```

---

## Integração com Python

### Passar Dados para Python

```scala
// Em Scala: criar temp view
df.createOrReplaceTempView("my_data")
```

```python
%python
# Em Python: ler como Pandas
pdf = spark.table("my_data").toPandas()
```

### Exportar para Google Sheets

```python
%python
import pygsheets

client = pygsheets.authorize(service_file=credentials_path)
workbook = client.open_by_key('sheet_id')
sheet = workbook.worksheet_by_title("Sheet1")
sheet.set_dataframe(pdf, start=(1, 1))
```

---

## Padrões de Naming

### Variáveis

```scala
// camelCase para variáveis Scala
val customersPJ = spark.table("...")
val dailyStatus = spark.table("...")
val webLoginCustomerID = df.filter(...)
```

### Colunas

```scala
// snake_case para colunas (convenção do data warehouse)
.withColumn("event_date", ...)
.withColumn("customer__id", ...)
.withColumn("created_month", ...)
```

### DataFrames Intermediários

```scala
// Prefixos descritivos
val eventsAll = spark.table("...")
val eventsFiltered = eventsAll.filter(...)
val eventsByMonth = eventsFiltered.groupBy("month")...
val eventsFinal = eventsByMonth.orderBy(...)
```

---

## Visualização

### Display Básico

```scala
df.d  // usando helper implícito

// ou
display(df)
```

### Ordenado

```scala
df.orderBy(desc("total")).d
```

### Limitado

```scala
df.limit(100).d

// ou usando helper
df.head(10)
```

---

## Anti-Patterns e Refatorações

### ❌ Anti-Patterns Comuns

| Anti-Pattern | Problema | Solução |
|--------------|----------|---------|
| `collect()` em dados grandes | OutOfMemoryError | Agregar primeiro, collect depois |
| `var` ao invés de `val` | Mutabilidade, bugs | Usar `val` sempre |
| Filtrar depois de join | Performance ruim | Filter pushdown |
| Joins sem tipo explícito | Ambiguidade | `join(df, Seq("col"), "left")` |
| `.show()` em notebooks | Output feio | Usar `.d` ou `display()` |
| Hardcode de datas | Não reproduzível | Usar widgets/variáveis |
| UDF para operações simples | Overhead de serialização | Usar funções built-in |
| When/otherwise repetitivo | Código difícil de manter | Abstrair em função |

### Refatoração 1: When/Otherwise Aninhado

```scala
// ❌ ANTES: Código dos notebooks (difícil de manter)
val categorized = df
  .withColumn("action", when($"next_event".contains("nf"), "Nota fiscal")
    .otherwise(when($"next_event".contains("statement"), "Extrato")
    .otherwise(when($"next_event_2".contains("nf"), "Nota fiscal")
    .otherwise(when($"next_event_2".contains("statement"), "Extrato")
    .otherwise(when($"next_event_3".contains("nf"), "Nota fiscal")
    // ... continua por 20+ linhas
    .otherwise("Outro"))))))

// ✅ DEPOIS: Função reutilizável
def findFirstMatch(cols: Seq[Column], patterns: Seq[(String, String)], default: String): Column = {
  val conditions = for {
    col <- cols
    (pattern, label) <- patterns
  } yield when(col.contains(pattern), lit(label))
  
  coalesce(conditions :+ lit(default): _*)
}

val eventCols = (1 to 10).map(i => $"next_event_$i")
val patterns = Seq("nf" -> "Nota fiscal", "statement" -> "Extrato", "pix" -> "Pix")

val categorized = df.withColumn("action", findFirstMatch(eventCols, patterns, "Outro"))
```

### Refatoração 2: Múltiplos regexp_replace

```scala
// ❌ ANTES: Normalização de acentos repetitiva
val normalized = df
  .withColumn("city", regexp_replace($"city", "á", "a"))
  .withColumn("city", regexp_replace($"city", "é", "e"))
  .withColumn("city", regexp_replace($"city", "í", "i"))
  // ... 15+ linhas

// ✅ DEPOIS: translate (built-in, otimizado)
val normalized = df.withColumn("city", 
  lower(translate($"city", "áéíóúàèìòùâêîôûãõçÁÉÍÓÚÀÈÌÒÙÂÊÎÔÛÃÕÇ", 
                         "aeiouaeiouaeiouaocAEIOUAEIOUAEIOUAOC")))
```

### Refatoração 3: Listas de Valores Hardcoded

```scala
// ❌ ANTES: Lista de cidades inline (visto em Rollout NF Customers)
val filtered = df.filter(col("city").isin(
  "São Paulo", "Rio de Janeiro", "Salvador", "Fortaleza", 
  // ... 100+ cidades
))

// ✅ DEPOIS: Definir como constante ou carregar de tabela
val targetCities = Seq("São Paulo", "Rio de Janeiro", "Salvador", "Fortaleza")
// Ou melhor: carregar de tabela de referência
val targetCitiesDf = spark.table("reference.target_cities")

val filtered = df.join(broadcast(targetCitiesDf), Seq("city"), "inner")
```

### Refatoração 4: Tags Proibidas

```scala
// ❌ ANTES: Lista de tags com OR manual (visto em Rollout NF)
val forbiddenTags = Seq("fraud_id", "blacklist", "lawsuit", ...)
  .map(tag => $"customer__tags".cast("string").contains(tag))
  .reduce(_ or _)

// ✅ MELHOR: Função reutilizável
def hasForbiddenTags(tagsCol: Column, forbiddenTags: Seq[String]): Column = {
  val tagString = tagsCol.cast("string")
  forbiddenTags.map(tag => tagString.contains(tag)).reduce(_ or _)
}

val FORBIDDEN_TAGS = Seq("fraud_id", "blacklist", "lawsuit", "obito")
val cleanCustomers = df.filter(!hasForbiddenTags($"customer__tags", FORBIDDEN_TAGS))
```

---

## Checklist de Performance

### Antes de Executar

- [ ] Filtros aplicados **antes** de joins?
- [ ] `select()` com apenas colunas necessárias?
- [ ] Tabelas pequenas com `broadcast()`?
- [ ] DataFrames reutilizados com `.cache()`?
- [ ] Datas parametrizadas (não hardcoded)?
- [ ] Contas de teste excluídas?

### Durante Execução

- [ ] Monitorar Spark UI para skew de dados
- [ ] Verificar se partições estão balanceadas
- [ ] Identificar stages lentos

### Após Execução

- [ ] `.unpersist()` em DataFrames cacheados
- [ ] Limpar arquivos temporários em S3
- [ ] Documentar tempo de execução

---

## Checklist de Notebook

- [ ] Inicia com `%run` para imports compartilhados
- [ ] Possui célula `%md` com título, autor e objetivo
- [ ] Usa `val` ao invés de `var`
- [ ] Filtros aplicados antes de joins (filter pushdown)
- [ ] Tabelas de lookup com `broadcast()`
- [ ] DataFrames reutilizados com `.cache()` + `.count()`
- [ ] Joins explicitam tipo e colunas
- [ ] Agregações usam `.as("nome_descritivo")`
- [ ] Funções repetitivas abstraídas
- [ ] DataFrames intermediários têm nomes claros
- [ ] Resultados finais usam `.d` para visualização
- [ ] Código limpo de when/otherwise aninhados
