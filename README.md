# NimbusTech Service Desk Analytics
<p align="center">
  <img src="images/identidade_nimbustech.png" alt="Identidade NimbusTech" width="800"/>
</p>

Dashboard em **Power BI** para análise de desempenho operacional do time de Service Desk da empresa fictícia Nimbus Tech, separado em guias para análise dos principais KPI's da área, além de produtividade do time, qualidade (QA) e satisfação do cliente (CSAT).

## Objetivo do Projeto
Transformar dados brutos de atendimento em indicadores acionáveis para gestão, respondendo a perguntas como:
- Como evolui o volume de chamados e o cumprimento de SLA (TMA, TME e TME Fila)?
- Qual o desempenho individual de cada analista considerando volume, agilidade e qualidade?
- Quais são os principais motivos de desvio na monitoria e onde se concentram os detratores (notas 1 e 2 no CSAT)?

## Estrutura dos Dados
- **Base Operacional (`Base_Chamados`):** 47.396 chamados registrados (INCIDENTE, DÚVIDAS e SERVIÇOS).
- **Base de Qualidade (`Base_Monitoria`):** 152 avaliações mensais (1 por mês por analista ativo) com nota ponderada e controle de erro crítico.
- **Dimensão Tempo (`Calendario`):** tabela calendário relacionada às bases de fato em modelo **Star Schema** (relacionamentos `1:*`).

## Páginas do Dashboard

### Capa
Capa interativa que permite navegação entre as páginas.
![Capa do Dashboard](images/capa_dashboard.png)

### 1. Visão Geral
KPIs consolidados de volume de tickets, status, TMA/TME/TME Fila, % de SLA e tendências por tipo de atendimento.
![Visão Geral](images/visao_geral.png)

### 2. Desempenho Operacional
Ranking dinâmico de atendentes (`RANKX`), performance individual comparada e indicadores de monitoria QA.
![Desempenho Operacional](images/desempenho_operacional.png)

### 3. Qualidade & CSAT
Análise da pesquisa de satisfação (notas 1 a 5), nota média CSAT, evolução mensal e distribuição de detratores.
![Qualidade e CSAT](images/qualidade.png)

### 4. Atendimentos Detalhados
Aba oculta na páginação, disponível ao clicar no botão "Ver detalhes" disponível em todas as páginas.
![Atendimentos Detalhados](images/detalhamento.png)

## Acesse o Dashboard Interativo
[Clique aqui para visualizar o dashboard no Power BI](https://app.powerbi.com/view?r=eyJrIjoiMWQ1MDNkN2EtOGVjOC00YmNlLTkxMmYtNTAzNmUxMjM4NjYwIiwidCI6IjE4MzRiYzA1LWU2ZDYtNDcwYy1hMmE1LWNjN2M5NjQ2ZDFkNCJ9)


## Ferramentas e Técnicas Utilizadas
- **Power BI Desktop** (Modelagem Star Schema, Navegação de Páginas e Drill-through)
- **Power Query** (Limpeza de dados, padronização de categorias e tipagem Data/DataHora)
- **DAX** (Medidas de tempo formatadas `HH:MM:SS`, `RANKX` dinâmico com `ALLSELECTED`, percentuais com `CALCULATE`/`DIVIDE` e médias ponderadas)
- **Python (Pandas / OpenPyXL)** (Geração estruturada da base de monitoria e validações)

## Medidas DAX (`_MEDIDAS`)
[Ver dicionário completo de medidas DAX](MEDIDAS_DAX.md)


