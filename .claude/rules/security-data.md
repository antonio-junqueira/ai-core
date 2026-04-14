# Security & Data Privacy Rules

Regras para segurança de dados, LGPD e compliance.

---

## Dados Sensíveis (PII)

### O que é PII (Personally Identifiable Information)

| Tipo | Exemplos |
|------|----------|
| **Identificadores Diretos** | CPF, RG, nome completo, email pessoal |
| **Dados Financeiros** | Conta bancária, cartão de crédito, renda |
| **Dados de Localização** | Endereço, CEP, coordenadas GPS |
| **Dados de Contato** | Telefone, email, redes sociais |
| **Dados Biométricos** | Impressão digital, reconhecimento facial |
| **Dados de Saúde** | Informações médicas, plano de saúde |

### Tratamento Obrigatório

```python
PII_COLUMNS = [
    'cpf', 'rg', 'nome', 'email', 'telefone',
    'endereco', 'cep', 'conta', 'cartao'
]

def check_pii_exposure(df):
    """Verifica se há colunas PII expostas."""
    exposed = [col for col in df.columns if col.lower() in PII_COLUMNS]
    if exposed:
        raise SecurityError(f"PII exposta: {exposed}")
```

---

## Anonimização

### Técnicas

```python
import hashlib

def hash_pii(value, salt='nubank_salt'):
    """Hash one-way para identificadores."""
    if pd.isna(value):
        return None
    return hashlib.sha256(f"{salt}{value}".encode()).hexdigest()[:16]

def mask_cpf(cpf):
    """Mascara CPF: 123.456.789-00 → ***.***.789-**"""
    if pd.isna(cpf) or len(str(cpf)) < 11:
        return None
    cpf_clean = str(cpf).replace('.', '').replace('-', '')
    return f"***.***{cpf_clean[6:9]}-**"

def mask_email(email):
    """Mascara email: user@domain.com → u***@d***.com"""
    if pd.isna(email) or '@' not in str(email):
        return None
    user, domain = str(email).split('@')
    return f"{user[0]}***@{domain[0]}***.com"
```

### Generalização

```python
def generalize_age(age, bins=[0, 18, 25, 35, 45, 55, 65, 100]):
    """Generaliza idade em faixas."""
    labels = ['<18', '18-24', '25-34', '35-44', '45-54', '55-64', '65+']
    return pd.cut([age], bins=bins, labels=labels)[0]

def generalize_location(cep):
    """Generaliza localização para região."""
    if pd.isna(cep):
        return None
    return str(cep)[:2]  # Apenas estado
```

---

## LGPD (Lei Geral de Proteção de Dados)

### Princípios

1. **Finalidade**: usar dados só para propósito declarado
2. **Adequação**: dados compatíveis com a finalidade
3. **Necessidade**: coletar apenas o necessário
4. **Livre acesso**: titular pode consultar seus dados
5. **Qualidade**: dados exatos e atualizados
6. **Transparência**: informações claras sobre tratamento
7. **Segurança**: proteção contra acessos não autorizados
8. **Prevenção**: evitar danos aos titulares
9. **Não discriminação**: não usar para fins discriminatórios
10. **Responsabilização**: demonstrar conformidade

### Bases Legais para Tratamento

| Base Legal | Quando Usar |
|------------|-------------|
| Consentimento | Ações de marketing |
| Execução de contrato | Serviços contratados |
| Obrigação legal | Requisitos regulatórios |
| Interesse legítimo | Análises de negócio (com cuidado) |
| Proteção de crédito | Análise de risco |

---

## Controle de Acesso

### Princípio do Menor Privilégio

```sql
-- Não faça: acesso total
GRANT SELECT ON catalog.* TO analyst;

-- Faça: acesso específico
GRANT SELECT ON catalog.schema.specific_table TO analyst;
```

### Verificar Permissões

```sql
SHOW GRANTS ON TABLE catalog.schema.table;
```

### Documentar Acessos

```python
DATA_ACCESS_LOG = {
    'analyst': {
        'tables': ['transactions', 'products'],
        'purpose': 'Análise de vendas Q4',
        'approved_by': 'manager@nubank.com.br',
        'expiry': '2024-12-31'
    }
}
```

---

## Ambiente Seguro

### Não Exportar PII

```python
def safe_export(df, path):
    """Exporta dados removendo PII."""
    pii_cols = [c for c in df.columns if c.lower() in PII_COLUMNS]
    df_safe = df.drop(columns=pii_cols, errors='ignore')
    df_safe.to_csv(path, index=False)
    print(f"Exportado sem colunas: {pii_cols}")
```

### Logs Seguros

```python
import logging

def safe_log(message, sensitive_values=None):
    """Log sem expor dados sensíveis."""
    if sensitive_values:
        for value in sensitive_values:
            message = message.replace(str(value), '[REDACTED]')
    logging.info(message)
```

---

## Retenção de Dados

### Políticas

```python
RETENTION_POLICIES = {
    'transactional': '5 years',
    'analytics': '2 years',
    'logs': '90 days',
    'temporary': '7 days'
}

def check_data_retention(table_name, creation_date):
    """Verifica se dados excedem política de retenção."""
    ...
```

---

## Checklist de Segurança

### Antes de Análise

- [ ] Dados necessários são mínimos para o objetivo?
- [ ] Tenho permissão para acessar esses dados?
- [ ] PII está anonimizada/mascarada?
- [ ] Base legal para tratamento está documentada?

### Antes de Compartilhar

- [ ] Resultados não expõem dados individuais?
- [ ] Agregações têm tamanho mínimo de grupo (k-anonymity)?
- [ ] Arquivo está em ambiente seguro?
- [ ] Destinatários têm necessidade de acesso?

---

## Anti-Patterns

1. **Exportar PII** - sempre anonimize
2. **Compartilhar credenciais** - use secrets management
3. **Logs com dados sensíveis** - redija informações
4. **Acesso amplo "por conveniência"** - solicite acesso específico
5. **Dados de produção em ambiente de dev** - use dados sintéticos
6. **Ignorar data retention** - implemente limpeza automática
