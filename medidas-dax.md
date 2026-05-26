# Medidas DAX recomendadas

```DAX
Total Chamados = COUNTROWS(chamados_suporte)
```

```DAX
Chamados Resolvidos =
CALCULATE(
    COUNTROWS(chamados_suporte),
    chamados_suporte[Status] = "Resolvido"
)
```

```DAX
Chamados Abertos =
CALCULATE(
    COUNTROWS(chamados_suporte),
    chamados_suporte[Status] = "Aberto"
)
```

```DAX
SLA Cumprido =
CALCULATE(
    COUNTROWS(chamados_suporte),
    chamados_suporte[SLA] = "Cumprido"
)
```

```DAX
% SLA Cumprido =
DIVIDE([SLA Cumprido], [Total Chamados], 0)
```

```DAX
Tempo Médio de Resolução =
AVERAGE(chamados_suporte[TempoResolucaoHoras])
```
