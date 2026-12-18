## Medidas DAX (`_MEDIDAS`)

<details>
  <summary><b>Clique para expandir todas as medidas DAX do projeto</b></summary>

### Volumetria e Operação

```dax
Total Tickets = DISTINCTCOUNT(Base_Chamados[ID_Chamado])

Total Encerrados = CALCULATE([Total Tickets], Base_Chamados[Status] = "Fechado")

Total Abertos = CALCULATE([Total Tickets], Base_Chamados[Status] = "Aberto")

Total Em Andamento = CALCULATE([Total Tickets], Base_Chamados[Status] = "Em andamento")

Total_tipo_atendimento = DISTINCTCOUNT(Base_Chamados[Tipo_Atendimento])

Média Tickets por Atendente =
DIVIDE(
    [Total Tickets],
    DISTINCTCOUNT(Base_Chamados[Atendente]),
    0
)

Taxa de Resolução = DIVIDE([Total Encerrados], [Total Tickets], 0)

Ranking Atendente =
IF(
    HASONEVALUE(Base_Chamados[Atendente]),
    RANKX(
        ALLSELECTED(Base_Chamados[Atendente]),
        [Total Tickets],
        ,
        DESC,
        DENSE
    ),
    BLANK()
)

Resumo_Categoria = SUMMARIZE(Base_Chamados, Base_Chamados[Categoria])
```

### Tempos e SLA

```dax
TMA =
VAR MediaDias =
    CALCULATE(
        AVERAGE(Base_Chamados[SLA_Duracao]),
        Base_Chamados[Status] = "Fechado",
        Base_Chamados[SLA_Duracao] > 0
    )
VAR TotalSegundos = ROUND(MediaDias * 86400, 0)
VAR Horas = INT(TotalSegundos / 3600)
VAR Minutos = INT(MOD(TotalSegundos, 3600) / 60)
VAR Segundos = MOD(TotalSegundos, 60)
RETURN
    COALESCE(
        FORMAT(Horas, "00") & ":" &
        FORMAT(Minutos, "00") & ":" &
        FORMAT(Segundos, "00"),
        "00:00:00"
    )

TME =
VAR MediaDias =
    CALCULATE(
        AVERAGE(Base_Chamados[SLA_Espera]),
        Base_Chamados[Status] = "Fechado",
        Base_Chamados[SLA_Duracao] > 0
    )
VAR TotalSegundos = ROUND(MediaDias * 86400, 0)
VAR Horas = INT(TotalSegundos / 3600)
VAR Minutos = INT(MOD(TotalSegundos, 3600) / 60)
VAR Segundos = MOD(TotalSegundos, 60)
RETURN
    COALESCE(
        FORMAT(Horas, "00") & ":" &
        FORMAT(Minutos, "00") & ":" &
        FORMAT(Segundos, "00"),
        "00:00:00"
    )

TME fila =
VAR MediaDias =
    CALCULATE(
        AVERAGE(Base_Chamados[SLA_Fila]),
        Base_Chamados[Status] = "Fechado",
        Base_Chamados[SLA_Duracao] > 0
    )
VAR TotalSegundos = ROUND(MediaDias * 86400, 0)
VAR Horas = INT(TotalSegundos / 3600)
VAR Minutos = INT(MOD(TotalSegundos, 3600) / 60)
VAR Segundos = MOD(TotalSegundos, 60)
RETURN
    COALESCE(
        FORMAT(Horas, "00") & ":" &
        FORMAT(Minutos, "00") & ":" &
        FORMAT(Segundos, "00"),
        "00:00:00"
    )

TMA (Minutos) = AVERAGE(Base_Chamados[Tempo_Resolucao_Minutos])

TME (Minutos) =
AVERAGEX(
    Base_Chamados,
    HOUR(Base_Chamados[SLA_Espera]) * 60 +
    MINUTE(Base_Chamados[SLA_Espera]) +
    DIVIDE(SECOND(Base_Chamados[SLA_Espera]), 60)
)

TME Fila (Minutos) =
AVERAGEX(
    Base_Chamados,
    HOUR(Base_Chamados[SLA_Fila]) * 60 +
    MINUTE(Base_Chamados[SLA_Fila]) +
    DIVIDE(SECOND(Base_Chamados[SLA_Fila]), 60)
)

DesvPad TMA =
VAR TotalSegundos = STDEV.P(Base_Chamados[SLA_Duracao])
VAR Horas = INT(TotalSegundos / 3600)
VAR Minutos = INT(MOD(TotalSegundos, 3600) / 60)
VAR Segundos = INT(MOD(TotalSegundos, 60))
RETURN
    FORMAT(Horas, "00") & ":" & FORMAT(Minutos, "00") & ":" & FORMAT(Segundos, "00")

DesvPad TME =
VAR TotalSegundos = STDEV.P(Base_Chamados[SLA_Espera])
VAR Horas = INT(TotalSegundos / 3600)
VAR Minutos = INT(MOD(TotalSegundos, 3600) / 60)
VAR Segundos = INT(MOD(TotalSegundos, 60))
RETURN
    FORMAT(Horas, "00") & ":" & FORMAT(Minutos, "00") & ":" & FORMAT(Segundos, "00")

Duração acima do SLA =
VAR TotalAtendimentos = COUNT(Base_Chamados[SLA_Duracao])
VAR AtendimentosAcimaSLA =
    COUNTROWS(
        FILTER(
            Base_Chamados,
            Base_Chamados[SLA_Duracao] > TIME(1, 30, 0)
        )
    )
RETURN
    COALESCE(DIVIDE(AtendimentosAcimaSLA, TotalAtendimentos, 0), 0)

Espera acima do SLA =
VAR TotalAtendimentos = COUNT(Base_Chamados[SLA_Espera])
VAR AtendimentosAcimaSLA =
    COUNTROWS(
        FILTER(
            Base_Chamados,
            Base_Chamados[SLA_Espera] > TIME(0, 8, 0)
        )
    )
RETURN
    COALESCE(DIVIDE(AtendimentosAcimaSLA, TotalAtendimentos, 0), 0)

Fila acima do SLA =
VAR TotalAtendimentos = COUNT(Base_Chamados[SLA_Fila])
VAR AtendimentosAcimaSLA =
    COUNTROWS(
        FILTER(
            Base_Chamados,
            Base_Chamados[SLA_Fila] > TIME(0, 5, 0)
        )
    )
RETURN
    COALESCE(DIVIDE(AtendimentosAcimaSLA, TotalAtendimentos, 0), 0)
```

### Qualidade (QA / Monitoria)

```dax
Total monitorias = COUNTROWS(Base_Monitoria)

Nota Média QA = AVERAGE(Base_Monitoria[Nota_Final])

% Aprovação QA =
DIVIDE(
    CALCULATE(
        [Total monitorias],
        Base_Monitoria[Status_Monitoria] IN {"Excelente", "Aprovado"}
    ),
    [Total monitorias],
    0
)

% Aprovados =
VAR Total = COUNTROWS(Base_Monitoria)
VAR Aprovados =
    CALCULATE(
        COUNTROWS(Base_Monitoria),
        Base_Monitoria[Status_Monitoria] IN {"Aprovado", "Excelente"}
    )
RETURN
    DIVIDE(Aprovados, Total, 0)

% Atencao =
VAR Total = COUNTROWS(Base_Monitoria)
VAR Atencao =
    CALCULATE(
        COUNTROWS(Base_Monitoria),
        Base_Monitoria[Status_Monitoria] IN {"Atenção"}
    )
RETURN
    DIVIDE(Atencao, Total, 0)

% Reprovados =
VAR Total = COUNTROWS(Base_Monitoria)
VAR Reprovados =
    CALCULATE(
        COUNTROWS(Base_Monitoria),
        Base_Monitoria[Status_Monitoria] IN {"Reprovado", "Reprovado (Erro Crítico)"}
    )
RETURN
    DIVIDE(Reprovados, Total, 0)

% Erros Críticos =
DIVIDE(
    CALCULATE([Total monitorias], Base_Monitoria[Erro_Critico] = "Sim"),
    [Total monitorias],
    0
)
```

### Satisfação do Cliente (CSAT)

```dax
Média CSAT = AVERAGE(Base_Chamados[Avaliacao])

Percentual de avaliações =
VAR TotalAtendimentos = COUNT(Base_Chamados[ID_Chamado])
VAR TotalRespostas = COUNTROWS(FILTER(Base_Chamados, NOT(ISBLANK(Base_Chamados[Avaliacao]))))
RETURN
    DIVIDE(TotalRespostas, TotalAtendimentos, 0)

Qtd Detratores =
CALCULATE(
    COUNT(Base_Chamados[Avaliacao]),
    Base_Chamados[Avaliacao] IN {1, 2}
)
```

</details>
