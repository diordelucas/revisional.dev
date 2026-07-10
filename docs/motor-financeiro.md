# Motor financeiro pericial

`CalculadoraFinanceiraService` **não usa bibliotecas financeiras de terceiros**: a
precisão e a memória de cálculo precisam ser reproduzíveis para o laudo. Recebe
DTOs e devolve DTO; determinístico (mesma entrada ⇒ mesma saída).

## 1. Conversão de taxa

```
taxa_anual = (1 + taxa_mensal)^12 − 1
taxa_mensal = (1 + taxa_anual)^(1/12) − 1
```

## 2. PRICE (parcela fixa)

Sistema de amortização em que todas as parcelas têm o mesmo valor:

```
PMT = PV · i / (1 − (1 + i)^−n)
```

onde `PV` = principal, `i` = taxa mensal, `n` = número de parcelas.

## 3. Engenharia reversa da taxa (bisseção)

Quando o contrato **omite a taxa de juros**, o sistema a descobre por
**bisseção**: um método numérico que estreita um intervalo `[0, 1]` pela metade a
cada passo, testando qual taxa reproduz a parcela contratada. É determinístico —
o limite de iterações vem de `ParametrosSistema` (sem números mágicos).

!!! note "Por que não resolver direto?"
    A fórmula PRICE não é inversível algebricamente para `i`. A bisseção acha a
    raiz numericamente com precisão controlada e resultado sempre igual.

## 4. CET anual (XIRR / VPL)

O **CET** (Custo Efetivo Total) inclui juros + tarifas + seguros + IOF. É apurado
montando o **fluxo de caixa em dias corridos** (entrada no dia 0, parcelas nos
vencimentos) e achando a taxa que **zera o VPL** (Valor Presente Líquido) — a
técnica *XIRR*. Também resolvido por bisseção sobre o VPL.

## 5. Spread e classificação de risco

```
R = taxa_contrato / taxa_mercado
```

| Faixa | Classificação |
| --- | --- |
| `R ≥ 2,0` | Indício técnico **forte** de onerosidade excessiva |
| `R ≥ 1,5` | Indício técnico **moderado** |
| `R > 1,0` | Acima da média, sem conclusão isolada |
| `R ≤ 1,0` | Sem indício matemático |

Os limiares (`toleranciaForte`, `toleranciaModerada`) vêm de `ParametrosSistema`.

## Saída

O `ResultadoCalculo` traz premissas, inconsistências, tabela PRICE completa,
memória de cálculo (valores intermediários), classificação de risco e a conclusão
técnica — tudo o que instrui o laudo. As conclusões são sempre **cautelares**: a
taxa média do BCB é parâmetro técnico, não teto legal automático.
