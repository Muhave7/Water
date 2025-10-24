
# Deteção de Fugas/Furtos de Água em Redes Subterrâneas (IA)

Projeto em Python para detetar **anomalias** (fugas e furtos) em séries de leituras
de **pressão** e **caudal** de uma rede de abastecimento de água, usando *Isolation Forest*.
Inclui gerador de dados sintéticos para testes.

## Estrutura
```
water-leak-detection/
├── data/
│   ├── raw/                # CSVs originais (ou simulados)
│   └── processed/          # dados após pré-processamento
├── models/                 # modelos treinados (.joblib)
├── reports/                # métricas e gráficos gerados
├── src/
│   ├── models/isolation_forest.py
│   ├── pipeline/main.py    # ponto de entrada
│   └── utils/{io.py,preprocess.py,metrics.py,simulate.py,seed.py}
├── config.yaml             # parâmetros do projeto
├── requirements.txt
└── README.md
```

## Como executar
1. (Opcional) Crie e ative um ambiente virtual
2. Instale dependências:
   ```bash
   pip install -r requirements.txt
   ```
3. Execute o pipeline (gera dados sintéticos se não existirem em `data/raw/`):
   ```bash
   python -m src.pipeline.main
   ```
4. Resultados gerados:
   - `models/isoforest.joblib`
   - `reports/metrics.json`
   - `reports/anomaly_scores.csv`
   - `data/raw/synthetic_leaks.csv` (se gerado)
   - `data/processed/features.npy`
```)

# Licença
MIT (ajuste conforme necessário)
