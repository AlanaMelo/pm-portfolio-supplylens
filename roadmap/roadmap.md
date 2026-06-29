# SupplyLens — Roadmap 2024–2025

**Versão:** 2.0 | **Última atualização:** Maio 2024  
**Horizonte:** 12 meses (Q2 2024 – Q1 2025)

---

## Método de Priorização: RICE

**RICE Score = (Reach × Impact × Confidence) / Effort**

- **Reach:** Número de usuários ativos impactados por quarter
- **Impact:** 0.25 (mínimo), 0.5 (baixo), 1 (médio), 2 (alto), 3 (massivo)
- **Confidence:** % de certeza nos dados que embasam a estimativa (0–100%)
- **Effort:** Person-months para completar a initiative

---

## Q2 2024 — Foundation: MVP para Beta Fechado

**Objetivo do quarter:** Ter 15 clientes em beta fechado com primeiro alerta gerado

### Initiative 1.1: Integração Totvs Protheus v12

**Descrição:** Conectar via API REST ao Totvs Protheus para importar fornecedores, pedidos de compra e histórico de recebimento.

**Hipótese:** Se conseguirmos importar dados do ERP sem intervenção de TI, 80% dos prospects passarão da fase de avaliação técnica para contratação.

| Componente | Valor |
|---|---|
| Reach | 45 usuários (todos os clientes beta) |
| Impact | 3 (massivo — sem isso o produto não funciona) |
| Confidence | 80% |
| Effort | 4 person-months |
| **RICE Score** | **(45 × 3 × 0.80) / 4 = 27.0** |

**Prioridade:** P0 | **Status:** Em andamento | **Quarter:** Q2 2024

---

### Initiative 1.2: Integração SAP Business One

**Descrição:** Conectar via SAP B1 Service Layer para importar os mesmos dados do Totvs.

**Hipótese:** 40% dos prospects usam SAP B1 — sem essa integração, perdemos metade do mercado-alvo.

| Componente | Valor |
|---|---|
| Reach | 20 usuários (clientes SAP no beta) |
| Impact | 3 |
| Confidence | 85% |
| Effort | 3 person-months |
| **RICE Score** | **(20 × 3 × 0.85) / 3 = 17.0** |

**Prioridade:** P0 | **Status:** Em andamento | **Quarter:** Q2 2024

---

### Initiative 1.3: Health Score de Fornecedores v1

**Descrição:** Cálculo automático de score 0–100 baseado em pontualidade, qualidade e consistência de volume, usando dados do ERP.

**Hipótese:** Se o usuário vir um score claro por fornecedor ao abrir o sistema pela primeira vez, o "aha moment" será imediato e a ativação aumentará.

| Componente | Valor |
|---|---|
| Reach | 45 usuários |
| Impact | 2 |
| Confidence | 75% |
| Effort | 2.5 person-months |
| **RICE Score** | **(45 × 2 × 0.75) / 2.5 = 27.0** |

**Prioridade:** P0 | **Status:** Em andamento | **Quarter:** Q2 2024

---

### Initiative 1.4: Engine de Alertas v1

**Descrição:** Sistema de detecção e envio de alertas para eventos de risco configurados pelo usuário.

| Componente | Valor |
|---|---|
| Reach | 45 usuários |
| Impact | 3 |
| Confidence | 80% |
| Effort | 3 person-months |
| **RICE Score** | **(45 × 3 × 0.80) / 3 = 36.0** |

**Prioridade:** P0 | **Status:** Planejado | **Quarter:** Q2 2024

---

## Q3 2024 — Activation: Early Access (50 clientes)

**Objetivo do quarter:** 50 clientes pagantes, NPS ≥ 45, churn < 5%

### Initiative 2.1: Relatório Semanal Automático

**Descrição:** Geração e envio automático de relatório de supply chain toda sexta-feira.

**Hipótese:** Substituir o trabalho manual de 3 horas é o maior ganho percebido pelos usuários — vai ser o argumento de venda mais forte para renovação.

| Componente | Valor |
|---|---|
| Reach | 50 usuários |
| Impact | 2 |
| Confidence | 90% (validado em entrevistas) |
| Effort | 1.5 person-months |
| **RICE Score** | **(50 × 2 × 0.90) / 1.5 = 60.0** |

**Prioridade:** P0 | **Quarter:** Q3 2024

---

### Initiative 2.2: Alertas via WhatsApp Business

**Descrição:** Envio de alertas críticos via WhatsApp Business API além do e-mail.

**Hipótese:** 68% dos Supply Chain Managers preferem receber alertas críticos no WhatsApp (validado em survey). Aumentará engagement com alertas em 40%.

| Componente | Valor |
|---|---|
| Reach | 35 usuários (% que usam WhatsApp para trabalho) |
| Impact | 2 |
| Confidence | 68% |
| Effort | 2 person-months |
| **RICE Score** | **(35 × 2 × 0.68) / 2 = 23.8** |

**Prioridade:** P1 | **Quarter:** Q3 2024

---

### Initiative 2.3: Integração com Serasa Experian

**Descrição:** Adicionar indicadores de saúde financeira dos fornecedores via API Serasa ao health score.

| Componente | Valor |
|---|---|
| Reach | 50 usuários |
| Impact | 2 |
| Confidence | 70% |
| Effort | 3 person-months |
| **RICE Score** | **(50 × 2 × 0.70) / 3 = 23.3** |

**Prioridade:** P1 | **Quarter:** Q3 2024

---

### Initiative 2.4: Dashboard de ROI para CFO

**Descrição:** Tela dedicada mostrando alertas gerados, rupturas evitadas estimadas, e custo economizado para apresentação ao CFO.

| Componente | Valor |
|---|---|
| Reach | 50 usuários (50 CFOs indiretamente) |
| Impact | 1 |
| Confidence | 65% |
| Effort | 1.5 person-months |
| **RICE Score** | **(50 × 1 × 0.65) / 1.5 = 21.7** |

**Prioridade:** P1 | **Quarter:** Q3 2024

---

## Q4 2024 — Retention & Expansion: 85 clientes

**Objetivo:** 85 clientes, NRR ≥ 110%, expansão de usuários por conta

### Initiative 3.1: Exportação de Relatório para S&OP (PPTX/PDF)

| RICE Score | 18.5 | **Prioridade:** P1 | **Quarter:** Q4 2024 |
|---|---|---|---|

### Initiative 3.2: Integração Senior Sistemas

| RICE Score | 14.2 | **Prioridade:** P1 | **Quarter:** Q4 2024 |
|---|---|---|---|

### Initiative 3.3: Módulo de Avaliação de Novos Fornecedores

| RICE Score | 12.8 | **Prioridade:** P2 | **Quarter:** Q4 2024 |
|---|---|---|---|

### Initiative 3.4: Alertas de Eventos Externos (greves, clima)

| RICE Score | 11.5 | **Prioridade:** P2 | **Quarter:** Q4 2024 |
|---|---|---|---|

---

## Q1 2025 — Scale: 130 clientes, Expansão LATAM

### Initiative 4.1: Visibilidade Tier 2 (fornecedores dos fornecedores)

| RICE Score | 22.0 | **Prioridade:** P0 para segmento enterprise | **Quarter:** Q1 2025 |
|---|---|---|---|

### Initiative 4.2: App Mobile Nativo (iOS + Android)

| RICE Score | 16.3 | **Prioridade:** P1 | **Quarter:** Q1 2025 |
|---|---|---|---|

### Initiative 4.3: Marketplace de Fornecedores Alternativos

| RICE Score | 9.8 | **Prioridade:** P2 | **Quarter:** Q1 2025 |
|---|---|---|---|

---

## Visão Consolidada do Roadmap

```
Q2 2024 │ [████ Integração Totvs] [███ SAP B1] [██ Health Score] [███ Alertas v1]
Q3 2024 │ [██ Rel. Semanal] [██ WhatsApp] [███ Serasa] [██ ROI Dashboard]
Q4 2024 │ [██ Export PPTX] [███ Senior] [███ Avaliação Fornecedor] [██ Eventos Ext.]
Q1 2025 │ [████████ Tier 2 Visibility] [███ App Mobile] [████ Marketplace]
```
