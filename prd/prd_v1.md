# PRD — SupplyLens v1.0

**Documento:** Product Requirements Document  
**Versão:** 1.2  
**Status:** Aprovado para desenvolvimento  
**Data de criação:** 15/04/2024  
**Última atualização:** 02/05/2024  
**Autor:** Time de Produto  
**Aprovadores:** CEO, CTO, Head de Vendas  

---

## Executive Summary

SupplyLens é uma plataforma SaaS de visibilidade de cadeia de suprimentos que entrega alertas de risco proativos e relatórios automáticos para Supply Chain Managers de fabricantes de médio porte. O MVP (v1.0) foca em três capacidades: integração com ERP, health score de fornecedores, e alertas configuráveis. O objetivo é que o usuário receba seu primeiro alerta útil em menos de 72 horas após o onboarding.

---

## 1. Problem Statement

Gerentes de supply chain em fabricantes de médio porte não conseguem agir preventivamente em riscos de fornecedores porque as informações críticas estão fragmentadas entre ERP, e-mail e planilhas, chegam com atraso, e não são traduzidas em alertas acionáveis — resultando em rupturas evitáveis, custos de emergência e desgaste profissional.

---

## 2. Goals & Non-Goals

### Goals (v1.0)
- Entregar visibilidade de fornecedores críticos em um único painel
- Gerar alertas proativos baseados em sinais de risco identificados
- Integrar com Totvs Protheus e SAP Business One sem projeto de TI
- Gerar relatório semanal automatizado substituindo consolidação manual
- Tempo de onboarding: usuário autônomo em < 2 horas

### Non-Goals (v1.0 — próximas versões)
- ❌ Gestão de pedidos de compra (não é módulo de procurement)
- ❌ Visibilidade Tier 2 e Tier 3 (roadmap v2.0)
- ❌ Integração com marketplace de fornecedores alternativos (roadmap v2.5)
- ❌ Módulo de contratos e homologação (roadmap v2.0)
- ❌ App mobile completo (v1.0 entrega apenas notificações push; app completo é v1.5)

---

## 3. Jobs To Be Done

**JTBD-01:** Quando recebo um sinal de problema em fornecedor crítico, quero ser alertado automaticamente com contexto e opções de ação, para não depender de ligações e e-mails manuais de acompanhamento.

**JTBD-02:** Quando preciso preparar o relatório semanal de supply chain para a diretoria, quero que o sistema gere automaticamente com os desvios e métricas relevantes, para não gastar 3 horas toda sexta-feira compilando dados.

**JTBD-03:** Quando analiso o risco de continuar comprando de um fornecedor específico, quero ver o histórico de desempenho consolidado (prazo, qualidade, volume, saúde financeira), para tomar decisões baseadas em dados durante renegociações.

**JTBD-04:** Quando preciso justificar para o CFO o investimento na plataforma, quero ter um dashboard de impacto mostrando alertas gerados, rupturas evitadas e custo de emergência economizado, para comprovar o ROI de forma concreta.

**JTBD-05:** Quando começo a usar o sistema, quero conectar meu ERP e ter meus fornecedores importados automaticamente sem precisar de ajuda de TI, para não ter que esperar semanas para começar a usar.

---

## 4. User Stories com Critérios de Aceitação

### Épico 1: Onboarding e Configuração

**US-001 — Conexão com ERP**  
*Como Supply Chain Manager, quero conectar meu ERP Totvs/SAP em menos de 2 horas, para começar a usar o sistema sem depender de TI.*

Critérios de Aceitação:
- [ ] Usuário acessa área de integrações e vê lista de ERPs suportados
- [ ] Para Totvs: usuário insere URL da API, usuário e senha — sistema testa conexão e confirma em < 30 segundos
- [ ] Para SAP B1: usuário insere credenciais do Service Layer — mesmo fluxo
- [ ] Sistema importa lista de fornecedores do ERP automaticamente após conexão
- [ ] Usuário vê progresso da importação com contador (ex: "Importando 347 de 420 fornecedores...")
- [ ] Em caso de erro de credencial, sistema mostra mensagem clara com link para documentação de ajuda
- [ ] Importação completa não deve levar mais de 15 minutos para até 1.000 fornecedores

**US-002 — Classificação de Criticidade**  
*Como Supply Chain Manager, quero classificar meus fornecedores por nível de criticidade (Crítico/Importante/Padrão), para que o sistema priorize alertas dos mais importantes.*

Critérios de Aceitação:
- [ ] Após importação, sistema sugere classificação automática baseada em volume de pedidos (top 20% = Crítico)
- [ ] Usuário pode editar a classificação de qualquer fornecedor individualmente
- [ ] Usuário pode selecionar múltiplos fornecedores e alterar classificação em lote
- [ ] Mudanças de classificação são salvas imediatamente (sem botão "Salvar")
- [ ] Sistema exibe resumo: "X fornecedores Críticos, Y Importantes, Z Padrão"

**US-003 — Configuração de Alertas**  
*Como Supply Chain Manager, quero configurar quais tipos de alertas receber e por qual canal, para não receber notificações irrelevantes.*

Critérios de Aceitação:
- [ ] Usuário vê lista de tipos de alerta disponíveis: atraso de entrega, queda de qualidade, risco financeiro, evento externo
- [ ] Para cada tipo, usuário define: threshold de ativação, canais (e-mail, WhatsApp, Slack), urgência (imediato/diário/semanal)
- [ ] Usuário pode criar regras personalizadas: "Se fornecedor Crítico tiver 2+ atrasos no mês, alerta imediato"
- [ ] Sistema envia alerta de teste após salvar configuração
- [ ] Usuário pode desativar/ativar alertas individualmente sem perder a configuração

### Épico 2: Dashboard e Visibilidade

**US-004 — Dashboard Principal**  
*Como Supply Chain Manager, quero ver em uma única tela o status geral da minha cadeia de suprimentos, para ter um ponto de partida para meu dia de trabalho.*

Critérios de Aceitação:
- [ ] Dashboard carrega em < 3 segundos
- [ ] Exibe: número de fornecedores críticos com risco elevado (vermelho), médio (amarelo), baixo (verde)
- [ ] Exibe: alertas abertos não resolvidos com indicador de urgência
- [ ] Exibe: entregas previstas para os próximos 7 dias com status (no prazo, em risco, atrasada)
- [ ] Exibe: top 5 fornecedores com maior score de risco atual
- [ ] Dados são atualizados a cada 4 horas via sincronização com ERP
- [ ] Usuário pode clicar em qualquer card para ver detalhes

**US-005 — Perfil do Fornecedor**  
*Como Comprador Sênior, quero ver um perfil completo de cada fornecedor com histórico de desempenho, para ter contexto nas minhas interações e negociações.*

Critérios de Aceitação:
- [ ] Perfil exibe: dados cadastrais (CNPJ, endereço, contatos), health score atual e histórico (gráfico 12 meses)
- [ ] Exibe: histórico de pedidos (últimos 24 meses) com % on-time, % quality pass, volume
- [ ] Exibe: alertas históricos com status (resolvido/aberto)
- [ ] Exibe: indicadores financeiros disponíveis (score de crédito, se integrado com Serasa)
- [ ] Exibe: documentos de compliance (certidões, certificações) com data de vencimento
- [ ] Usuário pode adicionar notas manuais (registro de ligações, visitas, compromissos)
- [ ] Exportação do perfil em PDF disponível para uso em reuniões

**US-006 — Health Score**  
*Como Supply Chain Manager, quero que cada fornecedor tenha um health score calculado automaticamente, para identificar rapidamente quem está em risco sem analisar cada um individualmente.*

Critérios de Aceitação:
- [ ] Score de 0–100, representado visualmente como semáforo (verde 70+, amarelo 40–69, vermelho 0–39)
- [ ] Score é composto por dimensões com pesos configuráveis: Pontualidade de entrega (30%), Qualidade (25%), Consistência de volume (20%), Saúde financeira (15%), Compliance (10%)
- [ ] Cada dimensão tem sua própria nota visível ao usuário
- [ ] Usuário pode ver explicação de por que o score está no nível atual ("Score caiu de 78 para 61 porque houve 2 atrasos nas últimas 4 semanas")
- [ ] Score é recalculado diariamente
- [ ] Usuário pode ver histórico de score dos últimos 12 meses

### Épico 3: Alertas

**US-007 — Alerta de Atraso de Entrega**  
*Como Supply Chain Manager, quero receber um alerta quando um pedido crítico estiver em risco de atraso, para poder agir com antecedência.*

Critérios de Aceitação:
- [ ] Alerta é gerado quando: pedido de fornecedor Crítico está a 5 dias úteis do prazo e fornecedor não confirmou; OU fornecedor tem padrão de atraso no histórico (> 30% de pedidos atrasados nos últimos 60 dias)
- [ ] Alerta contém: nome do fornecedor, número do pedido, item, quantidade, data prevista original, novo prazo estimado (quando disponível), impacto na produção calculado
- [ ] Alerta inclui sugestões de ação: "Ligar para [contato do fornecedor]", "Verificar fornecedores alternativos", "Comunicar planejamento de produção"
- [ ] Usuário pode marcar alerta como "Em tratamento" ou "Resolvido" com nota
- [ ] Alertas resolvidos ficam no histórico com tempo de resolução registrado

**US-008 — Relatório Semanal Automático**  
*Como Supply Chain Manager, quero receber toda sexta-feira um relatório consolidado do status da cadeia de suprimentos, para não precisar compilar manualmente.*

Critérios de Aceitação:
- [ ] Relatório é enviado por e-mail toda sexta às 7h (horário configurável)
- [ ] Relatório contém: resumo executivo (1 parágrafo), alertas da semana (abertos, resolvidos), fornecedores com score em queda, entregas da próxima semana, métricas de desempenho (OTIF da semana)
- [ ] Usuário pode configurar destinatários adicionais (ex: diretoria, time de produção)
- [ ] Relatório tem versão HTML (e-mail) e PDF anexo
- [ ] Usuário pode configurar frequência: diária, semanal, ou quinzenal
- [ ] Relatório pode ser gerado on-demand clicando em "Gerar relatório agora"

### Épico 4: Relatórios e Exportações

**US-009 — Exportação para Reunião de S&OP**  
*Como Supply Chain Manager, quero exportar um relatório formatado para uso na reunião de S&OP, para não precisar montar apresentação manualmente.*

Critérios de Aceitação:
- [ ] Exportação disponível em formato PPTX (PowerPoint) e PDF
- [ ] Template configurável com logo da empresa
- [ ] Conteúdo: sumário de riscos, top 10 fornecedores críticos, alertas abertos, entregas da próxima quinzena, KPIs do período
- [ ] Geração em < 60 segundos
- [ ] Dados são do momento da exportação (timestamp visível no relatório)

---

## 5. Functional Requirements

| ID | Requisito | Prioridade |
|---|---|---|
| FR-01 | Integração via API REST com Totvs Protheus v12+ | P0 |
| FR-02 | Integração via API REST com SAP Business One 10+ | P0 |
| FR-03 | Importação automática de fornecedores e pedidos do ERP | P0 |
| FR-04 | Cálculo de health score com modelo configurável | P0 |
| FR-05 | Engine de alertas com regras configuráveis | P0 |
| FR-06 | Notificações por e-mail | P0 |
| FR-07 | Dashboard com visão consolidada | P0 |
| FR-08 | Perfil de fornecedor com histórico | P0 |
| FR-09 | Relatório semanal automático | P1 |
| FR-10 | Notificações por WhatsApp Business API | P1 |
| FR-11 | Integração com dados de crédito (Serasa) | P1 |
| FR-12 | Exportação de relatórios em PDF e PPTX | P1 |
| FR-13 | Integração com Senior Sistemas | P2 |
| FR-14 | Alertas de eventos externos (greves, desastres) | P2 |
| FR-15 | App mobile com notificações push | P2 |

---

## 6. Non-Functional Requirements

| Categoria | Requisito | Meta |
|---|---|---|
| **Performance** | Carregamento do dashboard | < 3 segundos |
| **Performance** | Geração de relatório | < 60 segundos |
| **Disponibilidade** | Uptime | 99,5% (máx. 3,6h downtime/mês) |
| **Segurança** | Autenticação | SSO via SAML 2.0 + MFA opcional |
| **Segurança** | Dados em repouso | Criptografia AES-256 |
| **Segurança** | Dados em trânsito | TLS 1.3 |
| **Compliance** | LGPD | Consentimento explícito, direito ao esquecimento, DPO designado |
| **Escalabilidade** | Fornecedores por cliente | Suportar até 2.000 fornecedores sem degradação |
| **Suporte** | SLA de suporte | < 4h para P1, < 24h para P2 |

---

## 7. Wireframes (Descritos em Texto)

Ver arquivo detalhado em [`design/wireframes.md`](../design/wireframes.md).

---

## 8. Fluxo do Usuário Principal

**Fluxo: Primeiro uso até primeiro alerta recebido**

1. Usuário acessa supplylens.com.br e inicia trial gratuito
2. Cadastro com e-mail corporativo (verificação de domínio)
3. Onboarding wizard: "Conecte seu ERP" — seleciona Totvs ou SAP
4. Insere credenciais de API — sistema testa conexão em tempo real
5. Importação de fornecedores inicia automaticamente (progress bar)
6. Sistema sugere classificação por criticidade baseada em volume
7. Usuário ajusta classificação dos 10-20 fornecedores mais críticos
8. Wizard de alertas: sistema sugere configuração padrão, usuário pode customizar
9. Configuração de canal de notificação (e-mail já pré-preenchido)
10. Tela de confirmação: "Tudo pronto! Seu primeiro relatório chegará amanhã de manhã."
11. Sistema começa a monitorar — primeiros alertas podem aparecer em horas
12. Usuário recebe primeiro alerta por e-mail com contexto e link para ação no sistema

---

## 9. Dependências Técnicas

| Dependência | Tipo | Risco | Mitigação |
|---|---|---|---|
| Totvs REST API | Integração externa | Médio — versionamento inconsistente entre clientes | Manter compatibilidade com v11 e v12; testes automatizados por versão |
| SAP Business One Service Layer | Integração externa | Baixo — API estável e bem documentada | — |
| Serasa API de crédito | Integração externa | Baixo | Contrato de dados assinado; fallback sem dados de crédito |
| WhatsApp Business API (via 360dialog) | Integração externa | Médio — aprovação de template pode demorar | Template pré-aprovado antes do lançamento |
| AWS SQS para filas de eventos | Infraestrutura | Baixo | SLA da AWS |

---

## 10. Open Questions

| # | Questão | Owner | Prazo para Resolução |
|---|---|---|---|
| OQ-01 | Como tratar fornecedores com CNPJ duplicado no ERP do cliente? | Eng | 10/05/2024 |
| OQ-02 | Qual o limite de usuários por conta no plano Professional? | Produto/Vendas | 15/05/2024 |
| OQ-03 | Integração com Serasa requer contrato por cliente ou pode ser pooled? | Jurídico | 20/05/2024 |
| OQ-04 | Como lidar com ERPs com API desabilitada por política de TI do cliente? | Eng/CS | Investigar durante beta |
| OQ-05 | Dashboard mobile via PWA é suficiente para v1.0 ou precisamos de app nativo? | Produto | 30/05/2024 |
