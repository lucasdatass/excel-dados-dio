# 📊 Dashboard de Vendas: Xbox Game Pass Subscriptions

![Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Data Analysis](https://img.shields.io/badge/Data_Analysis-0052CC?style=for-the-badge&logo=data&logoColor=white)
![DIO](https://img.shields.io/badge/DIO-Bootcamp-blue?style=for-the-badge)

## 📌 Entendendo o Desafio
Este repositório contém a solução para o desafio de projeto do bootcamp **Análise de Dados com Excel e IA** oferecido pela [DIO (Digital Innovation One)](https://www.dio.me/).

O objetivo principal deste desafio é criar um **Dashboard de Vendas** no Excel focado na organização, modelagem e visualização de dados brutos. Através dessa transformação, conseguimos extrair informações visuais claras e úteis que permitem uma análise eficaz do desempenho das assinaturas do Xbox e apoiam a tomada de decisões baseadas em dados.

## 🎯 Objetivos do Projeto
- Consolidar e tratar dados brutos de assinantes e vendas.
- Aplicar tabelas dinâmicas e fórmulas para sumarização de indicadores-chave de performance (KPIs).
- Desenvolver um painel (Dashboard) interativo e visualmente atraente.
- Responder a perguntas de negócio pré-definidas utilizando análise exploratória de dados.

## 📈 Perguntas de Negócio Respondidas
O dashboard foi estruturado para responder às seguintes questões através das abas de cálculos:
1. **Faturamento Total de vendas de planos anuais** (agregando todas as assinaturas adicionais).
2. **Faturamento Total de vendas de planos anuais**, categorizado e comparado pelo status de **Renovação Automática** (Ativa vs. Inativa).
3. **Total de Vendas (Receita) de Assinaturas do EA Play** separado por tipo de plano (Core, Standard, Ultimate).
4. **Total de Vendas (Receita) de Assinaturas do Minecraft Season Pass** categorizado pelos planos dos assinantes.

## 💾 Sobre a Base de Dados (Dicionário de Dados)
Os dados utilizados neste projeto simulam o banco de dados de vendas de assinaturas e add-ons (passes de temporada) de uma plataforma de jogos (estilo Xbox Game Pass). 

As principais colunas da aba `Bases` incluem:
- **Subscriber ID:** Identificador único do assinante.
- **Name:** Nome do cliente.
- **Plan:** Tipo de plano contratado (Ex: *Ultimate, Standard, Core*).
- **Start Date:** Data de início da assinatura.
- **Auto Renewal:** Indicador de renovação automática (*Yes / No*).
- **Subscription Price:** Preço base da assinatura.
- **Subscription Type:** Frequência de pagamento (*Monthly, Quarterly, Annual*).
- **EA Play Season Pass / Price:** Indicador de contratação do passe do EA Play e seu respectivo valor.
- **Minecraft Season Pass / Price:** Indicador de contratação do passe do Minecraft e seu respectivo valor.
- **Coupon Value:** Descontos aplicados à compra.
- **Total Value:** Valor total faturado (Preço Base + Passes - Cupons).

## 🚀 Orientações para Reprodução e Uso
Para visualizar o projeto e interagir com o Dashboard, siga as instruções abaixo:

1. **Faça o Download do Arquivo Excel:**
   - Clone este repositório: `git clone (https://github.com/lucasdatass/excel-dados-dio/)`
   - Ou faça o download direto do arquivo `.xlsx` disponível na pasta principal.
2. **Abra o arquivo no Microsoft Excel:**
   - É recomendado utilizar o Microsoft Excel (versão 2016 ou superior / Microsoft 365) para garantir total compatibilidade de gráficos e segmentações de dados.
3. **Navegue pelas Abas (Planilhas):**
   - **Dashboard:** Visão principal com os gráficos e KPIs. Interaja com os filtros (Slicers) para mudar a visualização dinamicamente.
   - **Bases:** Onde estão localizados os dados brutos.
   - **Cálculos:** Onde as Tabelas Dinâmicas estão configuradas para alimentar os gráficos.
   - **Assets:** Paleta de cores, ícones e logos utilizados na customização visual.
4. *(Opcional)* Se as abas de base e cálculos estiverem ocultas, basta clicar com o botão direito sobre qualquer aba visível, selecionar **"Reexibir..."** (Unhide) e escolher as abas que deseja analisar.

## 🛠️ Tecnologias Utilizadas
- **Microsoft Excel** (Tabelas Dinâmicas, Segmentação de Dados, Gráficos Dinâmicos).
- **Tratamento de Dados** (Limpeza de formatação, formatação condicional).
- **Storytelling com Dados** (Uso inteligente de paletas de cores e design de interface limpa).

---
*Desafio desenvolvido por Lucas Santos. Sinta-se à vontade para se conectar e compartilhar feedbacks!* 👾🎮
