# Análise de Comportamento de Clientes

Projeto de análise de dados de ponta a ponta sobre o comportamento de compra de clientes de varejo: limpeza e preparação dos dados em **Python**, análise de negócio em **SQL (PostgreSQL)** e visualização em **Power BI**.

## Visão geral

A partir de uma base com 3.900 compras, o projeto responde perguntas como: quem gera mais receita, quais produtos são mais bem avaliados, se assinantes gastam mais e como o tipo de envio se relaciona com o valor da compra.

O fluxo tem três etapas:

1. **Python (pandas)**: exploração, tratamento de valores ausentes e criação de novas colunas.
2. **PostgreSQL**: carga da base tratada e consultas para responder às perguntas de negócio.
3. **Power BI**: dashboard interativo com os principais indicadores.

## Estrutura do repositório

| Arquivo | Descrição |
| --- | --- |
| `customer_shopping_behavior.csv` | Base de dados original (3.900 registros, 18 colunas) |
| `project.py` | Limpeza, engenharia de atributos e carga no PostgreSQL |
| `customer_behavior_sql.sql` | Consultas SQL com as perguntas de negócio |
| `customer_behavior_dashboard.pbix` | Dashboard no Power BI |
| `dashboard.png` | Imagem do dashboard exibida neste README |
| `requirements.txt` | Dependências Python do projeto |

## Base de dados

Cada linha representa uma compra feita por um cliente. As colunas originais são:

- **Cliente**: `Customer ID`, `Age`, `Gender`, `Location`, `Subscription Status`, `Previous Purchases`, `Frequency of Purchases`
- **Compra**: `Item Purchased`, `Category`, `Purchase Amount (USD)`, `Size`, `Color`, `Season`
- **Transação**: `Shipping Type`, `Payment Method`, `Discount Applied`, `Promo Code Used`
- **Avaliação**: `Review Rating`

## Etapa 1: preparação dos dados (Python)

O script `project.py` está organizado em células (`# %%`) e pode ser executado de forma interativa no VS Code ou no Jupyter. Ele faz o seguinte:

- **Exploração inicial** com `info()`, `describe()` e contagem de nulos.
- **Tratamento de nulos**: os valores ausentes de `Review Rating` são preenchidos com a mediana da categoria do produto.
- **Padronização das colunas** para `snake_case` (por exemplo, `Purchase Amount (USD)` passa a ser `purchase_amount`).
- **Nova coluna `age_group`**: divide os clientes em quatro faixas etárias por quartil (`Young Adult`, `Adult`, `Middle-aged`, `Senior`).
- **Nova coluna `purchase_frequency_days`**: converte a frequência de compra em dias (por exemplo, `Weekly` vira 7 e `Monthly` vira 30).
- **Verificação de redundância** entre `discount_applied` e `promo_code_used`.
- **Carga no PostgreSQL** na tabela `customer`, usando SQLAlchemy.

## Etapa 2: análise em SQL

As consultas em `customer_behavior_sql.sql` respondem às seguintes perguntas:

1. Qual é a receita gerada por homens e por mulheres?
2. Quais clientes usaram desconto e, ainda assim, gastaram acima da média?
3. Quais são os 5 produtos com a maior média de avaliação?
4. Como o valor médio de compra se compara entre os envios Standard e Express?
5. Clientes assinantes gastam mais? Comparação de gasto médio e receita total entre assinantes e não assinantes.
6. Quais são os 5 produtos com o maior percentual de compras com desconto aplicado?
7. Como os clientes se dividem entre Novos, Recorrentes e Fiéis, com base no total de compras anteriores?
8. Quais são os 3 produtos mais comprados dentro de cada categoria?
9. Clientes recorrentes (com mais de 5 compras anteriores) também tendem a ser assinantes?
10. Qual é a contribuição de cada faixa etária para a receita?

## Etapa 3: dashboard (Power BI)

![Dashboard de Comportamento de Cliente](dashboard.png)

O arquivo `customer_behavior_dashboard.pbix` reúne os indicadores em um painel interativo, com filtros por status de assinatura, gênero, categoria e tipo de entrega. Para abrir, é necessário o [Power BI Desktop](https://www.microsoft.com/pt-br/power-platform/products/power-bi/desktop).

### Principais resultados

- **3,9 mil clientes**, com ticket médio de **US$ 59,76** e avaliação média de **3,75**.
- **27% dos clientes são assinantes**; os outros 73% não têm assinatura.
- **Clothing é a categoria líder** em receita e em número de vendas, seguida por Accessories, Footwear e Outerwear.
- **Young Adult é a faixa etária que mais gera receita**, com Middle-aged logo atrás; a diferença entre as quatro faixas é pequena.

## Como executar

### Pré-requisitos

- Python 3.9 ou superior
- PostgreSQL
- Power BI Desktop (opcional, apenas para o dashboard)

### Passo a passo

1. Clone o repositório:

   ```bash
   git clone https://github.com/SEU_USUARIO/customer_behavior.git
   cd customer_behavior
   ```

2. Instale as dependências:

   ```bash
   pip install -r requirements.txt
   ```

3. Crie o banco de dados no PostgreSQL:

   ```sql
   CREATE DATABASE customer_behavior;
   ```

4. Ajuste as credenciais do banco (`username`, `password`, `host`, `port`) no final de `project.py` e execute o script:

   ```bash
   python project.py
   ```

5. Rode as consultas de `customer_behavior_sql.sql` no pgAdmin, DBeaver ou outro cliente SQL.

6. Abra `customer_behavior_dashboard.pbix` no Power BI Desktop e atualize a conexão com o seu banco, se necessário.

## Tecnologias

- Python (pandas, SQLAlchemy, psycopg2)
- PostgreSQL
- Power BI

## Autor

Igor Abreu
