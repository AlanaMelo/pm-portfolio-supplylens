# SupplyLens — Dashboards Sugeridos

---

## Dashboard 1: Executive Dashboard (para CFO e Diretoria)

**Audiência:** CFO, Diretor Industrial, CEO  
**Frequência de atualização:** Semanal (toda segunda-feira)  
**Ferramenta:** Looker (compartilhado via link, sem necessidade de login)  
**Responsável pelo monitoramento:** Head de Customer Success

### Widgets

| Widget | Descrição | Fonte de Dado | Atualização |
|---|---|---|---|
| **ROI Estimado do Trimestre** | Custo de emergências evitadas estimado (alertas resolvidos × custo médio por ruptura definido pelo cliente) | `alerts` + parâmetro cliente | Semanal |
| **Rupturas Evitadas (estimativa)** | Número de alertas P0 que foram tratados antes do prazo de ruptura | `alerts WHERE severity='critical' AND resolved_before_impact=true` | Semanal |
| **Score Médio da Cadeia** | Média ponderada do health score de todos os fornecedores críticos | `supplier_score_history` | Diária |
| **Fornecedores em Risco (Vermelho)** | Contagem de fornecedores com score < 40 | `suppliers WHERE current_score < 40` | Diária |
| **Tendência de OTIF** | Gráfico de linha mostrando % de entregas no prazo e na qualidade esperada, últimos 12 meses | `purchase_orders` (via ERP sync) | Semanal |
| **Custo de Compras de Emergência** | Valor total de pedidos marcados como "urgente" no ERP | `purchase_orders WHERE is_emergency=true` | Semanal |

---

## Dashboard 2: Product Dashboard (para PM e time de produto)

**Audiência:** Product Manager, Head de Produto  
**Frequência de atualização:** Diária  
**Ferramenta:** Amplitude  
**Responsável:** Product Manager

### Widgets

| Widget | Descrição | Fonte de Dado | Atualização |
|---|---|---|---|
| **North Star Metric** | Fornecedores críticos monitorados com alerta nos últimos 30 dias | Amplitude, evento `alert_received` + `suppliers` | Diária |
| **Funnel de Ativação** | Conversão em cada etapa: trial → ERP → onboarding → alerta → pago | Amplitude Funnel | Diária |
| **DAU / MAU Ratio** | Stickiness do produto | Amplitude, sessões únicas | Diária |
| **Retenção por Cohort** | Curva de retenção semana a semana por cohort de aquisição | Amplitude Retention | Semanal |
| **Feature Adoption** | % de contas usando: alertas, relatório semanal, export, WhatsApp | Amplitude, events por account_id | Semanal |
| **Tempo Médio de Onboarding** | Mediana do tempo entre `trial_started` e `onboarding_completed` | Amplitude, time-between-events | Diária |
| **Alertas Enviados vs. Abertos** | Taxa de abertura de alertas por canal (e-mail vs. WhatsApp) | Amplitude + e-mail analytics | Diária |
| **NPS Trend** | Evolução do NPS mensal | NPS tool (Delighted) | Mensal |

---

## Dashboard 3: Operations Dashboard (para Supply Chain Manager — dentro do produto)

**Audiência:** Supply Chain Manager, Comprador Sênior  
**Frequência de atualização:** A cada 4 horas (sincronização com ERP)  
**Ferramenta:** Frontend do próprio SupplyLens (tela nativa)  
**Responsável:** Usuário final

### Widgets

| Widget | Descrição | Fonte de Dado | Atualização |
|---|---|---|---|
| **Semáforo de Fornecedores** | Cards com contagem de fornecedores Críticos em verde/amarelo/vermelho | `suppliers` + `supplier_score_history` | 4h |
| **Alertas Abertos** | Lista de alertas ativos com urgência, ordenados por prioridade | `alerts WHERE status='open'` | Tempo real |
| **Entregas da Próxima Semana** | Lista de pedidos com prazo nos próximos 7 dias + status de risco | `purchase_orders` (ERP sync) | 4h |
| **Top 5 Fornecedores em Queda** | Fornecedores com maior queda de score nos últimos 30 dias | `supplier_score_history` | Diária |
| **OTIF da Semana** | % de entregas on-time e in-full na semana atual | `purchase_orders` | 4h |
| **Últimas Atividades** | Feed cronológico: alertas gerados, scores alterados, relatórios enviados | `alerts` + `events` | Tempo real |
| **Próximo Relatório** | Countdown para próximo envio do relatório automático + preview | `report_schedule` | Tempo real |
