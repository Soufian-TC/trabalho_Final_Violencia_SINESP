# Homicídio doloso em Santa Catarina (2021–2025)

Trabalho final de Análise Exploratória de Dados: investigação orientada por dados sobre a tendência, a sazonalidade e a associação com indicadores de repressão policial das vítimas de homicídio doloso em Santa Catarina, com base no Sinesp/VDE (Ministério da Justiça e Segurança Pública).

**Autores:** Lucas Guidet e Soufian Lebbat. Disciplina de Análise Exploratória de Dados, dezembro de 2026.

## Pergunta de pesquisa

A série mensal de vítimas de homicídio doloso em Santa Catarina entre 2021 e 2025 apresenta tendência e sazonalidade identificáveis? Em que medida a apreensão de armas de fogo e as ocorrências de tráfico de drogas se associam a essa evolução?

## Principais resultados

1. **Queda estatisticamente estabelecida.** As vítimas anuais passaram de 581 em 2021 para 429 em 2025 (−26%). A regressão estima uma queda de 0,227 vítimas por mês (IC 95%: −0,326 a −0,128).
2. **Risco concentrado entre dezembro e março.** O verão registra 13,0 vítimas mensais a mais que o inverno (+35%; p < 0,001; d de Cohen = 1,44). Os três meses de maior risco concentram 30,6% das vítimas de um ano médio.
3. **Indicadores de repressão sem poder explicativo ou preditivo.** Apreensões de armas (p = 0,84) e ocorrências de tráfico (p = 0,58) do mês anterior não têm associação detectável com os homicídios. Um modelo com tendência e sazonalidade reduz o erro de previsão em 29% a 33% em relação ao modelo ingênuo.

Os dados são observacionais e agregados: nenhum resultado é interpretado como efeito causal. Os cenários para 2026 são simulações condicionais às hipóteses enunciadas no notebook.

![Vítimas de homicídio doloso em SC por mês e ano](figures/plot_03_heatmap_sazonalidade_sc.png)

## Estrutura do repositório

```
.
├── Trabalho_Final_Violencia_SINESP.ipynb   # notebook principal (análise completa, com resultados)
├── data/
│   ├── BancoVDE 2021.xlsx ... 2026.xlsx    # base Sinesp/VDE original (2026 incompleto, não utilizado)
│   └── parquet_cache/vde_AAAA.parquet      # extrato dos eventos analisados, 2021–2025
├── figures/                                # figuras geradas pelo notebook
├── requirements.txt
└── README.md
```

## Como executar

O notebook lê os dados de `data/parquet_cache/`, versionado no repositório; os arquivos XLSX só são necessários para regenerar esse cache. A execução completa leva menos de um minuto.

**Ambiente local**

```bash
git clone https://github.com/Soufian-TC/Trabalho_Final_Violencia_SINESP.git
cd Trabalho_Final_Violencia_SINESP
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook Trabalho_Final_Violencia_SINESP.ipynb
```

**Google Colab**

```python
!git clone https://github.com/Soufian-TC/Trabalho_Final_Violencia_SINESP.git
%cd Trabalho_Final_Violencia_SINESP
```

Em seguida, abrir o notebook e executar todas as células.

Para regenerar o cache a partir dos XLSX, basta apagar os arquivos de `data/parquet_cache/` e executar o notebook novamente.

## Dados

| Variável | Evento na base VDE | Coluna | Unidade |
|---|---|---|---|
| `homicidio_doloso` | Homicídio doloso | `total_vitima` | vítimas por mês |
| `apreensao_armas` | Arma de Fogo Apreendida | `total` | armas apreendidas por mês |
| `trafico_drogas` | Tráfico de drogas | `total` | ocorrências por mês |

Fonte: Ministério da Justiça e Segurança Pública, [Base de Dados e Notas Metodológicas dos Gestores Estaduais – Sinesp VDE 2015 a 2026](https://www.gov.br/mj/pt-br/assuntos/sua-seguranca/seguranca-publica/estatistica/dados-nacionais-1/base-de-dados-e-notas-metodologicas-dos-gestores-estaduais-sinesp-vde-2022-e-2023), arquivos anuais `BancoVDE AAAA.xlsx` (acesso em 20 nov. 2026). Unidade de análise: UF-mês, 27 UFs, janeiro de 2021 a dezembro de 2025 (60 meses).

## Métodos

- Auditoria de qualidade por série UF-evento (meses ausentes, nulos, valores atípicos pela regra de 3·IQR).
- Estatísticas descritivas, comparação entre UFs e visualização da sazonalidade.
- Teste de Friedman e W de Kendall para a consistência da sazonalidade entre anos.
- Decomposição clássica, testes ADF e KPSS, ACF e PACF.
- Testes de hipóteses (t de Welch ou Mann-Whitney) com tamanho de efeito e intervalo de confiança por bootstrap.
- Regressão linear com tendência, variáveis dummies mensais e covariáveis policiais defasadas; diagnóstico por VIF, Durbin-Watson, Breusch-Pagan e Jarque-Bera.
- Validação cronológica (teste em 2025 e janela expansiva) contra os modelos ingênuo e ingênuo sazonal, com MAE, RMSE e MAPE.
- Intervalos de previsão de 95% para o teste de 2025 e para as projeções de 2026.
- Três cenários "e se...?": tendência prolongada ou estabilizada em 2026, aumento de 20% nas apreensões de armas e no tráfico (simulação associativa) e índice de risco sazonal.

## Limitações

Sessenta observações mensais limitam a potência dos testes. A comparação entre UFs é feita em números absolutos, sem normalização populacional. A base não contém variáveis socioeconômicas, climáticas ou de efetivo policial, e os critérios de registro variam entre UFs. Os intervalos de previsão são largos (cerca de 30 vítimas por mês), o que limita o uso das projeções para decisões mês a mês.

## Nota

Este trabalho contou com o apoio de uma IA (Claude, Anthropic) para:
- a revisão do notebook e deste README;
- a depuração de trechos do código de análise;
- a tradução de conteúdos para o português;
- a melhoria estética dos gráficos em Matplotlib (paletas, layout, legibilidade).

As escolhas metodológicas, a interpretação dos resultados e as conclusões são de inteira responsabilidade dos autores.
