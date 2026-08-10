# Modelo Dimensional — Projeto Eleitoral

## 1. Objetivo

O modelo dimensional foi desenvolvido para organizar os dados eleitorais do TSE em uma estrutura analítica capaz de responder perguntas históricas sobre candidatos, candidaturas, eleições, partidos, patrimônio e perfil demográfico.

O modelo utiliza uma abordagem **Snowflake Schema**, separando entidades e domínios em dimensões normalizadas e mantendo as candidaturas e seus eventos associados em tabelas fato.

A arquitetura foi pensada para funcionar sobre um Lakehouse utilizando:

* Amazon S3
* AWS Glue Data Catalog
* Amazon Athena
* dbt
* Arquivos em formato Parquet/Delta
* Arquitetura Medallion

---

# 2. Decisão de Modelagem

O principal motivo para separar **Pessoa** de **Candidatura** é que uma mesma pessoa pode participar de diversas eleições ao longo do tempo.

O identificador `SQ_CANDIDATO` fornecido pelo TSE representa a candidatura na origem e pode mudar entre diferentes eleições.

Exemplo:

| Ano  | SQ_CANDIDATO | Pessoa     |
| ---- | -----------: | ---------- |
| 2024 |       123456 | João Silva |
| 2026 |       987654 | João Silva |

Portanto, `SQ_CANDIDATO` não deve ser utilizado como identificador permanente da pessoa.

A modelagem estabelece:

```text
Pessoa
  ↓
sk_pessoa
  ↓
Candidatura
  ↓
sq_candidato
```

Dessa forma, a mesma pessoa pode possuir diversas candidaturas sem duplicar sua identidade na dimensão de pessoas.

---

# 3. Business Key

A identidade da pessoa é baseada no CPF disponibilizado pela origem.

O CPF representa a **Business Key da pessoa**.

Como o CPF é uma informação sensível, o projeto utiliza um `business_hash` derivado dessa chave para processos de identificação, matching e deduplicação.

Conceitualmente:

```text
CPF
 ↓
Business Key
 ↓
HASH(CPF)
 ↓
Business Hash
```

O `business_hash` permite identificar a mesma pessoa entre diferentes cargas e eleições sem utilizar diretamente o CPF como chave de relacionamento.

---

# 4. Surrogate Keys

As dimensões utilizam **Surrogate Keys (SKs)** geradas pelo Data Warehouse/Lakehouse.

Exemplo:

```text
dim_pessoa

sk_pessoa | bk_pessoa
----------|----------------
1         | HASH(CPF_A)
2         | HASH(CPF_B)
3         | HASH(CPF_C)
```

A `sk_pessoa` não possui significado no domínio eleitoral. Ela existe exclusivamente para identificar registros dentro do modelo dimensional e realizar os relacionamentos entre dimensões e fatos.

As SKs também permitem que o modelo evolua para estratégias de **Slowly Changing Dimensions (SCD)**, caso seja necessário armazenar versões históricas dos atributos dimensionais.

---

# 5. Granularidade das principais entidades

A definição do grão é fundamental para evitar duplicidade e permitir métricas consistentes.

## dim_pessoa

**Grão:** uma pessoa.

Contém atributos relativamente estáveis da pessoa:

* Nome
* Nome social
* Data de nascimento
* Gênero
* Raça
* Estado civil
* Escolaridade
* Ocupação

---

## fato_candidatura

**Grão:** uma candidatura de uma pessoa em uma eleição.

Contém:

* `SQ_CANDIDATO`
* Pessoa
* Eleição
* Partido
* Cargo
* Número da candidatura
* Situação da candidatura
* Situação no turno
* Limite de despesas
* Idade na posse

Uma pessoa pode possuir várias linhas nessa fato ao longo de diferentes eleições.

---

## fato_bens

**Grão:** um bem declarado por uma candidatura.

Uma candidatura pode possuir diversos bens.

Exemplo:

```text
SQ_CANDIDATO | Bem | Valor
-------------|-----|-------
123456       | Casa | 500.000
123456       | Carro | 100.000
123456       | Terreno | 300.000
```

---

## fato_rede_social

**Grão:** uma rede social associada a uma candidatura.

Uma candidatura pode possuir múltiplas URLs.

---

# 6. Por que utilizar Snowflake Schema?

O modelo poderia ser construído como um Star Schema, mantendo todos os atributos diretamente nas dimensões.

Entretanto, o domínio eleitoral possui diversos domínios independentes, como:

* Gênero
* Raça
* Escolaridade
* Estado civil
* Ocupação
* Cargo
* Partido
* Tipo de eleição
* Localidade
* Tipo de bem

A normalização dessas entidades reduz redundância e cria um modelo mais organizado para representar o domínio.

Exemplo:

```text
dim_pessoa
    │
    ├── dim_genero
    ├── dim_raca
    ├── dim_estado_civil
    ├── dim_escolaridade
    └── dim_ocupacao
```

E:

```text
dim_eleicao
    │
    ├── dim_tipo_eleicao
    └── dim_localidade
```

Essa abordagem também permite demonstrar conceitos de modelagem dimensional, normalização e governança de dados.

---

# 7. Data Marts

As tabelas dimensionais e fatos representam o modelo analítico corporativo.

A partir delas serão construídos Data Marts orientados a perguntas de negócio.

## 7.1 Mart de Patrimônio dos Candidatos

### Objetivo

Analisar a evolução patrimonial dos candidatos ao longo das eleições.

### Principais perguntas

* Qual o patrimônio total declarado por candidato?
* Qual o patrimônio médio por partido?
* Qual o patrimônio médio por cargo?
* Como o patrimônio de um candidato evoluiu entre eleições?
* Quais candidatos possuem maior patrimônio declarado?
* Qual a distribuição dos tipos de bens?

### Principais fontes

```text
fato_bens
fato_candidatura
dim_pessoa
dim_partido
dim_eleicao
dim_cargo
dim_tipo_bem
```

Tabela:

```text
mart_patrimonio_candidatos
```

---

# 7.2 Mart de Perfil dos Candidatos

### Objetivo

Analisar o perfil demográfico e socioeconômico dos candidatos.

### Principais perguntas

* Qual a distribuição de candidatos por idade?
* Qual a distribuição por gênero?
* Qual a distribuição por raça?
* Qual o nível de escolaridade predominante?
* Quais ocupações são mais comuns?
* Como o perfil dos candidatos varia por partido?
* Como o perfil varia entre estados?
* Como o perfil mudou ao longo das eleições?

### Principais fontes

```text
dim_pessoa
fato_candidatura
dim_partido
dim_eleicao
dim_localidade
```

Tabela:

```text
mart_perfil_candidatos
```

---

# 7.3 Mart de Candidaturas

### Objetivo

Analisar o comportamento das candidaturas ao longo das eleições.

### Principais perguntas

* Quantas candidaturas ocorreram em cada eleição?
* Quantos candidatos participaram?
* Quantas candidaturas cada pessoa realizou?
* Quais partidos tiveram mais candidatos?
* Quais cargos possuem maior quantidade de candidaturas?
* Como o número de candidaturas evoluiu ao longo dos anos?
* Quantas pessoas participaram de mais de uma eleição?

### Principais fontes

```text
fato_candidatura
dim_pessoa
dim_eleicao
dim_partido
dim_cargo
```

Tabela:

```text
mart_candidaturas
```

---

# 7.4 Mart de Resultado Eleitoral

### Objetivo

Analisar a situação das candidaturas e os resultados por eleição, cargo, partido e localidade.

### Principais perguntas

* Quantos candidatos foram eleitos?
* Qual a taxa de sucesso por partido?
* Qual a taxa de sucesso por cargo?
* Qual partido possui maior número de candidatos eleitos?
* Como os resultados variam entre estados?
* Qual a evolução da taxa de sucesso ao longo das eleições?

### Principais fontes

```text
fato_candidatura
dim_pessoa
dim_eleicao
dim_partido
dim_cargo
dim_localidade
```

Tabela:

```text
mart_resultado_eleitoral
```

---

# 7.5 Mart de Histórico Político

### Objetivo

Construir uma visão histórica da participação eleitoral de uma mesma pessoa.

Esse Data Mart utiliza `sk_pessoa` para consolidar diferentes candidaturas da mesma pessoa ao longo do tempo.

### Principais perguntas

* Quantas vezes uma pessoa foi candidata?
* Em quais eleições participou?
* Quais cargos disputou?
* Por quais partidos passou?
* Houve mudança de partido?
* Houve mudança de cargo?
* Como o patrimônio declarado evoluiu entre eleições?

Exemplo:

```text
João Silva

2020 → Partido A → Vereador
2024 → Partido A → Prefeito
2026 → Partido B → Prefeito
```

Tabela:

```text
mart_historico_politico
```

---

# 8. Arquitetura Analítica

O fluxo completo do projeto será:

```text
                 TSE
                  │
                  ▼
              BRONZE
          Dados originais
                  │
                  ▼
               SILVER
       Dados tratados/conformados
                  │
                  ▼
          GOLD DIMENSIONAL
                  │
        ┌─────────┴─────────┐
        │                   │
     DIMENSÕES             FATOS
        │                   │
        └─────────┬─────────┘
                  │
                  ▼
             DATA MARTS
                  │
       ┌──────────┼──────────┐
       │          │          │
 Patrimônio    Perfil    Resultados
       │          │          │
       └──────────┼──────────┘
                  │
                  ▼
            BI / Analytics
```

---

# 9. Princípio central da modelagem

O modelo diferencia claramente **pessoa** de **candidatura**.

```text
1 Pessoa
   │
   ├── Candidatura 2020
   ├── Candidatura 2024
   └── Candidatura 2026
```

Enquanto:

```text
sk_pessoa
```

representa a identidade da pessoa no DW,

```text
sq_candidato
```

representa a candidatura identificada na origem.

Essa separação permite análises históricas sem perder a identidade da pessoa entre diferentes eleições.

---

# 10. Evolução futura

O modelo foi desenhado para permitir a inclusão de novos conjuntos de dados eleitorais, como:

* Votação por candidato
* Prestação de contas
* Receitas de campanha
* Despesas de campanha
* Doadores
* Coligações
* Resultados por seção eleitoral

Essas novas fontes poderão ser incorporadas como novas tabelas fato ou dimensões, mantendo a identidade de pessoa e o histórico de candidaturas.

O objetivo é evoluir o projeto de um modelo analítico de candidatos para um **Lakehouse eleitoral histórico**, capaz de integrar diferentes fontes públicas e responder análises multidimensionais sobre o processo eleitoral.
