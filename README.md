# Telecom_X_br_-1-.ipynb
Telecom_X_br_(1).ipynb
# Análise de Evasão de Clientes (Churn) - TelecomX

## Visão Geral do Projeto

Este projeto foca na análise da evasão de clientes (churn) de uma empresa de telecomunicações, identificando padrões e fatores que contribuem para a saída dos clientes. O objetivo principal é entender as características dos clientes que cancelam seus serviços para ajudar a empresa a desenvolver estratégias de retenção mais eficazes.

## Fonte dos Dados

Os dados foram obtidos de um arquivo JSON disponível em um repositório do GitHub:
`https://raw.githubusercontent.com/alura-cursos/challenge2-data-science/refs/heads/main/TelecomX_Data.json`

## Etapas de Processamento dos Dados

### 1. Carregamento e Normalização

- Os dados foram carregados usando a biblioteca `requests` para obter o JSON da URL.
- Em seguida, foram normalizados utilizando `pd.json_normalize` do `pandas` para transformar a estrutura hierárquica em um DataFrame plano, facilitando a manipulação.

### 2. Verificação e Limpeza

Uma série de verificações e limpezas foram realizadas:

- **Valores Únicos**: Examinados os valores únicos de todas as colunas para identificar inconsistências, como strings vazias.
- **Duplicados**: Verificado e confirmado que não há linhas duplicadas no dataset.
- **Valores Nulos (`NaN`)**: Inicialmente, não foram encontrados valores nulos. No entanto, verificou-se a presença de strings vazias, que `isnull()` não detecta.
- **Valores Vazios ou em Branco**: Identificadas strings vazias nas colunas `Churn` e `account.Charges.Total`. Estas foram tratadas como dados ausentes.

### 3. Transformações

- **Conversão de Tipo de Dados**: A coluna `account.Charges.Total` foi convertida para tipo numérico (`float`). Valores não numéricos foram substituídos por `NaN` durante a conversão (`errors='coerce'`).
- **Remoção de Linhas Inconsistentes**: Linhas onde a coluna `Churn` estava vazia foram removidas.
- **Tratamento de Nulos**: Linhas com valores nulos resultantes da conversão em `account.Charges.Total` foram removidas.
- **Criação de Novas Features**: Uma nova coluna `contas_diarias` foi criada, calculada a partir de `account.Charges.Monthly` dividido por 30.
- **Padronização de Nomes de Colunas**: As colunas foram renomeadas para facilitar a compreensão e o uso, adotando nomes em português e snake_case para algumas, ou nomes mais descritivos como 'tem +60'.
- **Padronização de Valores Categóricos**: Valores como 'Yes'/'No' e 'Male'/'Female' foram traduzidos para 'Sim'/'Não' e 'Masculino'/'Feminino', respectivamente, e outras categorias como tipos de contrato e métodos de pagamento também foram padronizadas para o português do Brasil.

## Tecnologias Utilizadas

- Python
- `pandas`
- `requests`
- `matplotlib`
- `seaborn`
- `plotly.express`
