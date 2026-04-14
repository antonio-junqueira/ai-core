# Scripts Python

Este diretório contém scripts Python utilitários para análise de dados.

## Estrutura

```
scripts/
├── utils/           # Funções utilitárias reutilizáveis
├── etl/             # Scripts de extração e transformação
├── analysis/        # Scripts de análise
└── visualization/   # Scripts de visualização
```

## Convenções

### Nomenclatura

```
[categoria]_[descrição].py

Exemplos:
utils_data_quality.py
etl_load_transactions.py
analysis_cohort.py
viz_dashboard.py
```

### Template de Script

```python
#!/usr/bin/env python3
"""
Script: [Nome descritivo]
Author: nome@nubank.com.br
Date: YYYY-MM-DD

Description:
    [O que este script faz]

Usage:
    python script_name.py --param1 value1 --param2 value2

Dependencies:
    - pandas
    - numpy
"""

import argparse
import logging
from typing import List, Dict, Optional

import pandas as pd
import numpy as np

# Configure logging
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(levelname)s - %(message)s'
)
logger = logging.getLogger(__name__)


def main(args: argparse.Namespace) -> None:
    """Main execution function."""
    logger.info(f"Starting execution with params: {args}")
    
    # Implementation here
    
    logger.info("Execution completed successfully")


def parse_args() -> argparse.Namespace:
    """Parse command line arguments."""
    parser = argparse.ArgumentParser(description="Script description")
    parser.add_argument("--param1", type=str, required=True, help="Parameter 1")
    parser.add_argument("--param2", type=int, default=10, help="Parameter 2")
    return parser.parse_args()


if __name__ == "__main__":
    args = parse_args()
    main(args)
```

## Módulos Utilitários

### utils/data_quality.py

```python
"""Data quality validation utilities."""

def check_nulls(df, columns):
    """Check for null values in specified columns."""
    ...

def validate_range(df, column, min_val, max_val):
    """Validate values are within expected range."""
    ...
```

### utils/visualization.py

```python
"""Visualization utilities with Nubank styling."""

NUBANK_COLORS = {
    'primary': '#820AD1',
    'secondary': '#00A88F',
}

def create_bar_chart(data, title, **kwargs):
    """Create styled bar chart."""
    ...
```

## Boas Práticas

1. **Docstrings** em todas as funções
2. **Type hints** para clareza
3. **Logging** ao invés de print
4. **Argumentos CLI** para configuração
5. **Testes** em `tests/` mirror structure
6. **requirements.txt** com versões fixas
