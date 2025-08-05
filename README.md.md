### Dashboard Comercial - Análise de Performance de Vendas

Este projeto é um dashboard interativo criado no Power BI com o objetivo de analisar o desempenho de vendas de uma empresa. Ele foi desenvolvido para extrair insights estratégicos a partir dos dados, auxiliando a tomada de decisões da gestão comercial.

---

#### Dados e Metodologia

O dashboard utiliza a tabela `Vendas` como fonte principal de dados. Esta tabela contém informações detalhadas sobre cada transação, incluindo:

* **Valores de Venda:** `ValorVenda`
* **Tempo:** `Data Venda`
* **Clientes:** `Segmento`
* **Produtos:** `Categoria`, `Fabricantes`
* **Localização:** `Cidade`, `Estado`
* **Vendedores:** `ID-Vendedor`, `Vendedor`
* **Pontos de Venda:** `Loja`

As etapas de tratamento de dados foram realizadas no **Power Query**, garantindo a qualidade e a estrutura necessárias para a análise no **Power BI Desktop**.

---

#### Recursos e Análises do Dashboard

O projeto é dividido em várias páginas, cada uma focada em uma análise específica:

* **1. Índice**: A página inicial funciona como um menu de navegação, permitindo ao usuário acessar facilmente as diferentes seções do dashboard.

![Página inicial - Índice](imagens/Captura de tela 2025-07-03 153152.jpg)

* **2. Narrativa Inteligente**: Fornece um resumo executivo dos principais indicadores de vendas em formato de texto, além de visualizações que quebram o `Total de Valor Venda` por `Segmento`, `Fabricantes` e `Categoria`.

![Página com narrativa inteligente e resumo de vendas](imagens/Captura de tela 2025-07-03 153057.jpg)

* **3. Principais Influenciadores de Vendas**: Utiliza o visual de "Principais Influenciadores" do Power BI para identificar os fatores que mais impactam o `ValorVenda`. A análise detalha como o `Segmento` (Consumidor ou Corporativo) influencia o valor da venda, comparando as médias entre os diferentes grupos.

![Análise de influenciadores de vendas por segmento](imagens/Captura de tela 2025-07-03 153110.jpg)

* **4. Faixas de Vendas por Categorias e Pontos de Venda**: Apresenta um gráfico de fluxo que visualiza a distribuição do `Total de Valor Venda` entre as diferentes `Categorias` e `Pontos de Venda` (`Loja`).

![Visualização de faixas de vendas por categoria e pontos de venda](imagens/Captura de tela 2025-07-03 153124.jpg)

* **5. Performance de Vendedores por Região**: Utiliza um mapa para exibir a "Soma de Valor Venda" por `Estado` e `Vendedor`, permitindo uma análise geográfica detalhada do desempenho comercial em cidades como São Paulo, Rio de Janeiro, Campinas e outras.

![Mapa de performance de vendedores por região](imagens/Captura de tela 2025-07-03 153136.jpg)

---

#### Principais Insights do Dashboard

A análise dos dados de vendas permitiu extrair os seguintes insights estratégicos:

* **Impacto do Segmento de Cliente**: A análise de influenciadores revelou que o segmento **Corporativo** é o principal impulsionador do `ValorVenda`, com tickets médios significativamente mais altos em comparação com o segmento **Consumidor**.
* **Desempenho Geográfico**: O estado de **São Paulo** se destaca como o de maior volume de vendas, com as cidades de **São Paulo** e **Campinas** apresentando a melhor performance. Isso indica uma forte presença de mercado na região Sudeste.
* **Distribuição de Vendas por Categoria**: O gráfico de fluxo mostrou que a categoria **Eletrodomésticos** é a que mais contribui para o `ValorVenda`, sendo a que mais impulsiona o faturamento nos principais **Pontos de Venda**.
* **Performance dos Vendedores**: É possível identificar os vendedores de destaque e as regiões onde eles operam, permitindo à gerência direcionar estratégias de incentivo e suporte de forma mais eficaz.

---

#### Pontos de Destaque

* **Organização e Estrutura**: A arquitetura do dashboard, com um menu de navegação e páginas temáticas, demonstra uma abordagem madura na criação de relatórios analíticos.
* **Análises Acionáveis**: O projeto responde diretamente a perguntas de negócio cruciais, como a identificação dos fatores que impulsionam as vendas e o desempenho individual de vendedores por região.
* **Domínio do Power BI**: A utilização de recursos avançados como a "Narrativa Inteligente" e o visual de "Principais Influenciadores" comprova o domínio da ferramenta e a capacidade de extrair insights mais profundos.
* **Documentação e Reprodutibilidade**: Incluir o arquivo `.csv` no repositório permite que outros profissionais de dados possam reproduzir e validar as análises realizadas.

---

#### Autor

* **Nome:** Obede Vieira dos Santos
* **LinkedIn:** [www.linkedin.com/in/obede-vieira-dos-santos-981303324](https://www.linkedin.com/in/obede-vieira-dos-santos-981303324)