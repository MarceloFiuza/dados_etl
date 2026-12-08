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

O projeto possui as **Etapas A a H** implementadas, desde a extração até o
carregamento dos dados.

- **Etapa A – Extração:** importa a biblioteca pandas, lê o CSV original com
  separador `;`, codificação `utf-8` e `low_memory=False`, armazena os dados em
  um DataFrame e exibe a quantidade de registros carregados.
- **Etapa B – Inspeção dos dados:** apresenta a base completa, amostras com
  `head()`, `tail()` e `sample()`, dimensões, nomes das colunas, estrutura,
  estatísticas descritivas e contagem de valores ausentes.
- **Etapa C – Limpeza dos dados:** cria uma cópia da base original, remove
  duplicidades integrais e por `id_inscricao`, demonstra `dropna()` em uma cópia
  auxiliar e remove registros sem os campos essenciais `nome_atleta`,
  `categoria_prova` e `data_prova`.
- **Etapa D – Transformação e padronização:** remove espaços e padroniza textos,
  converte colunas numéricas e datas, padroniza `distancia_km` para `Float64`
  (ponto, vírgula decimal e sufixo `km`), normaliza categorias com `replace()`,
  cria o grupo de prova com `map()`, calcula o prêmio com bônus e limite e cria a
  diferença entre tempo real e meta.
- **Etapa E – Seleção e filtragem:** seleciona uma ou várias colunas, filtra por
  idade, posição e conclusão e combina condições com `&` e `|`.
- **Etapa F – Ordenação:** ordena os registros por nome, por prêmio e por grupo
  e tempo, em sentidos crescentes e decrescentes.
- **Etapa G – Agrupamento e agregação:** conta registros por grupo, soma idades
  e calcula médias e outras agregações por categoria.
- **Etapa H – Índice e carregamento:** reconstrói o índice e exporta a base final
  completa e o subconjunto do grupo Trail.

O processo de ETL está completo.

## Arquivos

- `dados_etl.ipynb` — notebook com as Etapas A a H;
- `dados/corridas_original.csv` — base de dados original de corridas;
- `dados/corridas_final.csv` — base final completa após o processo de ETL;
- `dados/corridas_trail.csv` — subconjunto com os registros do grupo Trail.

Os arquivos finais são gravados com separador `;`, codificação UTF-8 e sem a
coluna de índice; a coluna `distancia_km` é numérica.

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
