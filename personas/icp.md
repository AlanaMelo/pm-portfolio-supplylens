# SupplyLens — Ideal Customer Profile (ICP)

**Versão:** 1.0 | **Data:** Março 2024

---

## 1. Definição do ICP

O ICP do SupplyLens é uma empresa fabricante de médio porte que:
- Sofre de falta de visibilidade sobre fornecedores críticos
- Já teve pelo menos uma ruptura de suprimento nos últimos 12 meses
- Usa ERP moderno com API disponível
- Tem um campeão interno (Supply Chain Manager) com orçamento de influência

---

## 2. Firmographics

| Critério | ICP Ideal | ICP Aceitável | Fora do ICP |
|---|---|---|---|
| **Receita Anual** | R$ 50M – R$ 300M | R$ 30M – R$ 500M | < R$ 15M ou > R$ 800M |
| **Número de Funcionários** | 150 – 1.200 | 80 – 2.000 | < 50 ou > 5.000 |
| **Segmento Industrial** | Autopeças, alimentos, embalagens, farmacêutico, móveis | Têxtil, plásticos, eletrônicos | Varejo puro, serviços, construção civil |
| **Número de Fornecedores Ativos** | 100 – 600 | 50 – 1.000 | < 30 (risco muito baixo) |
| **Fornecedores Críticos (Tier 1)** | 15 – 80 | 10 – 120 | < 5 |
| **Localização** | SP, MG, RS, SC, PR | RJ, GO, CE, PE | Regiões sem manufatura significativa |
| **Estrutura** | Empresa familiar profissionalizada ou subsidiária nacional de grupo | Empresa familiar em transição | Conglomerado com departamento central de supply chain |

---

## 3. Technographics

| Critério | Ideal | Aceitável | Barreira |
|---|---|---|---|
| **ERP** | Totvs Protheus 12+, SAP Business One 10+, Senior Sistemas 5.8+ | Microsiga, SAP ECC com módulo MM | Sistemas sem API (ERP antigo, sistemas proprietários) |
| **Maturidade Digital** | Usa Office 365, algumas ferramentas SaaS (CRM, BI básico) | Usa Google Workspace ou Office local | Apenas sistemas legados on-premise |
| **Conectividade** | Internet estável na fábrica, uso de cloud | Internet básica | Restrições severas de TI que bloqueiam SaaS |
| **Dados de Fornecedores** | Cadastro de fornecedores no ERP com histórico de pedidos | Cadastro básico | Sem histórico digital de transações |
| **Ferramentas Atuais de SC** | Planilhas + e-mail (nosso sweet spot) | Planilhas + alguma ferramenta básica | Já usa plataforma de supply chain completa |

---

## 4. Behavioral Signals (Sinais de Propensão à Compra)

### Sinais Fortes (Alta intenção)
- ✅ Empresa teve parada de linha documentada nos últimos 6 meses
- ✅ CFO mencionou "surpresas de custo operacional" como problema em entrevista/relatório anual
- ✅ Empresa está adequando-se a requisitos ESG de clientes ou regulatórios
- ✅ Supply Chain Manager recém-contratado vindo de empresa com ferramentas mais sofisticadas
- ✅ Empresa está buscando certificação ISO 28000 (segurança de supply chain) ou ISO 9001 renovação

### Sinais Médios (Interesse potencial)
- 🔵 Empresa cresceu acima de 30% no último ano (mais fornecedores, mais complexidade)
- 🔵 Novo cliente grande exigindo relatórios de conformidade de supply chain
- 🔵 Empresa anunciou expansão de fábrica ou nova linha de produção
- 🔵 Gerente de supply chain ou compras participou de evento do setor (Logística Total, Movimat)

### Sinais Fracos (Awareness)
- 🟡 Empresa publicou conteúdo sobre desafios de supply chain no LinkedIn
- 🟡 Aumento de quadro de analistas de compras (escala sem ferramenta adequada)

---

## 5. Negative ICP (Quem Não Comprar)

| Critério | Razão para Exclusão |
|---|---|
| Distribuidoras e atacadistas | Modelo de supply chain diferente — foco em giro de estoque, não em fornecedores de produção |
| Prestadores de serviço (sem manufatura) | Não têm fornecedores de insumos críticos com o perfil de risco que resolvemos |
| Startups com < 2 anos | Sem histórico de dados suficiente para o modelo funcionar; ciclo de vendas muito longo para o CAC |
| Empresas com ERP antigo não suportado | Custo de integração > valor gerado; cliente ficará frustrado desde o onboarding |
| Grandes corporações (> 5.000 func.) | Já têm departamento de TI central e processos estabelecidos; vendem para RFP; ciclo de 12+ meses |
| Empresas em processo de falência/recuperação judicial | Risco de inadimplência, budget congelado, foco em survival não em ferramentas novas |

---

## 6. Modelo de Scoring de ICP

Para qualificar leads, usamos o seguinte modelo de pontuação (máximo 100 pontos):

| Critério | Peso | Como Pontuar |
|---|---|---|
| Receita (R$ 50M–300M) | 20 pts | 20 se no range ideal, 10 se aceitável, 0 se fora |
| ERP compatível e atualizado | 20 pts | 20 se Totvs/SAP B1/Senior modernos, 10 se aceitável, 0 se barreira |
| Ruptura documentada recente | 15 pts | 15 se nos últimos 6 meses, 8 se no último ano, 0 se sem histórico |
| Número de fornecedores críticos (15+) | 15 pts | 15 se 15+, 8 se 8–14, 0 se < 8 |
| Segmento alvo (autopeças, alimentos, farm.) | 10 pts | 10 se segmento ideal, 5 se aceitável, 0 se fora |
| Champion identificado (SC Manager) | 10 pts | 10 se identificado e engajado, 5 se existe mas não engajado |
| Sinal comportamental forte | 10 pts | 10 se 2+ sinais fortes, 5 se 1 sinal forte ou 2+ médios |

**Qualificação:**
- 75–100 pts: **Hot Lead** — prioridade máxima para vendas
- 50–74 pts: **Warm Lead** — nurturing ativo, demo agendada
- 25–49 pts: **Cold Lead** — marketing-led nurturing
- < 25 pts: **Disqualified** — não investir ciclo de vendas
