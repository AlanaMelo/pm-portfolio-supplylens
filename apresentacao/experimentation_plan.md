# SupplyLens — Plano de Experimentação A/B

---

## Experimento 1: Configuração de Alertas — Padrão vs. Guiada

**Hipótese:** Se oferecermos uma configuração de alertas pré-definida ("configuração recomendada") em vez de um formulário em branco, a taxa de conclusão do onboarding aumentará em pelo menos 15%.

| Campo | Detalhe |
|---|---|
| **Métrica Primária** | Taxa de conclusão do onboarding wizard |
| **Métrica Secundária** | Tempo médio de onboarding |
| **Variante Controle** | Formulário de configuração de alertas em branco, usuário escolhe tudo |
| **Variante Tratamento** | Configuração recomendada pré-selecionada ("Alertas para fornecedores Críticos por e-mail") com opção de personalizar |
| **Tamanho de Amostra** | 200 novos usuários por variante (α=0.05, poder=80%, efeito mínimo detectável=15%) |
| **Duração Estimada** | 6 semanas (baseado em projeção de 67 novos usuários/semana) |
| **Resultado Esperado** | Tratamento melhora conclusão de onboarding de 65% → 78% |
| **Critério de Sucesso** | Melhoria ≥ 10% na taxa de conclusão com p-value < 0.05 |
| **Decision Framework** | Se sucesso: adotar configuração guiada como padrão. Se neutro: manter formulário livre. Se negativo: investigar por que usuários querem mais controle. |

---

## Experimento 2: Dashboard — Cards de Semáforo vs. Lista Detalhada

**Hipótese:** Mostrar os 5 fornecedores em maior risco como lista detalhada (com nome, score e última mudança) na página inicial aumenta o engajamento com o perfil de fornecedor em comparação com apenas cards de contagem.

| Campo | Detalhe |
|---|---|
| **Métrica Primária** | % de usuários que visitam pelo menos 1 perfil de fornecedor na primeira sessão |
| **Métrica Secundária** | Tempo na primeira sessão; número de perfis visitados |
| **Variante Controle** | Cards de semáforo (3 cards com contagem verde/amarelo/vermelho) |
| **Variante Tratamento** | Lista dos 5 fornecedores com maior risco abaixo dos cards (nome, score, delta 7 dias) |
| **Tamanho de Amostra** | 300 por variante (efeito mínimo detectável: 8% na métrica primária) |
| **Duração Estimada** | 8 semanas |
| **Resultado Esperado** | Aumento de 45% → 60% em visitas a perfil na primeira sessão |
| **Critério de Sucesso** | Melhoria ≥ 8% na métrica primária, sem degradação em tempo de carregamento (guardrail) |

---

## Experimento 3: E-mail de Alerta — Texto Simples vs. HTML Rico

**Hipótese:** E-mails de alerta com layout HTML rico (cores de prioridade, seção de "ações sugeridas" destacada, botão de call-to-action) terão maior taxa de clique para o sistema do que e-mails em texto simples.

| Campo | Detalhe |
|---|---|
| **Métrica Primária** | Click-through rate (CTR) dos e-mails de alerta |
| **Métrica Secundária** | Taxa de alertas marcados como "em tratamento" em 24 horas |
| **Variante Controle** | E-mail texto simples com informações do alerta |
| **Variante Tratamento** | E-mail HTML com badge de prioridade colorido, seção de contexto, botão "Tratar Agora" |
| **Tamanho de Amostra** | 500 alertas por variante |
| **Duração Estimada** | 4 semanas |
| **Resultado Esperado** | CTR melhora de 28% → 42% |
| **Critério de Sucesso** | Melhoria ≥ 10% no CTR |
| **Cuidado** | Monitorar se HTML rico aumenta taxa de spam — adicionar como guardrail |

---

## Experimento 4: Relatório Semanal — Envio Quinta vs. Sexta-feira

**Hipótese:** Enviar o relatório semanal na quinta-feira de manhã (em vez de sexta) aumentará a taxa de abertura porque o usuário tem mais tempo para agir antes do fim de semana.

| Campo | Detalhe |
|---|---|
| **Métrica Primária** | Taxa de abertura do relatório semanal |
| **Métrica Secundária** | Número de ações tomadas (alertas tratados, exportações) após recebimento do relatório |
| **Variante Controle** | Relatório enviado toda sexta às 7h |
| **Variante Tratamento** | Relatório enviado toda quinta às 7h |
| **Tamanho de Amostra** | 100 contas por variante (2 meses de dados = 8 relatórios por conta) |
| **Duração Estimada** | 8 semanas |
| **Resultado Esperado** | Taxa de abertura melhora de 68% → 78% |
| **Critério de Sucesso** | Melhoria ≥ 8% na taxa de abertura |

---

## Experimento 5: Trial — 14 dias vs. Freemium (1 fornecedor grátis)

**Hipótese:** Um modelo freemium com monitoramento gratuito de 1 fornecedor (sem limite de tempo) gerará mais conversões para plano pago em 90 dias do que um trial de 14 dias.

| Campo | Detalhe |
|---|---|
| **Métrica Primária** | Taxa de conversão trial → pago em 90 dias |
| **Métrica Secundária** | CAC; LTV estimado das conversões |
| **Variante Controle** | Trial gratuito de 14 dias com acesso completo |
| **Variante Tratamento** | Freemium: 1 fornecedor crítico monitorado grátis para sempre; demais features bloqueadas |
| **Tamanho de Amostra** | 150 novos cadastros por variante (α=0.05, poder=80%, efeito mínimo detectável: 8%) |
| **Duração Estimada** | 16 semanas (para capturar a janela de 90 dias de conversão) |
| **Resultado Esperado** | Freemium converte 22% → 30% em 90 dias (hábito de uso antes da decisão) |
| **Critério de Sucesso** | Melhoria ≥ 6% na taxa de conversão. Freemium não pode aumentar CAC em > 20% |
| **Risco** | Freemium pode reduzir urgência de compra — monitorar churn nos primeiros 90 dias de freemium |
