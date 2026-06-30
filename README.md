# SupplyLens — Visibilidade Inteligente da Cadeia de Suprimentos

![Status](https://img.shields.io/badge/status-discovery%20concluído-brightgreen)
![Phase](https://img.shields.io/badge/fase-beta%20fechado-blue)
![Version](https://img.shields.io/badge/versão-0.9.1-orange)
![PRD](https://img.shields.io/badge/PRD-v1.2-yellow)

---

## Overview

Mid-market manufacturers lose an average of 8% of annual revenue to supply chain disruptions — yet most still manage supplier relationships through spreadsheets and legacy ERP systems with no real-time visibility layer. SupplyLens was designed to solve exactly this: a B2B SaaS platform that transforms fragmented supplier data into actionable risk alerts, without replacing existing ERP infrastructure.

The discovery phase involved 14 in-depth interviews with CFOs, Supply Chain Managers, and Senior Buyers across manufacturing companies with 200–2,000 employees. The core insight: teams weren't lacking data — they were drowning in it, with no system to surface what actually mattered. This shifted the product positioning from "analytics platform" to "exception management layer," a decision that directly shaped the entire roadmap.

Competitive analysis covered Resilinc, FourKites, project44, and Elementum — revealing a clear gap in the mid-market segment, where enterprise solutions were overbuilt and overpriced. The go-to-market strategy prioritized Totvs and SAP integrations over advanced features, validated through RICE scoring with explicit calculations for each initiative.

The project includes a complete PRD with 25+ user stories and acceptance criteria, a 12-month roadmap divided by quarter, a 5-experiment A/B testing plan with sample size calculations, and a full analytics instrumentation plan covering 20+ events across Segment and Amplitude.

---

## Visão Geral

**SupplyLens** é uma plataforma SaaS B2B de visibilidade da cadeia de suprimentos para fabricantes de médio porte no Brasil e América Latina. O produto conecta dados de fornecedores, ERPs legados e dados de mercado para entregar alertas de risco, visibilidade de estoque e relatórios de exceção em tempo real — sem substituir os sistemas existentes.

> "Sabemos que algo está errado somente quando a linha de produção para. Precisamos saber antes."  
> — Supply Chain Manager, indústria automotiva, São Paulo

---

## O Problema

Fabricantes de médio porte (200–2.000 funcionários) operam com:

- **ERPs legados** (SAP B1, Totvs, Senior) sem camada analítica adequada
- **Planilhas manuais** para monitoramento de fornecedores críticos
- **Falta de visibilidade em N-tier**: sabem o que o fornecedor direto tem, mas não o fornecedor do fornecedor
- **Reação, não prevenção**: descobrem rupturas quando já causaram impacto na produção

**Impacto financeiro médio por ruptura não prevista:** R$ 380.000 (downtime de linha + compras de emergência + multas contratuais).

---

## A Solução

SupplyLens entrega três capacidades fundamentais:

1. **Monitor de Fornecedores**: dashboard com health score de cada fornecedor crítico, baseado em dados de entrega, qualidade, capacidade financeira e alertas externos
2. **Alertas de Risco Preditivos**: notificações proativas quando sinais de risco são detectados (atrasos recorrentes, problemas financeiros do fornecedor, desastres logísticos na região)
3. **Relatórios de Exceção Automatizados**: substituição de reuniões semanais de supply chain por relatórios automáticos com desvios e recomendações de ação

---

## Principais Decisões de Produto

| Decisão | Alternativa Considerada | Justificativa |
|---|---|---|
| Integração via API com ERPs, não substituição | Construir ERP próprio | Reduz time-to-value; clientes não abandonam investimento em ERP |
| Foco em alertas, não em dashboards | BI genérico | Usuário não quer mais uma tela para olhar; quer ser avisado quando algo errado acontece |
| Freemium para 1 fornecedor monitorado | Trial de 14 dias | Gera hábito de uso antes da decisão de compra |
| Mobile-first para alertas, web para análise | Apenas web | Gerentes recebem alertas fora do escritório |
| Score de risco próprio (não terceirizado) | APIs de credit scoring | Diferenciação e controle do ativo de dados |

---

## Resultados Esperados (12 meses)

| Métrica | Meta |
|---|---|
| ARR | R$ 4,2M |
| Clientes ativos | 85 empresas |
| NPS | ≥ 52 |
| Churn anual | ≤ 8% |
| Tempo médio até primeiro alerta recebido | ≤ 3 dias após onboarding |
| Redução de rupturas relatada pelos clientes | ≥ 35% |

---

## Stack Sugerida

**Frontend:** React + TypeScript, Tailwind CSS, Recharts  
**Backend:** Node.js (NestJS), PostgreSQL, Redis  
**Integrações:** Webhooks + REST API para SAP, Totvs, Senior  
**Analytics:** Segment → Amplitude  
**Infraestrutura:** AWS (ECS, RDS, SQS)  
**Alertas:** AWS SNS + Firebase Cloud Messaging  

---

## Estrutura do Projeto

```
project-1-supplylens/
├── README.md
├── docs/
│   └── overview.md               # Contexto, oportunidade, visão
├── research/
│   ├── market_research.md        # TAM/SAM/SOM, concorrentes
│   └── user_research.md          # Entrevistas, JTBD, insights
├── personas/
│   ├── personas.md               # 3 personas detalhadas
│   └── icp.md                    # Ideal Customer Profile
├── prd/
│   └── prd_v1.md                 # PRD completo v1.2
├── roadmap/
│   ├── roadmap.md                # Roadmap 12 meses com RICE
│   └── prioritization.md        # Framework e decisões
├── analytics/
│   ├── metrics.md                # NSM, KPIs, metas
│   ├── analytics_plan.md         # Eventos, ferramentas, funil
│   └── dashboard.md              # 3 dashboards sugeridos
├── design/
│   ├── user_journey.md           # Jornada do Supply Chain Manager
│   └── wireframes.md             # Wireframes em texto/ASCII
├── backlog/
│   └── user_stories.md           # 25+ user stories priorizadas
└── apresentacao/
    ├── launch_plan.md            # GTM, fases, comunicação
    ├── experimentation_plan.md   # 5 experimentos A/B
    └── risks_tradeoffs.md        # Riscos e trade-offs
```

---

## Imagens Sugeridas para o Repositório

- `docs/images/architecture_diagram.png` — Diagrama de integração com ERPs
- `docs/images/risk_score_model.png` — Modelo de health score de fornecedores
- `docs/images/dashboard_mockup.png` — Mockup do dashboard principal
- `docs/images/alert_flow.png` — Fluxo de detecção e notificação de risco

---

## Como Navegar neste Portfólio

1. Comece por [`docs/overview.md`](docs/overview.md) para entender o contexto
2. Leia [`research/user_research.md`](research/user_research.md) para ver o processo de discovery
3. Consulte [`prd/prd_v1.md`](prd/prd_v1.md) para o documento de requisitos completo
4. Veja [`roadmap/roadmap.md`](roadmap/roadmap.md) para as decisões de priorização
5. Explore [`analytics/metrics.md`](analytics/metrics.md) para o modelo de sucesso

---

*Projeto de portfólio desenvolvido por [Seu Nome] | Product Manager Sênior*  
*Contato: [linkedin.com/in/seuperfil](https://linkedin.com)*
