# Projeto Prático AV3 - Computação em Nuvem

**Tema 3:** Auditoria de Viés Étnico-Gênero em Fomento à Pesquisa Científica (ODS 5 e ODS 18)  
**Professora:** Sheila  
**Grupo 3:** Caio Vinicius, Daniel Oliveira, Maicon Dias, Matheus Rosa, Gabriel Luz  

---

## Links do Projeto

* **Dashboard em Produção:** [https://equidade-cientifica-av3.onrender.com/](https://equidade-cientifica-av3.onrender.com/)
* **Repositório no GitHub:** [https://github.com/caioba19/equidade-cientifica-AV3](https://github.com/caioba19/equidade-cientifica-AV3)
* **Banco de Dados em Nuvem:** Aiven for PostgreSQL (Free Tier)

---

## 1. Descrição do Projeto

Este projeto foi desenvolvido para a avaliação AV3 da disciplina de Computação em Nuvem. O objetivo é analisar a distribuição de bolsas de estudo e recursos de fomento à pesquisa no Brasil concedidos pela CAPES (MEC) e pelo CNPq (MCTI) entre os anos de 2022 e 2025.

A análise adota uma abordagem interseccional, cruzando as diretrizes de duas metas globais e nacionais de desenvolvimento sustentável:
* **ODS 5 (Igualdade de Gênero):** foco na participação de mulheres em diferentes níveis da carreira científica.
* **ODS 18 (Igualdade Étnico-Racial):** meta brasileira voltada à equidade racial no acesso a oportunidades e recursos públicos.

O foco principal do estudo é verificar a proporção de bolsas e o orçamento destinado a pesquisadoras negras (pretas e pardas) e indígenas em comparação aos demais grupos demográficos, identificando se há retenção ao longo das etapas acadêmicas (da Iniciação Científica à Produtividade em Pesquisa).

---

## 2. Arquitetura em Nuvem

A solução utiliza serviços em nuvem gratuitos para manter o custo zero de operação, atendendo aos requisitos de arquitetura da disciplina:

* **Banco de Dados Relacional (SGBD):** Aiven for PostgreSQL (plano Free Tier). O banco armazena a tabela analítica `fato_bolsas_fomento`, estruturada com índices em colunas estratégicas (`ano`, `categoria_interseccional`, `nivel_bolsa`, `regiao`) e views pré-computadas para acelerar as consultas.
* **Camada de Aplicação e Visualização:** Dashboard interativo em Python utilizando Streamlit e gráficos Plotly, hospedado como Web Service no Render conectado diretamente a este repositório no GitHub para deploy contínuo.
* **Pipeline de Engenharia de Dados (ETL):** Script em Python (`etl/etl_pipeline.py`) responsável por ler os arquivos abertos de CAPES e CNPq, limpar inconsistências numéricas e de texto, categorizar as variáveis demográficas e carregar os dados em lote no PostgreSQL via conexão segura (SSL).
* **Infraestrutura como Código (IaC):** Arquivos Terraform na pasta `terraform/` configurados para o provedor Aiven, permitindo provisionar e gerenciar o cluster PostgreSQL de forma declarativa.

---

## 3. Fontes de Dados

Foram utilizadas duas bases de dados abertas governamentais:

1. **CAPES (Coordenação de Aperfeiçoamento de Pessoal de Nível Superior):**
   * Base de concessão de bolsas de pós-graduação institucional (`br-capes-concessao-bolsas-ies-2025-2026-04-01.csv`).
   * Cobre níveis de Mestrado, Doutorado e Pós-Doutorado.
   * Valores estimados de acordo com as portarias oficiais do MEC/CAPES vigentes no período analisado.

2. **CNPq (Conselho Nacional de Desenvolvimento Científico e Tecnológico):**
   * Base de bolsas e auxílios individuais pagos (`R496486.csv`), obtida no [Portal de Dados Abertos do CNPq](https://dadosabertos.cnpq.br/). Este arquivo possui ~110 MB e não é versionado no repositório (listado no `.gitignore`); para reprocessar o ETL completo do CNPq, baixe o CSV no portal e salve-o na raiz do projeto.
   * Cobre desde Iniciação Científica (IC/PIBIC) até bolsas de Produtividade em Pesquisa (PQ).
   * Valores nominais efetivamente pagos aos pesquisadores.

A amostra processada para o banco em nuvem totaliza 30.002 registros (15.002 da CAPES e 15.000 do CNPq), somando R$ 601,2 milhões na amostra tratada e mantendo o consumo de disco em aproximadamente 6 MB, bem abaixo do limite de 1 GB do plano gratuito da Aiven.

---

## 4. Estrutura do Repositório

```text
equidade-cientifica-AV3/
├── app/
│   ├── app.py               # Interface do dashboard em Streamlit
│   └── requirements.txt     # Dependências da aplicação web
├── etl/
│   ├── etl_pipeline.py      # Script de extração, tratamento e carga no banco
│   ├── requirements.txt     # Dependências do pipeline de dados
│   └── dados_amostra_fomento.csv # Base tratada local
├── sql/
│   ├── schema.sql           # DDL de criação da tabela fato e índices
│   └── views_analiticas.sql # Views SQL para consultas agregadas
├── terraform/
│   ├── main.tf              # Configuração do cluster Aiven PostgreSQL
│   ├── variables.tf         # Declaração das variáveis
│   ├── outputs.tf           # Saída das informações de conexão
│   └── terraform.tfvars.example # Exemplo de arquivo de credenciais
├── docs/
│   ├── dicionario_dados.md  # Dicionário de variáveis e tipos
│   └── roteiro_pitch.md     # Roteiro de apresentação da equipe
├── Procfile                 # Comando de inicialização no Render
├── render.yaml              # Configuração de deploy do Render
├── requirements.txt         # Dependências gerais do projeto
└── README.md                # Este documento
```

---

## 5. Como Executar o Projeto Localmente

### Pré-requisitos
* Python 3.10 ou superior instalado.
* Git.

### Passo a passo

1. Clonar o repositório:
```bash
git clone https://github.com/caioba19/equidade-cientifica-AV3.git
cd equidade-cientifica-AV3
```

2. Instalar as dependências necessárias:
```bash
pip install -r requirements.txt
```

3. Executar o dashboard localmente:
```bash
streamlit run app/app.py
```
O Streamlit abrirá automaticamente no navegador no endereço `http://localhost:8501`.

Por padrão, se a variável `DATABASE_URL` não estiver definida no ambiente, o dashboard utiliza como fallback o banco SQLite gerado pelo ETL ou a base CSV local, garantindo que o painel funcione mesmo sem conexão com a internet.

Para conectar ao PostgreSQL da Aiven localmente:
```bash
# Windows PowerShell
$env:DATABASE_URL="postgres://avnadmin:SUA_SENHA@pg-host.aivencloud.com:PORTA/defaultdb?sslmode=require"
streamlit run app/app.py
```

---

## 6. Principais Telas do Dashboard

O dashboard foi dividido em 5 abas para organizar a apresentação:

1. **Comparativo CAPES e CNPq:** contrasta as duas agências, mostrando a diferença entre o fomento voltado à pós-graduação (CAPES) e à iniciação científica/produtividade (CNPq).
2. **Distribuição Orçamentária:** analisa a relação entre a quantidade de bolsas concedidas e a fatia do orçamento recebida por cada grupo demográfico, além da evolução dos valores entre 2022 e 2025.
3. **Funil de Bolsas por Nível:** gráfico empilhado mostrando a proporção de cada grupo ao longo das etapas acadêmicas (Iniciação Científica -> Mestrado -> Doutorado -> Pós-Doutorado -> Produtividade).
4. **Distribuição Regional e Áreas:** exibe a concentração dos investimentos por macrorregião (Norte, Nordeste, Centro-Oeste, Sudeste, Sul) e pelas grandes áreas do conhecimento.
5. **Dados da Amostra:** tabela interativa com opção de download dos dados filtrados nos formatos CSV e JSON.

---

## 7. Modelagem e Consultas SQL

O banco contém a tabela principal `fato_bolsas_fomento` e quatro views analíticas criadas para facilitar as consultas do dashboard:

* `vw_resumo_interseccional`: consolida totais de bolsas, orçamento e ticket médio agrupados por ano e grupo demográfico.
* `vw_funil_carreira_academica`: organiza as contagens por nível acadêmico para compor o funil de formação.
* `vw_distribuicao_regional_areas`: agrega os valores investidos por região geográfica e grande área do conhecimento.
* `vw_kpis_macro`: calcula os indicadores gerais de orçamento e percentual de participação de mulheres negras e indígenas.

---

## 8. Limitações

* **Ausência de sexo e raça individuais na fonte CAPES:** a base de concessões por programa da CAPES não traz sexo nem raça/cor dos bolsistas. No ETL, esses campos foram **simulados** com pesos proporcionais inspirados nos indicadores agregados do [Sistema de Informações Georreferenciadas da CAPES (Geocapes)](https://geocapes.capes.gov.br/) por nível de pós-graduação e semente fixa (`SEED_GLOBAL = 42` via `hashlib.md5`), garantindo reprodutibilidade entre execuções.
* **Inferência de sexo e ausência de raça no CNPq:** o arquivo de pagamentos do CNPq não traz raça/cor individual (que também foi simulada por nível com semente fixa) e o sexo foi inferido pelo primeiro nome do beneficiário (com `20,32%` dos registros da amostra total marcados como `Não informado` por ambiguidade ou ausência de padrão).

#### Pesos de referência adotados na simulação (ETL)

Como as bases abertas de concessões/pagamentos não informam raça/cor por indivíduo, o script `etl/etl_pipeline.py` adota proporções aproximadas baseadas nos painéis agregados do **Geocapes** (discentes de pós-graduação por sexo e cor/raça):

* **CAPES (sexo + raça/cor por nível):**
  * **Mestrado / Iniciação Científica:** Feminino (`Branca 29%`, `Parda 16%`, `Preta 8%`, `Amarela 1%`, `Indígena 1%`) | Masculino (`Branca 24%`, `Parda 14%`, `Preta 6%`, `Amarela 0,5%`, `Indígena 0,5%`).
  * **Doutorado:** Feminino (`Branca 32%`, `Parda 12%`, `Preta 5%`, `Amarela 1%`, `Indígena 0,8%`) | Masculino (`Branca 34%`, `Parda 12%`, `Preta 4%`, `Amarela 0,7%`, `Indígena 0,5%`).
  * **Pós-Doutorado:** Feminino (`Branca 38%`, `Parda 7%`, `Preta 3%`, `Amarela 1%`, `Indígena 0,2%`) | Masculino (`Branca 46%`, `Parda 8%`, `Preta 3%`, `Amarela 0,6%`, `Indígena 0,2%`).
* **CNPq (raça/cor por nível, mantendo o sexo inferido pelo nome):**
  * **Iniciação Científica / Outros:** `Branca 48%`, `Parda 35%`, `Preta 14%`, `Amarela 1,5%`, `Indígena 1,5%`.
  * **Mestrado:** `Branca 58%`, `Parda 28%`, `Preta 12%`, `Amarela 1%`, `Indígena 1%`.
  * **Doutorado / Pós-Doutorado:** `Branca 68%`, `Parda 22%`, `Preta 8%`, `Amarela 1,5%`, `Indígena 0,5%`.
  * **Produtividade em Pesquisa (PQ):** `Branca 82%`, `Parda 13%`, `Preta 3,5%`, `Amarela 1%`, `Indígena 0,5%`.
* **Marcação de origem demográfica:** a coluna `sexo_raca_origem` identifica em cada linha se a informação foi simulada ou inferida (`simulado`, `sexo_inferido`, `sexo_inferido_raca_simulada`), e o dashboard exibe um aviso permanente sobre o caráter ilustrativo dos recortes por gênero e raça.
* **Amostragem para o plano gratuito:** a base analítica foi limitada a 30.002 registros (aproximadamente 15 mil por agência) para respeitar o limite de 1 GB do plano gratuito da Aiven.
* **Diferença de unidade entre as bases:** a CAPES registra cotas institucionais (valor estimado por portaria) e o CNPq registra pagamentos individuais (valor nominal pago), exigindo cautela ao comparar totais combinados.
