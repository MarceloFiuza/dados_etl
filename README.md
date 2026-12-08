# Trabalho prático de ETL – Dados de corridas

## Objetivo

Este trabalho tem como objetivo aplicar, de forma prática, um processo de ETL
(Extração, Transformação e Carregamento) sobre uma base de dados de corridas,
utilizando Python e a biblioteca pandas em um notebook Jupyter.

## Domínio dos dados

Os dados representam inscrições e resultados de corridas. O arquivo de entrada
contém informações como identificação da inscrição, nome do atleta, cidade,
categoria da prova, distância, tempos real e meta, valor do prêmio, idade,
posição, data da prova e indicativo de conclusão.

## Estado atual

O projeto encontra-se na **Etapa A – Extração**. Nesta etapa, o notebook importa
a biblioteca pandas, lê o CSV original com separador `;`, codificação `utf-8` e
`low_memory=False`, armazena os dados em um DataFrame e exibe a quantidade de
registros carregados.

As etapas seguintes do processo de ETL ainda serão desenvolvidas.

## Arquivos

- `dados_etl.ipynb` — notebook com a Etapa A – Extração;
- `dados/corridas_original.csv` — base de dados original de corridas.

## Como executar

### 1. Criar o ambiente virtual

Na raiz do projeto, execute:

```bash
python3 -m venv .venv
```

Ative o ambiente virtual:

```bash
source .venv/bin/activate
```

No Windows (PowerShell):

```powershell
.venv\Scripts\Activate.ps1
```

### 2. Instalar as dependências

```bash
pip install pandas ipykernel
```

### 3. Abrir o notebook

Abra o arquivo `dados_etl.ipynb` no VS Code. Na parte superior do notebook,
selecione o kernel correspondente ao ambiente virtual do projeto
(`.venv`). Caso ele não apareça automaticamente, instale o kernel com:

```bash
python -m ipykernel install --user --name dados-etl --display-name "Python (.venv)"
```

Depois, selecione o kernel `Python (.venv)` e execute as células em ordem.
