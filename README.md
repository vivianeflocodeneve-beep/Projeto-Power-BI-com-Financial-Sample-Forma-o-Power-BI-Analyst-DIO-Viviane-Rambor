# Desafio Power BI - Relatório com Financial Sample

Projeto desenvolvido para um desafio da formação Power BI Analyst da DIO.

## Objetivo

Criar um relatório no Power BI Desktop utilizando a base **Financial Sample**, disponibilizada pela Microsoft, aplicando os recursos estudados durante o curso.

Neste projeto foram trabalhados:

- gráficos;
- cartões;
- segmentadores;
- navegação entre páginas;
- indicadores/bookmarks;
- organização básica do relatório.

## Estrutura do relatório

### Página 1 - Relatório de Vendas

A primeira página apresenta:

- Total de Vendas;
- Total de Lucro;
- Unidades Vendidas;
- Vendas por Produto;
- Vendas por País;
- Segmentador por Ano;
- Segmentador por Segmento;
- navegação para a segunda página.

### Página 2 - Análise de Lucro

A segunda página apresenta:

- Lucro Total;
- Lucro por Produto;
- Lucro por Segmento;
- Vendas por Mês;
- Segmentador por País;
- navegação para a primeira página.

## Medidas utilizadas

```DAX
Total Sales = SUM(Financials[Sales])

Total Profit = SUM(Financials[Profit])

Total Units Sold = SUM(Financials[Units Sold])
```

## Arquivo do Power BI

O projeto está na pasta:

`powerbi/`

Arquivo para abrir no Power BI Desktop:

`Desafio_Financial_Sample.pbip`

Depois de abrir e atualizar os dados, o projeto também pode ser salvo como `.pbix` no próprio Power BI Desktop.

## Base de dados

Foi utilizada a Financial Sample da Microsoft.

Fonte oficial:

https://download.microsoft.com/download/1/4/E/14EDED28-6C58-4055-A65C-23B4DA81C4DE/Financial%20Sample.xlsx

Repositório de referência do desafio:

https://github.com/julianazanelatto/power_bi_analyst

## Power BI Service

Após finalizar o relatório, publicar no Power BI Service e inserir o link abaixo:

**Link do relatório:**  
`ADICIONAR LINK DO POWER BI SERVICE`

## Imagens

Depois de abrir o relatório no Power BI Desktop, salvar uma captura de cada página na pasta `imagens`:

- `pagina-01-relatorio-vendas.png`
- `pagina-02-analise-lucro.png`

## Tecnologias utilizadas

- Microsoft Power BI Desktop
- Power Query
- DAX
- Microsoft Excel
- GitHub

## Aprendizado

O projeto permitiu praticar a criação de relatórios no Power BI, a escolha de visuais, o uso de filtros e segmentadores e a navegação entre páginas.

Também foi possível entender melhor como organizar um projeto e disponibilizá-lo no GitHub.

## Autor

**Viviane Rambor**

Projeto desenvolvido como atividade prática da formação Power BI Analyst - DIO.
