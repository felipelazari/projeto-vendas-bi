# Projeto Vendas BI

Dashboard de vendas feito no Power BI com dados fictícios de uma rede de lojas, com 3 páginas de análise e navegação pelo menu lateral.

## Visão geral
<img width="1312" height="727" alt="Página Visão Geral: faturamento, lucro, pedidos, ticket médio e rankings" src="https://github.com/user-attachments/assets/e041e0f7-8364-4bb9-828b-33dea84666db" />

## Clientes
<img width="1314" height="729" alt="Página Clientes: perfil por faixa etária, gênero e estado" src="https://github.com/user-attachments/assets/535f5b32-0abf-4dbf-8fb9-0619c4cf14e6" />

## Produtos
<img width="1310" height="727" alt="image" src="https://github.com/user-attachments/assets/9e0f0539-360c-4ddc-a8a3-4d76f46a74d9" />


## O que o projeto mostra
- **Visão geral:** faturamento, lucro, número de pedidos e ticket médio, evolução mensal, faturamento por categoria e Top 5 de filiais, clientes, produtos e vendedores
- **Clientes:** clientes ativos, pedidos e ticket por cliente, faturamento por faixa etária e gênero, Top 10 clientes e distribuição por estado
- **Produtos:** itens vendidos, lucro, margem e desconto médio, lucro e margem por categoria, Top 10 produtos e relação entre preço e quantidade vendida

## Dados
Base fictícia de janeiro de 2023 a outubro de 2026, com cerca de 24 mil linhas de venda (14 mil pedidos), 2 mil clientes, 60 produtos, 17 vendedores e 7 filiais. Os dados foram gerados aleatoriamente.

## Modelo de dados
Esquema estrela: a tabela Vendas no centro, ligada às tabelas Calendario, Produtos, Clientes e Vendedores. Filiais liga a Vendedores e a Metas, e Metas também liga ao Calendario.

## Medidas DAX principais
Faturamento, Lucro, Margem %, Ticket Médio, Nº de Pedidos, Itens Vendidos, Clientes Ativos, Clientes Cadastrados, Pedidos por Cliente, Ticket por Cliente e Desconto Médio %

## Ferramentas
Power BI Desktop (modelagem, DAX e visuais) e Canva (arte de fundo).

## Como abrir
1. Baixe o arquivo `.pbix`
2. Abra no Power BI Desktop (gratuito)
3. Use o menu lateral para navegar entre as páginas (Ctrl + clique no Power BI Desktop)

## Autor
Felipe Lázari Coltro – [LinkedIn](https://www.linkedin.com/in/felipelazaricoltro/)
