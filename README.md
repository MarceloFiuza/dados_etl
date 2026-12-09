# Trabalho prático de ETL – Dados de corridas

## Objetivo

Este trabalho tem como objetivo aplicar, de forma prática, um processo de ETL
(Extração, Transformação e Carregamento) sobre uma base de dados de corridas,
utilizando Python e a biblioteca pandas em um notebook Jupyter.

## Domínio dos dados

Os dados são sintéticos e representam inscrições e resultados de corridas. O
arquivo de entrada foi construído para simular uma base operacional com
informações como identificação da inscrição, nome do atleta, cidade, categoria da
prova, distância, tempos real e meta, valor do prêmio, idade, posição, data da
prova e indicativo de conclusão. A base original é intencionalmente
despadronizada, com duplicidades, ausências, textos com espaços, formatos
numéricos e datas variados e valores inválidos para os tipos esperados.

## Dicionário de dados

A base original possui 12 colunas; a base final mantém essas colunas e acrescenta
três colunas calculadas. Os tipos abaixo são os esperados após a limpeza e a
padronização.

| Coluna | Significado | Tipo esperado |
| --- | --- | --- |
| `id_inscricao` | Identificador único da inscrição | Inteiro |
| `nome_atleta` | Nome do atleta | Texto |
| `cidade` | Cidade do atleta | Texto |
| `categoria_prova` | Categoria e distância da prova | Texto categórico |
| `distancia_km` | Distância da prova, em quilômetros | Decimal |
| `tempo_real_min` | Tempo real de conclusão, em minutos | Decimal |
| `tempo_meta_min` | Tempo meta da prova, em minutos | Decimal |
| `valor_premio_base` | Valor-base do prêmio, em reais | Decimal |
| `idade` | Idade do atleta, em anos | Inteiro |
| `posicao` | Posição de chegada na prova | Inteiro |
| `data_prova` | Data de realização da prova | Data |
| `concluiu` | Indicador de conclusão da prova | Lógico/categórico: `SIM`, `NÃO` ou `NÃO INFORMADO` |
| `grupo_prova` | Agrupamento derivado da categoria | Texto categórico: `Corrida de rua` ou `Trail` |
| `premio_calculado` | Prêmio após bônus e limite | Decimal, em reais |
| `diferenca_tempo_min` | Tempo real menos tempo meta | Decimal, em minutos |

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

## Principais decisões de tratamento

- **Duplicidades:** linhas integralmente iguais são removidas primeiro; depois, a
  inscrição (`id_inscricao`) é tratada como chave de negócio e mantém-se a
  primeira ocorrência.
- **Campos essenciais:** registros sem `nome_atleta`, `categoria_prova` ou
  `data_prova` são removidos. Ausências em idade, posição, tempos e diferença de
  tempo são preservadas por não impedirem a identificação do resultado.
- **Textos:** espaços nas extremidades são removidos, nomes são padronizados com
  iniciais maiúsculas, cidades e categorias ficam em maiúsculas e `concluiu` é
  padronizado como `SIM`, `NÃO` ou `NÃO INFORMADO`.
- **Números e datas:** colunas inteiras são convertidas com valores inválidos
  tratados como ausentes; valores monetários e tempos aceitam vírgula ou ponto
  decimal; datas mistas são convertidas com `errors="coerce"` e a data inválida
  deixa o registro sem o campo essencial, sendo ele removido na revisão final.
- **Distância:** a unidade `km`, espaços e vírgulas decimais são normalizados, e
  `distancia_km` passa a `Float64` anulável. Valores não interpretáveis seriam
  exibidos com a inscrição e mantidos como ausentes, sem remover o registro.
- **Regras de negócio:** concluintes entre 1º e 3º lugar recebem bônus de 10% no
  prêmio, limitado a R$ 1.500,00; a diferença de tempo é calculada como tempo real
  menos tempo meta. Categorias são padronizadas com `replace()` e agrupadas em
  `Corrida de rua` ou `Trail` com `map()`.

## Evidências e conclusão

As saídas de execução permanecem salvas no notebook, incluindo dimensões,
duplicidades e ausências encontradas, tipos convertidos, agregações e a
conferência de releitura dos arquivos finais. O processo termina com 36 registros
na base final e 11 no subconjunto Trail, mantendo rastreabilidade entre a base
original e os arquivos gerados.

## Arquivos

- `dados_etl.ipynb` — notebook com as Etapas A a H;
- `requirements.txt` — dependências necessárias para executar o notebook;
- `dados/corridas_original.csv` — base de dados original de corridas;
- `dados/corridas_final.csv` — base final completa após o processo de ETL;
- `dados/corridas_trail.csv` — subconjunto com os registros do grupo Trail.

Os arquivos finais são gravados com separador `;`, codificação UTF-8 e sem a
coluna de índice; a coluna `distancia_km` é numérica.

## Como executar

### Pré-requisitos

- Python 3.10 ou superior instalado.
- VS Code com as extensões **Python** e **Jupyter** instaladas.

### 1. Criar o ambiente virtual

Na raiz do projeto (a pasta que contém `dados_etl.ipynb` e a pasta `dados/`),
execute:

```bash
python3 -m venv .venv
```

No Windows, use `python -m venv .venv` ou `py -m venv .venv`.

A pasta `.venv/` já está listada no `.gitignore` e não deve ser versionada.

### 2. Ativar o ambiente virtual

No Linux ou macOS:

```bash
source .venv/bin/activate
```

No Windows (PowerShell):

```powershell
.venv\Scripts\Activate.ps1
```

Caso o PowerShell bloqueie a execução do script, use a opção do Prompt de
Comando abaixo.

No Windows (Prompt de Comando):

```bat
.venv\Scripts\activate.bat
```

Com o ambiente ativado, o prompt exibe `(.venv)`. Os comandos `python` e `pip`
passam a apontar para o Python do ambiente virtual.

### 3. Instalar as dependências

```bash
python -m pip install -r requirements.txt
```

O arquivo `requirements.txt` instala `pandas` e `ipykernel` dentro da `.venv`.
Não é necessário usar `sudo`, o `pip` do sistema nem `--break-system-packages`.

### 4. Selecionar o kernel no VS Code

1. Abra a pasta raiz do projeto no VS Code.
2. Abra o arquivo `dados_etl.ipynb`.
3. No canto superior direito do notebook, clique em **Select Kernel** (ou
   **Selecionar Kernel**).
4. Escolha **Python Environments** e selecione o interpretador da `.venv`
   (`.venv/bin/python` no Linux/macOS ou `.venv\Scripts\python.exe` no Windows).
5. Se a `.venv` não aparecer, pressione `Ctrl+Shift+P`, execute
   **Python: Select Interpreter**, escolha o interpretador da `.venv` e repita
   o passo 3. Confirme também que as extensões Python e Jupyter estão
   instaladas e recarregue a janela se necessário.

Não é necessário executar `ipykernel install`: o VS Code usa diretamente o
interpretador da `.venv` selecionado.

Execute as células em ordem. O notebook lê e grava os arquivos em `dados/`,
com caminhos relativos à raiz do projeto.
