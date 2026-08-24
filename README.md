# 📊 Projeto Power BI com Financial Sample

Projeto desenvolvido como atividade prática da formação **Power BI Analyst da DIO**, utilizando a base **Financial Sample** disponibilizada pela Microsoft.

---

## 🎯 Objetivo

Criar um relatório no Power BI utilizando gráficos, indicadores, segmentadores e recursos de navegação entre páginas.

O projeto foi elaborado de forma simples, com foco na aplicação dos principais recursos estudados durante a formação.

---

## 📈 Página 1 - Relatório de Vendas

A primeira página apresenta:

* Total de Vendas;
* Total de Lucro;
* Unidades Vendidas;
* Vendas por Produto;
* Vendas por País;
* Segmentador por Ano;
* Segmentador por Segmento;
* Botões para alternar entre Vendas e Lucro;
* Navegação para a segunda página.

### 🖼️ Visual da Página 1

![Página 1 - Relatório de Vendas](./pagina-01-relatorio-vendas.png)

---

## 💰 Página 2 - Análise de Lucro

A segunda página apresenta:

* Lucro Total;
* Lucro por Produto;
* Lucro por Segmento;
* Vendas por Mês;
* Segmentador por País;
* Navegação para retornar à primeira página.

### 🖼️ Visual da Página 2

![Página 2 - Análise de Lucro](./pagina-02-analise-lucro.png)

---

## 🧮 Medidas Utilizadas

```DAX
Total Sales = SUM(Financials[Sales])

Total Profit = SUM(Financials[Profit])

Total Units Sold = SUM(Financials[Units Sold])
```

---

## 🗂️ Base de Dados

Foi utilizada a base **Financial Sample.xlsx** da Microsoft.

Repositório de referência do desafio:

https://github.com/julianazanelatto/power_bi_analyst

---

## 🛠️ Tecnologias Utilizadas

* Microsoft Power BI;
* Power Query;
* DAX;
* Microsoft Excel;
* GitHub.

---

## 📚 Recursos Praticados

Durante o desenvolvimento do projeto foram praticados:

* Criação de gráficos;
* Utilização de cartões;
* Segmentadores de dados;
* Indicadores;
* Botões;
* Navegação entre páginas;
* Organização das informações no relatório;
* Publicação do projeto no GitHub.

---

## 💡 Aprendizado

Com este projeto foi possível praticar a construção de relatórios com diferentes tipos de visuais, filtros, segmentadores e indicadores.

Também foi possível compreender melhor a organização de um projeto de Power BI para apresentação e publicação no GitHub.

---

## 🚀 Power BI Service

O desafio também prevê a publicação do relatório no Power BI Service.

**Link do relatório publicado:**

`ADICIONAR LINK DO POWER BI SERVICE`

---

## 🔗 Referências

* Microsoft Financial Sample;
* Formação Power BI Analyst - DIO;
* Repositório de referência do desafio.

---

## 👩‍💻 Autora

**Viviane Rambor**

Projeto desenvolvido para a formação **Power BI Analyst - DIO**.

---

## 📌 Considerações Finais

Este projeto foi desenvolvido com finalidade educacional, aplicando os principais conhecimentos estudados durante a formação.

As imagens apresentadas representam a prévia visual do layout utilizado para demonstrar a estrutura do relatório.
