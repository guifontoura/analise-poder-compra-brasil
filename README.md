# 📊 Análise de Poder de Compra: Rendimento Médio vs. IPCA (2020–2026)

Projeto desenvolvido como parte do **Módulo 18 — Python para Dados na Prática** do curso de Analista de Dados da EBAC.

O objetivo é automatizar a coleta de indicadores econômicos brasileiros via APIs públicas, tratar os dados e responder a uma pergunta central de negócio:

> **O trabalhador brasileiro ganhou ou perdeu poder de compra entre 2020 e 2026?**

---

## 📂 Estrutura do Repositório

```
├── pratique_ibge_bcb.ipynb        # Notebook principal: coleta, tratamento, gráfico e insights
├── script/
│   └── python/
│       ├── bcb_ipca_api.py        # Coleta do IPCA via API do Banco Central (série 433)
│       └── ibge_renda_api.py      # Coleta do Rendimento Médio via API SIDRA (tabela 6387)
├── data/
│   ├── raw/
│   │   ├── bcb_tabela.csv                    # IPCA bruto
│   │   └── ibge_rendimento_medio_mensal.csv  # Rendimento bruto
│   └── ready/
│       ├── dados_tratados.csv                # IPCA tratado
│       ├── dados_tratados.parquet
│       ├── ibge_rendimento_tratado.csv       # Rendimento tratado
│       └── ibge_rendimento_tratado.parquet
├── README.md
└── requirements.txt
```

---

## 📈 Dados Utilizados

| Fonte | Dado | Endpoint |
|-------|------|----------|
| Banco Central — SGS série 433 | IPCA Total (variação % mensal) | `api.bcb.gov.br/dados/serie/bcdata.sgs.433/dados` |
| IBGE — SIDRA Tabela 6387 | Rendimento médio mensal real (R$) | `apisidra.ibge.gov.br/values/t/6387/...` |

---

## 🔍 Principal Insight

Entre 2020 e 2023, a inflação acumulada ultrapassou 35% enquanto o rendimento médio real **caiu** de R$ 3.725 para ~R$ 3.200 — evidenciando perda concreta de poder de compra. A recuperação a partir de 2024, chegando a R$ 4.087 em fev/2026, coincide com a desaceleração inflacionária pós-ciclo de alta da Selic.

---

## 🛠️ Tecnologias

- **Python 3.12**
- **Requests** — coleta via APIs públicas
- **Pandas** — tratamento e transformação de dados
- **Matplotlib** — visualização comparativa
- **PyArrow** — exportação em formato Parquet

---

## 🚀 Como Executar

```bash
# 1. Instalar dependências
pip install -r requirements.txt

# 2. Coletar os dados brutos
python script/python/bcb_ipca_api.py
python script/python/ibge_renda_api.py

# 3. Abrir o notebook
jupyter notebook pratique_ibge_bcb.ipynb
```

---

**Autor:** Guilherme Fontoura  
**Curso:** Analista de Dados — EBAC  
**LinkedIn:** [linkedin.com/in/guilherme-juliao-fontoura](https://linkedin.com/in/guilherme-juliao-fontoura)