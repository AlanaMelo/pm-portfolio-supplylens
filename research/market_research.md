# SupplyLens — Pesquisa de Mercado

**Versão:** 1.3  
**Data:** Março 2024  
**Autor:** Time de Produto SupplyLens  

---

## 1. Tamanho do Mercado (TAM/SAM/SOM)

### TAM — Total Addressable Market

O mercado global de **Supply Chain Visibility (SCV) Software** foi avaliado em **US$ 3,2 bilhões em 2024** e projeta crescimento a uma CAGR de 14,3% até 2030, atingindo US$ 7,1 bilhões (Gartner Supply Chain Technology Survey, 2024; Markets and Markets, 2024).

Drivers do crescimento global:
- Pós-pandemia: resiliência de supply chain tornou-se prioridade estratégica C-level
- Regulação ESG obrigando rastreabilidade da cadeia de fornecimento
- Digitalização de manufatura (Indústria 4.0) gerando dados que precisam de camada analítica
- Nearshoring acelerando complexidade de cadeias regionais

### SAM — Serviceable Addressable Market

**Foco geográfico:** Brasil + Argentina + Chile + Colômbia (fase 1)  
**Segmento:** Fabricantes de médio porte com receita anual entre R$ 30M e R$ 500M  
**Requisito tecnológico:** ERP modernizado (SAP B1, Totvs Protheus v12+, Senior Sistemas) com API disponível

| País | Empresas no Segmento | ERP Modernizado (est.) | SAM Endereçável |
|---|---|---|---|
| Brasil | 178.000 | 35% → 62.300 | 62.300 |
| Argentina | 42.000 | 28% → 11.760 | 11.760 |
| Chile | 18.500 | 45% → 8.325 | 8.325 |
| Colômbia | 22.000 | 32% → 7.040 | 7.040 |
| **Total** | **260.500** | | **89.425 empresas** |

**Ticket médio anual projetado:** R$ 48.000 (plano Professional) / R$ 96.000 (plano Enterprise)  
**Mix estimado:** 70% Professional / 30% Enterprise → ticket médio ponderado: R$ 62.400  
**SAM em valor:** 89.425 × R$ 62.400 = **R$ 5,6 bilhões**

### SOM — Serviceable Obtainable Market

Com foco inicial no Brasil e estratégia de inside sales + parceiros de ERP:

| Ano | Empresas Clientes | ARR Projetado | Market Share SAM Brasil |
|---|---|---|---|
| 2024 (Ano 1) | 45 | R$ 2,1M | 0,07% |
| 2025 (Ano 2) | 120 | R$ 6,8M | 0,19% |
| 2026 (Ano 3) | 280 | R$ 16,2M | 0,45% |

---

## 2. Tendências do Setor

### 2.1 Resiliência como Vantagem Competitiva

Antes de 2020, supply chain era um centro de custo. Após as crises de 2020–2022 (COVID, escassez de chips, bloqueio do Canal de Suez), passou a ser discutida na agenda do conselho. **72% dos CEOs de manufatura** citam "resiliência da cadeia de suprimentos" como prioridade para 2024–2025 (Deloitte Manufacturing Survey, 2024).

### 2.2 Visibilidade Multi-tier

A próxima fronteira não é monitorar fornecedores diretos (Tier 1), mas fornecedores dos fornecedores (Tier 2 e Tier 3). Incidentes como a escassez de semicondutores mostraram que a vulnerabilidade estava 3 camadas atrás na cadeia. Empresas líderes como Toyota e Volkswagen já exigem visibilidade Tier 2 de seus fornecedores brasileiros.

### 2.3 ESG e Due Diligence de Fornecedores

A **CSRD (Corporate Sustainability Reporting Directive)** europeia e a **Lei de Due Diligence** alemã (LkSG) criam obrigações para exportadores brasileiros comprovarem práticas de seus fornecedores. Fabricantes que exportam para Europa precisarão de sistemas de monitoramento — criando demanda regulatória além da demanda operacional.

### 2.4 IA para Detecção de Risco

Plataformas de primeira geração entregavam visibilidade reativa (onde está meu pedido?). A segunda geração usa ML para detectar padrões de risco antes do evento: fornecedor com pagamentos atrasados a funcionários tende a ter problema de qualidade 6 semanas depois. SupplyLens posiciona-se nesta segunda geração.

---

## 3. Análise de Concorrentes

### 3.1 Concorrentes Globais (Upmarket)

| Critério | Resilinc | FourKites | project44 | Elementum |
|---|---|---|---|---|
| **Foco** | Risco de fornecedor | Visibilidade de frete | Visibilidade de frete | Operações supply chain |
| **Mercado-alvo** | Enterprise (Fortune 500) | Enterprise global | Enterprise global | Enterprise global |
| **Preço estimado** | US$ 200K–500K/ano | US$ 150K–400K/ano | US$ 100K–350K/ano | US$ 250K+/ano |
| **Integração ERP** | Customizada (6–12 meses) | Customizada | APIs padrão | Customizada |
| **Visibilidade N-tier** | Sim (Tier 1–4) | Não (foco logístico) | Parcial | Parcial |
| **Alertas preditivos** | Sim (ML) | Parcial | Não | Parcial |
| **Presença no Brasil** | Limitada | Limitada | Não | Não |
| **Idioma PT-BR** | Não | Não | Não | Não |

**Gap identificado:** Nenhum desses players atende médias empresas no Brasil. O menor ticket (project44) ainda está 10x acima do que o segmento pode pagar, e a implementação exige projetos de TI de 6+ meses.

### 3.2 Concorrentes Locais (Adjacentes)

| Critério | Neogrid | GEO Sistemas | Intelipost | SupplyLens |
|---|---|---|---|---|
| **Foco** | Colaboração supply chain | Gestão de pedidos | Gestão de frete | Visibilidade de risco |
| **Mercado-alvo** | Mid-market BR | PME BR | Mid-market BR | Mid-market BR |
| **Preço** | R$ 30K–120K/ano | R$ 18K–60K/ano | R$ 24K–80K/ano | R$ 36K–96K/ano |
| **Alertas de risco** | Não | Não | Parcial (atraso de frete) | Sim |
| **Score de fornecedor** | Não | Não | Não | Sim |
| **Dados externos** | Não | Não | Não | Sim |
| **Integração ERP** | Sim (Totvs, SAP) | Sim (Totvs) | Parcial | Sim (SAP, Totvs, Senior) |

### 3.3 Posicionamento Estratégico

SupplyLens ocupa um **espaço vazio no mercado**: visibilidade de risco proativa para médias empresas no Brasil, com preço e implementação adequados ao segmento.

```
                    SOFISTICAÇÃO DE IA / RISCO
Alto │ Resilinc ★        project44 ●
     │         FourKites ●
     │
     │              [SupplyLens ★]
     │
Baixo│ Neogrid ●   GEO Sistemas ●   Intelipost ●
     └──────────────────────────────────────────
        PME        Mid-market        Enterprise
                   TAMANHO DO CLIENTE
```

---

## 4. Fontes de Dados

- Gartner Supply Chain Technology Survey 2024
- Markets and Markets: Supply Chain Visibility Market Report, 2024
- Confederação Nacional da Indústria (CNI): Indústria e Inovação 2024
- IBGE: Pesquisa Industrial Anual 2023
- Deloitte: 2024 Manufacturing Industry Outlook
- IDC: Latin America Supply Chain Management Software, 2024
- Entrevistas próprias com 24 fabricantes (Jan–Mar 2024)
- Análise de precificação via websites públicos e calls exploratórias com vendas dos concorrentes
