# Roteiro do Pitch Técnico (10 Minutos)
**Disciplina:** Computação em Nuvem / Engenharia de Software  
**Grupo 3:** Caio Vinicius, Daniel Oliveira, Maicon Dias, Matheus Rosa, Gabriel Luz  
**Tema:** Auditoria de Viés Étnico-Gênero em Fomento à Pesquisa Científica (ODS 5 & ODS 18)

---

## 1. Introdução e Motivação (2 min)
**Orador:** Caio Vinicius

- Contextualizar o tema: como a distribuição de bolsas federais (CAPES e CNPq) se relaciona com a ODS 5 (Igualdade de Gênero) e a ODS 18 (Igualdade Étnico-Racial).
- Destacar logo de início uma descoberta concreta do projeto: **as bases abertas de concessão da CAPES e do CNPq não publicam raça/cor individual dos bolsistas**, e a base da CAPES também não traz sexo individual.
- Objetivo: construir um pipeline completo em nuvem a custo zero (ETL -> PostgreSQL na Aiven -> Streamlit) que processa os dados reais disponíveis (nível, área, região, IES, valores) e documenta com transparência o que é dado observado e o que é cenário simulado.

---

## 2. Arquitetura em Nuvem e IaC (2 min)
**Orador:** Daniel Oliveira / Maicon Dias  
**O que exibir na tela:** `terraform/main.tf` e o console web da Aiven.

- Provedor `aiven/aiven` provisionando um banco **Aiven for PostgreSQL** no plano gratuito (`free-1gb`).
- Credenciais protegidas: `terraform.tfvars` e `.streamlit/secrets.toml` ficam fora do repositório via `.gitignore`; apenas os arquivos `.example` são versionados.
- Conexão segura com SSL obrigatório (`sslmode=require`) e banco dedicado `fomento_db`.

---

## 3. Engenharia de Dados, SQL e Limitações (2 min)
**Orador:** Matheus Rosa / Gabriel Luz  
**O que exibir na tela:** `etl/etl_pipeline.py`, `sql/schema.sql` e `sql/views_analiticas.sql`.

- **Desafio do Free Tier:** limite de 1 GB de armazenamento na Aiven -> amostragem controlada de 30.002 registros (cerca de 15 mil da CAPES e 15 mil do CNPq) e carga em lotes via `psycopg2`.
- **Transparência metodológica:**
  - Na CAPES, sexo e raça são **simulados** com pesos proporcionais do Censo da Pós-Graduação (Geocapes) e semente fixa (`SEED_GLOBAL = 42` via `hashlib.md5`), garantindo os mesmos resultados em toda execução.
  - No CNPq, o sexo é inferido pelo primeiro nome (marcando nomes ambíguos como `Não informado`, o que resulta em ~20,3% não informados na amostra) e a raça é simulada por nível.
  - A coluna `sexo_raca_origem` marca explicitamente em cada registro se a classificação é simulada ou inferida.
- **Modelagem SQL:** tabela `fato_bolsas_fomento` com índices B-Tree (`ano`, `categoria_interseccional`, `nivel_bolsa`) e views analíticas prontas para o dashboard.

---

## 4. Demonstração do Dashboard (3 min)
**Orador:** Caio Vinicius / Equipe  
**O que exibir na tela:** Dashboard Streamlit conectado ao banco.

1. **Aviso metodológico:** mostrar o alerta logo abaixo do título e os percentuais reais de registros simulados, inferidos por nome e `Não informado`.
2. **Comparativo CAPES vs CNPq:** explicar que são unidades diferentes (cota institucional estimada por portaria vs pagamento individual nominal).
3. **Distribuição por Nível (Funil):** mostrar que os gráficos por gênero e raça ilustram o cenário simulado com base nos pesos do Geocapes, e não autodeclarações individuais.
4. **Assimetrias Regionais e Áreas:** destacar a concentração de recursos por região (Sudeste/Sul vs Norte/Nordeste/Centro-Oeste) — dado observado diretamente via UF das bases oficiais.
5. **Filtros dinâmicos:** filtrar por ano (2022–2025) e Grande Área em tempo real.

---

## 5. Conclusão (1 min)
**Orador:** Caio Vinicius

- Viabilidade técnica de montar um pipeline de dados completo em nuvem a custo zero com Terraform, Aiven PostgreSQL e Streamlit.
- Principal recomendação do trabalho: além da análise técnica, a ausência de dados individuais de raça/cor nas bases abertas da CAPES e do CNPq impede uma auditoria definitiva — tornar esses dados públicos e padronizados é um passo essencial para políticas de equidade.
- Abrir para perguntas da banca.
