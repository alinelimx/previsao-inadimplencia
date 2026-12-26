# Previsão de Inadimplência em Cobranças 

Modelo de machine learning que estima a probabilidade de uma cobrança ser paga com **5 dias ou mais de atraso**, para que a operação saiba, antes do vencimento, onde concentrar as ações de cobrança.

Projeto desenvolvido a partir do [case técnico da Datarisk](https://github.com/datarisk-io/datarisk-case-ds-junior) para Cientista de Dados Júnior. O enunciado e os dados são da empresa; a análise e o modelo são meus.

## Resultado

O modelo final, um `HistGradientBoostingClassifier`, alcançou **ROC-AUC de 0,938** e **PR-AUC de 0,580** na validação que simula as condições reais de uso. A taxa de inadimplência nesse período é de 6,26%, que é também o PR-AUC esperado de um modelo aleatório.

Na prática, **acionar os 10% de cobranças com maior risco previsto alcança 71,1% de toda a inadimplência do período**. Nesse grupo, 44,5% das cobranças são de fato inadimplentes, cerca de sete vezes a taxa geral. Esse cálculo foi feito depois do notebook, no mesmo cenário de validação, e está na [apresentação do projeto](apresentacao.pdf).

| Modelo | ROC-AUC | PR-AUC | Brier |
|---|---|---|---|
| Regressão Logística (balanceada) | 0,884 | 0,393 | 0,130 |
| Regressão Logística (sem peso) | 0,880 | 0,427 | 0,045 |
| **HistGradientBoosting** | **0,938** | **0,580** | **0,038** |

*Validação de janeiro a junho de 2021, com o histórico dos clientes congelado em dezembro de 2020. Quanto menor o Brier, melhor.*

## O problema

A base reúne 77 mil cobranças de cerca de 1.200 clientes, quase todos pessoas jurídicas, entre agosto de 2018 e junho de 2021. O objetivo é prever 12.275 cobranças de julho a novembro de 2021.

Três características guiaram a solução:

- **Classes desbalanceadas:** só 6,99% das cobranças são inadimplentes, o que torna a acurácia enganosa.
- **Dependência do tempo:** no momento da previsão, só existe informação de meses já encerrados.
- **Clientes novos:** 9% dos clientes da base de teste não têm nenhum histórico de pagamento.

## Decisões técnicas

**Histórico sem vazamento de dados.** Usar a cobrança anterior do cliente como histórico parecia natural, mas em 87% dos casos ela só foi paga depois da emissão da cobrança a prever. Por isso, o histórico foi construído por mês e considera apenas os meses anteriores. Um teste automático no notebook recalcula uma amostra de 200 linhas para confirmar esse corte.

**Validação temporal.** O modelo treina com dados até dezembro de 2020 e é avaliado no primeiro semestre de 2021. As constantes de imputação também são aprendidas só na janela de treino.

**Simulação do cenário real.** Na base de teste, o histórico para em junho de 2021, mesmo para cobranças de novembro. Repeti a validação com essa defasagem, e o ROC-AUC caiu de 0,958 para 0,938. O segundo número é o que reporto como resultado.

**Probabilidades confiáveis.** Balancear as classes na Regressão Logística elevou um pouco o ROC-AUC, mas fez o modelo prever 32% de inadimplência média quando o observado era 6,26%. O modelo final prevê 5,53%, o que permite usar a probabilidade para priorizar cobranças.

<p align="center">
  <img src="imagens/curva_calibracao.png" width="480" alt="Curva de calibração dos três modelos: o HistGradientBoosting acompanha a diagonal e a Regressão Logística balanceada fica muito abaixo dela">
</p>

*Quanto mais perto da diagonal, mais a probabilidade prevista corresponde à inadimplência observada. A versão balanceada da Regressão Logística superestima o risco em todas as faixas.*

**Tratamento de clientes novos.** Quem não tem histórico recebe a taxa de inadimplência observada na primeira safra dos clientes (9,33%), além de uma variável que sinaliza essa condição.

## Principais achados

- **O comportamento passado é o melhor preditor.** Clientes que nunca atrasaram têm 1,7% de inadimplência. Entre os que atrasaram mais de 30% das cobranças, a taxa chega a 44,8%.
- **O atraso recente pesa mais.** O atraso médio no último mês com cobranças é a variável mais importante do modelo. Sem atraso nesse mês, a inadimplência é de 2,1%; com média de 6 a 15 dias, sobe para 45%.
- **O peso da cobrança no faturamento importa.** Entre cobranças de valor parecido, as que comprometem a maior parcela do faturamento do cliente são sempre as mais inadimplentes.
- **Prazos longos acompanham maior risco.** A inadimplência vai de 2,7% nas cobranças com até 16 dias de prazo a 16,4% nas mais longas, acima de 24 dias.
- **Vencimentos em fim de semana atrasam mais.** São 16,5% de inadimplência, contra 7% nos dias úteis. A causa provável é operacional, com o pagamento processado só na segunda-feira.
- **O pico de março não é sazonal.** Ele vem quase todo de março de 2020, início da pandemia no Brasil. Por isso, o mês de vencimento ficou fora do modelo.

<p align="center">
  <img src="imagens/atraso_ultima_safra.png" width="600" alt="Taxa de inadimplência por atraso médio na última safra: 2,1% sem atraso, 16,7% de 1 a 5 dias, 45% de 6 a 15 dias e 44,1% com 16 dias ou mais">
</p>

*Inadimplência conforme o atraso médio do cliente no último mês com cobranças. Entre parênteses, o número de cobranças.*

<p align="center">
  <img src="imagens/risco_valor_renda.png" width="720" alt="Taxa de inadimplência por faixa de valor da cobrança e razão entre valor e renda: a razão alta tem a maior taxa em todas as faixas">
</p>

*Inadimplência por valor da cobrança e por sua proporção em relação ao faturamento do cliente. Nas cobranças de até R$ 19 mil, a razão baixa também tem risco elevado.*

## Recomendações para o negócio

1. Executar o modelo todo mês, já que o desempenho cai conforme o histórico envelhece (ROC-AUC de 0,951 com um mês de defasagem e 0,925 com seis).
2. Priorizar as ações de cobrança pela probabilidade prevista.
3. Evitar vencimentos em sábados e domingos.
4. Acompanhar mais de perto os clientes em seu primeiro mês de cobrança.

## Limitações e próximos passos

- A base de teste não tem o resultado real dos pagamentos, então as métricas vêm apenas da validação. O mesmo período serviu para escolher o modelo.
- O modelo subestima um pouco o risco médio (5,53% previsto contra 6,26% observado). Para usar a probabilidade como valor absoluto, seria preciso recalibrá-lo.
- Os hiperparâmetros não foram otimizados. O próximo passo é uma busca com `TimeSeriesSplit`.
- Pretendo incluir uma variável com o tempo desde a última cobrança do cliente e explorar padrões regionais por DDD e CEP.

## Estrutura do repositório

| Arquivo | Conteúdo |
|---|---|
| `case_datarisk_final.ipynb` | Análise completa, da limpeza dos dados à previsão final |
| [`apresentacao.pdf`](apresentacao.pdf) | Slides de apresentação do projeto |
| `submissao_case.csv` | Probabilidades previstas para a base de teste |
| `requirements.txt` | Versões das bibliotecas |
| `imagens/` | Gráficos usados neste README |

## Como executar

O notebook está salvo com todos os resultados e gráficos, e pode ser lido sem ser executado.

Para reproduzir a análise, baixe os quatro arquivos `.csv` da pasta [`data`](https://github.com/datarisk-io/datarisk-case-ds-junior/tree/HEAD/data) do repositório oficial do case e coloque-os na mesma pasta do notebook, ou em outra indicada em `DATA_DIR`. Depois, com Python 3.11:

```bash
pip install -r requirements.txt jupyter
jupyter notebook case_datarisk_final.ipynb
```

## Tecnologias

Python, pandas, NumPy, scikit-learn, Matplotlib e Seaborn.

## Autora

**Aline Lima** | [GitHub](https://github.com/alinelimx) | [Linkedin](https://www.linkedin.com/in/alinelimnsc/)
