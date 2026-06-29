# SupplyLens — Riscos e Trade-offs

---

## 1. Matriz de Riscos

| # | Risco | Categoria | Likelihood | Impacto | Score | Mitigação |
|---|---|---|---|---|---|---|
| R1 | API do ERP do cliente desabilitada por política de TI | Técnico | Alto (35%) | Alto | 🔴 | Validar durante qualificação de vendas; ter fallback de importação via CSV |
| R2 | Concorrente global (Resilinc, project44) lança produto para mid-market com preço agressivo | Mercado | Médio (25%) | Alto | 🟡 | Acelerar construção de dado proprietário (score histórico) e relacionamento com canal; lock-in via integração profunda |
| R3 | Tempo de implementação excede 2 horas prometidos para clientes com ERPs customizados | Execução | Alto (40%) | Médio | 🟡 | Criar processo de diagnóstico técnico pré-venda; não prometer 2h para clientes com ERP altamente customizado |
| R4 | Taxa de falsos positivos nos alertas cria desconfiança e desengajamento | Técnico | Médio (30%) | Alto | 🔴 | Sistema de feedback explícito ("esse alerta foi útil?"); threshold conservador no início, refinado com dados reais |
| R5 | LGPD: dados de fornecedores considerados dados de pessoas físicas (CNPJ de MEI) | Regulatório | Baixo (15%) | Alto | 🟡 | Parecer jurídico antecipado; consentimento explícito; DPO contratado |
| R6 | Totvs lança funcionalidade nativa de monitoramento de fornecedores | Mercado | Médio (20%) | Alto | 🟡 | Posicionar como independente de ERP (multi-ERP); diferencial em dados externos e alertas preditivos |
| R7 | Dependência de APIs de terceiros (Serasa, INMET) com instabilidade ou mudança de preço | Técnico | Médio (25%) | Médio | 🟡 | Contratos com SLA; arquitetura com fallback gracioso quando dado externo está indisponível |
| R8 | Equipe de engenharia subdimensionada para o roadmap aprovado | Execução | Alto (45%) | Médio | 🟡 | Revisão de roadmap a cada quarter; corte de scope antes de atraso; contratação antecipada |
| R9 | Churn em massa no primeiro renewal (12 meses) por valor não percebido | Negócio | Médio (20%) | Alto | 🟡 | CSM ativo com QBRs trimestrais; dashboard de ROI visível para o usuário desde o onboarding |

---

## 2. Trade-offs Principais

### Trade-off 1: Profundidade de Score vs. Velocidade de Time-to-Value

**O dilema:** Um health score com mais dimensões (financeiro, ESG, capacidade de produção) é mais preciso e diferenciado — mas requer mais dados e mais tempo para entregar. Um score simples (apenas pontualidade e qualidade, do ERP) é superficial mas imediato.

**Decisão:** Lançar com score baseado em dados do ERP (Pontualidade 30%, Qualidade 25%, Volume 20%) mais score financeiro da Serasa (25%). Ignorar ESG e capacidade de produção no MVP.

**Justificativa:** 
- O usuário precisa de valor rápido para criar hábito. Um score imperfeito que chega em 48 horas vence um score perfeito que chega em 30 dias.
- Dados de ESG e capacidade de produção exigem que o fornecedor submeta informações — isso requer um segundo produto (portal do fornecedor), que não é o foco do MVP.
- O score pode ser enriquecido ao longo do tempo; a adoção não pode ser desfeita depois de perdida.

**Custo:** Score será menos preciso para fornecedores com pouco histórico de transações. Documentado como limitação conhecida.

---

### Trade-off 2: Visibilidade Tier 2 vs. Profundidade no Tier 1

**O dilema:** Visibilidade dos fornecedores dos fornecedores (Tier 2) é o futuro do mercado — mas exige que os fornecedores Tier 1 se tornem usuários do SupplyLens também, criando um problema de marketplace de dois lados.

**Decisão:** Foco total em Tier 1 no MVP e roadmap 2024. Tier 2 é v2.0 (2025) após validação de modelo de incentivo para fornecedores Tier 1 onboardarem no sistema.

**Justificativa:**
- Criar adoção bilateral (fabricante + fornecedor) duplica a complexidade do GTM
- O problema de Tier 1 já é severo o suficiente para gerar valor e receita sustentável
- Tier 2 pode ser construído sobre base de Tier 1 — não o inverso

---

### Trade-off 3: Freemium vs. Modelo Pago Desde o Início

**O dilema:** Freemium gera mais leads e reduz fricção de adoção — mas pode dilatar o ciclo de conversão e atrair clientes sem budget real.

**Decisão:** Testar via experimento (Experimento 5 no plano de experimentação). Default inicial: trial de 14 dias. Decisão definitiva baseada em dados do experimento.

**Justificativa:** Não tomar decisão definitiva antes de ter dados. O experimento reduz o custo de estar errado — se freemium funcionar melhor, adotamos; se não, mantemos trial.

---

### Trade-off 4: Qualidade do Modelo de Score vs. Cadência de Iteração

**O dilema:** Melhorar o modelo de score frequentemente pode causar flutuações que confundem o usuário ("por que o score do meu fornecedor mudou?"). Mas manter um modelo estático significa não aprender com os dados.

**Decisão:** Modelo versionado com comunicação proativa. Mudanças no modelo de score são comunicadas com antecedência de 14 dias, com changelog explicando o que mudou e por quê.

**Justificativa:** Transparência sobre o modelo é fundamental para a confiança do usuário. Um score que "magicamente" muda sem explicação cria ceticismo — o oposto do que precisamos.
