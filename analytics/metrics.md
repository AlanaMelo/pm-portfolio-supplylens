# SupplyLens — Métricas e North Star

---

## 1. North Star Metric

### **"Fornecedores críticos monitorados com alerta recebido nos últimos 30 dias"**

**Por que esta métrica:**

A North Star Metric captura o núcleo de valor que entregamos: o usuário está ativamente monitorando fornecedores críticos E o sistema está gerando alertas (prova de que há engajamento real, não apenas login). 

Uma empresa com 30 fornecedores críticos monitorados que recebeu pelo menos 3 alertas no último mês está usando o produto para o que ele foi feito. Empresas que abrem o sistema mas não recebem alertas podem estar inativas ou sem risco — mas mais provavelmente estão com dados desatualizados.

**Como medir:** `COUNT(DISTINCT supplier_id) WHERE criticality = 'Critico' AND last_alert_date >= NOW() - 30 days GROUP BY account_id`

**Meta 6 meses:** 800 fornecedores críticos monitorados (16 por conta × 50 contas)  
**Meta 12 meses:** 2.550 fornecedores críticos monitorados (30 por conta × 85 contas)

---

## 2. KPIs por Pilar

### Aquisição

| KPI | Definição | Meta 6M | Meta 12M |
|---|---|---|---|
| MQLs / mês | Leads qualificados pelo marketing | 80 | 150 |
| SQLs / mês | Leads qualificados por vendas | 30 | 60 |
| Taxa de conversão Trial → Pago | % trials que convertem em cliente pago | 22% | 28% |
| CAC | Custo de aquisição por cliente | R$ 8.500 | R$ 7.000 |
| Payback CAC | Meses para recuperar CAC | 8 meses | 6 meses |

### Ativação

| KPI | Definição | Meta 6M | Meta 12M |
|---|---|---|---|
| Tempo até primeiro alerta | Horas entre onboarding completo e primeiro alerta | < 48h | < 24h |
| Taxa de ativação | % de novos clientes com ERP integrado em 7 dias | 75% | 85% |
| Onboarding completion | % que completa o wizard de setup | 70% | 80% |
| First week engagement | Usuários que voltam ao sistema nos 7 primeiros dias | 60% | 70% |

### Retenção

| KPI | Definição | Meta 6M | Meta 12M |
|---|---|---|---|
| Churn mensal | % de contas que cancelam por mês | < 2% | < 1.5% |
| Churn anual | % de contas que cancelam no ano | < 18% | < 12% |
| DAU/MAU | Usuários diários / mensais | > 30% | > 40% |
| Feature adoption: alertas | % de contas com pelo menos 1 alerta configurado | 90% | 95% |
| Feature adoption: relatório semanal | % de contas com relatório semanal ativo | 65% | 75% |

### Receita

| KPI | Definição | Meta 6M | Meta 12M |
|---|---|---|---|
| ARR | Annual Recurring Revenue | R$ 2,1M | R$ 4,2M |
| MRR | Monthly Recurring Revenue | R$ 175K | R$ 350K |
| ARPU | Receita média por conta ativa | R$ 46.000/ano | R$ 49.000/ano |
| NRR | Net Revenue Retention | > 105% | > 110% |
| Expansão de seats | % de contas com mais de 2 usuários pagantes | 20% | 35% |

### Referral

| KPI | Definição | Meta 6M | Meta 12M |
|---|---|---|---|
| NPS | Net Promoter Score | ≥ 45 | ≥ 52 |
| Referrals por mês | Novos leads vindos de indicação de clientes | 5 | 15 |
| % de novos clientes via indicação | Share de aquisição por referral | 15% | 25% |

---

## 3. Guardrail Metrics (Não Piorar)

Métricas que não podem cair, independentemente das otimizações de crescimento:

| Guardrail | Threshold | Ação se violado |
|---|---|---|
| SLA de uptime | < 99.5% → escalar para eng. | Congelar releases até resolver |
| Tempo de carregamento do dashboard | > 5 segundos | Bug P0, hotfix imediato |
| Taxa de falha de integração ERP | > 5% das sincronizações | Investigação imediata, notificar clientes afetados |
| Alertas com falso positivo | > 20% dos alertas reportados pelo usuário | Revisão do modelo de detecção |
| CSAT de suporte | < 80% de satisfação | Review de processo de suporte |

---

## 4. Métricas de Engajamento de Produto

| Evento | Frequência Esperada (usuário ativo) |
|---|---|
| Login no sistema | 3–5x por semana |
| Visualização de perfil de fornecedor | 5–10x por semana |
| Resposta a alerta (marcar como em tratamento) | Toda vez que alerta é recebido |
| Geração manual de relatório | 1–2x por semana |
| Atualização de classificação de fornecedor | 1–2x por mês |
| Adição de nota em fornecedor | 2–5x por semana |
