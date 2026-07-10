# Sistema Revisional Bancário

Plataforma **SaaS B2B** para advogados e auditores jurídicos que automatiza a
**auditoria de contratos de financiamento bancário** (foco em veículos, pessoa física).

## O que o sistema faz

1. **Lê o contrato** — extrai o texto do PDF; se for escaneado (imagem), usa **OCR**
   (*Optical Character Recognition*, via Tesseract).
2. **Estrutura os dados** — identifica valor financiado, prazo, parcela, taxas e
   tarifas com **regex** e **IA (LLM via OpenRouter)**. Nada é aplicado
   automaticamente: viram *candidatos* que o operador confere campo a campo.
3. **Calcula os juros reais** — motor matemático pericial (PRICE, bisseção para
   apurar taxa oculta, CET por fluxo de caixa).
4. **Compara com o mercado** — taxa média do **Banco Central** (série SGS 25471).
5. **Audita** — score 0–100, matriz de checagens e *fingerprint* determinístico.
6. **Gera laudos** — 4 PDFs periciais + pacote ZIP com `auditoria.json`.

## Componentes

| Componente | Stack | Papel |
| --- | --- | --- |
| **[revisional-backend](arquitetura.md)** | Java 17, Spring Boot 4.1 (WAR/Tomcat) | API REST, cálculos, OCR/IA, PDFs |
| **revisional-frontend** | React 19, Material UI v7 | Interface do operador |
| **[revisional-api](api.md)** | OpenAPI 3.0 | Contrato da API REST |

## Glossário rápido

- **DadosContrato** — dados financeiros brutos extraídos do contrato.
- **ReferenciaMercado** — taxa da API SGS 25471 do Banco Central.
- **ResultadoCalculo** — laudo processado (diferenças + conclusões).
- **CET** — Custo Efetivo Total (juros + tarifas + seguros + IOF).
- **Bisseção** — algoritmo numérico para achar a taxa/CET quando o contrato a omite.
- **Spread** — descolamento da taxa do contrato frente à do mercado.
- **Tenant** — um escritório/empresa (unidade de isolamento multi-tenant).

> Fonte de verdade complementar: `CLAUDE.md` e `contexto.md` na raiz do repositório.
