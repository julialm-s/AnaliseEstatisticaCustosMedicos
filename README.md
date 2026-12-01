# Modelagem Estatística -  Custos Médicos Individuais

Projeto desenvolvido para a disciplina de **Modelagem Estatística de Dados**, com o objetivo de investigar características associadas aos custos médicos individuais por meio de um modelo estatístico.

## Sobre o projeto

O trabalho utiliza o conjunto de dados **Medical Cost Personal Datasets (`insurance.csv`)**, que reúne informações demográficas e individuais, além dos respectivos custos médicos.

A análise busca identificar quais características estão associadas aos gastos médicos e avaliar a adequação de um Modelo Linear Generalizado (GLM) aos dados.

## Objetivo

Investigar a relação entre características dos indivíduos e seus custos médicos, considerando as seguintes variáveis:

- **Variável resposta:** `charges` - custos médicos individuais.
- **Variáveis explicativas:**
  - `age`: idade;
  - `sex`: sexo;
  - `bmi`: índice de massa corporal;
  - `children`: quantidade de filhos/dependentes;
  - `smoker`: condição de fumante;
  - `region`: região de residência.

## Metodologia

O projeto foi desenvolvido seguindo as seguintes etapas:

1. **Compreensão do problema:** definição do objetivo e identificação das variáveis.
2. **Análise exploratória:** análise descritiva, distribuição dos custos médicos e investigação das relações entre as variáveis por meio de gráficos.
3. **Especificação do modelo:** utilização de um Modelo Linear Generalizado (GLM), com distribuição Gamma e função de ligação logarítmica.
4. **Ajuste e interpretação:** estimação dos coeficientes, análise dos p-valores e interpretação dos efeitos em percentuais.
5. **Diagnóstico do modelo:** análise dos resíduos, dispersão, multicolinearidade (VIF), distância de Cook e comparação entre valores observados e previstos.
6. **Interpretação crítica:** discussão da significância estatística, relevância prática, associação versus causalidade e limitações da análise.

## Principais resultados

A análise identificou associações estatisticamente significativas entre os custos médicos e algumas características dos indivíduos.

Entre os principais resultados:

- **Tabagismo:** fumantes apresentaram gastos médicos estimados aproximadamente 348,15% maiores que não fumantes, mantendo as demais variáveis constantes.
- **Idade:** cada ano adicional esteve associado a um aumento estimado de 2,90% nos gastos.
- **IMC:** cada unidade adicional esteve associada a um aumento estimado de 1,42% nos gastos.
- **Quantidade de filhos:** cada filho adicional esteve associado a um aumento estimado de 8,78% nos gastos.

A variável sexo e a categoria northwest da variável região não apresentaram significância estatística ao nível de 5%.

Na avaliação do modelo, não foram identificados indícios de multicolinearidade elevada. Entretanto, os diagnósticos dos resíduos e a distância de Cook apontaram possíveis limitações no ajuste e observações potencialmente influentes.

*Os resultados representam associações estatísticas e não permitem estabelecer relações de causalidade.*

## Tecnologias utilizadas

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Statsmodels
- SciPy

## Como executar

1. Clone este repositório:

   ```bash
   git clone https://github.com/julialm-s/AnaliseEstatisticaCustosMedicos.git
   ```

2. Acesse a pasta do projeto:

   ```bash
   cd AnaliseEstatisticaCustosMedicos
   ```

3. Abra o notebook no Google Colab ou em um ambiente Jupyter.

4. Disponibilize o arquivo `insurance.csv` quando solicitado pelo notebook.

5. Execute as células na ordem apresentada para reproduzir a análise.
