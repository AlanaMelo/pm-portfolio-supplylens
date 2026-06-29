# SupplyLens — Backlog de User Stories

**Versão:** 1.4 | **Total de histórias:** 28 | **Última atualização:** Maio 2024

---

## Épico 1: Integração e Onboarding

| ID | Título | História | Critérios de Aceitação | Story Points | Prioridade |
|---|---|---|---|---|---|
| US-001 | Conectar ERP Totvs | Como Supply Chain Manager, quero conectar meu ERP Totvs inserindo apenas URL e credenciais, para que não precise envolver a equipe de TI. | 1) Formulário com campos URL, usuário, senha. 2) Botão "Testar conexão" retorna resultado em < 30s. 3) Sucesso: feedback visual verde + início de importação automática. 4) Erro: mensagem clara com causa e link para docs. | 8 | P0 |
| US-002 | Conectar ERP SAP B1 | Como Supply Chain Manager, quero conectar SAP Business One via Service Layer, para usar o SupplyLens com meu ERP atual. | 1) Mesmo fluxo do Totvs. 2) Suporta SAP B1 versão 10+. 3) Importa fornecedores, pedidos, notas fiscais de entrada. | 8 | P0 |
| US-003 | Importar fornecedores do ERP | Como Supply Chain Manager, quero que meus fornecedores sejam importados automaticamente do ERP, para não precisar cadastrá-los manualmente. | 1) Importação inicia automaticamente após conexão. 2) Progress bar com contador. 3) Duplicatas identificadas e marcadas para revisão. 4) Máximo 15 minutos para 1.000 fornecedores. 5) E-mail de confirmação ao final com resumo. | 5 | P0 |
| US-004 | Classificar fornecedores por criticidade | Como Supply Chain Manager, quero classificar fornecedores como Crítico/Importante/Padrão, para que o sistema priorize alertas dos mais relevantes. | 1) Classificação sugerida automaticamente (top 20% por volume = Crítico). 2) Edição individual e em lote. 3) Salvamento automático. 4) Resumo de distribuição visível. | 3 | P0 |
| US-005 | Wizard de configuração de alertas | Como usuário novo, quero ser guiado na configuração dos alertas no primeiro acesso, para que o sistema comece a funcionar sem precisar ler documentação. | 1) Wizard de 4 passos após importação. 2) Configuração padrão recomendada pré-selecionada. 3) Usuário pode aceitar padrão ou personalizar. 4) Alerta de teste enviado ao finalizar. | 5 | P0 |

---

## Épico 2: Dashboard e Visualização

| ID | Título | História | Critérios de Aceitação | Story Points | Prioridade |
|---|---|---|---|---|---|
| US-006 | Dashboard principal com semáforo | Como Supply Chain Manager, quero ver de um relance quantos fornecedores estão em risco, para saber onde focar minha atenção ao abrir o sistema. | 1) Cards com contagem por nível (vermelho/amarelo/verde). 2) Clicável para lista filtrada. 3) Carregamento < 3 segundos. 4) Atualização automática a cada 4 horas. | 5 | P0 |
| US-007 | Lista de fornecedores com score | Como Supply Chain Manager, quero ver todos meus fornecedores com seu health score atual, para poder verificar quem está em risco sem abrir cada perfil. | 1) Tabela com: nome, criticidade, score, última alteração, alertas abertos. 2) Ordenação por qualquer coluna. 3) Filtro por criticidade, score, segmento. 4) Busca por nome ou CNPJ. | 5 | P0 |
| US-008 | Perfil completo do fornecedor | Como Comprador Sênior, quero ver um perfil detalhado de cada fornecedor com histórico e score, para ter contexto nas negociações e decisões. | 1) Dados cadastrais, contatos, categoria. 2) Score atual com histórico 12 meses (gráfico). 3) Pontuação por dimensão com explicação textual. 4) Histórico de pedidos (prazo, qualidade, volume). 5) Alertas recentes. | 8 | P0 |
| US-009 | Adicionar notas ao fornecedor | Como Supply Chain Manager, quero registrar notas sobre conversas e visitas a fornecedores, para ter histórico contextual além dos dados do ERP. | 1) Campo de texto livre no perfil do fornecedor. 2) Timestamp e autor automáticos. 3) Nota visível na lista de atividades recentes. 4) Máximo 2.000 caracteres por nota. | 2 | P1 |
| US-010 | Visualizar entregas da semana | Como Supply Chain Manager, quero ver um calendário de entregas previstas com indicador de risco, para antecipar problemas da semana. | 1) Visualização por dia (próximos 7 dias). 2) Cada entrega com: fornecedor, pedido, item, status de risco. 3) Código de cores: verde (no prazo), amarelo (em risco), vermelho (atrasado). | 5 | P1 |

---

## Épico 3: Alertas e Notificações

| ID | Título | História | Critérios de Aceitação | Story Points | Prioridade |
|---|---|---|---|---|---|
| US-011 | Receber alerta de padrão de atraso | Como Supply Chain Manager, quero ser alertado automaticamente quando um fornecedor apresenta padrão de atraso, para agir antes da ruptura. | 1) Alerta gerado após 2+ atrasos em 45 dias para fornecedor Crítico. 2) Conteúdo: nome do fornecedor, padrão detectado, pedidos em risco, impacto potencial. 3) Entregue por e-mail em < 5 minutos após detecção. 4) Link direto para perfil do fornecedor. | 8 | P0 |
| US-012 | Receber alerta de score em queda | Como Supply Chain Manager, quero ser alertado quando o score de um fornecedor crítico cai significativamente, para investigar a causa antes que vire problema. | 1) Alerta para queda ≥ 15 pontos em 30 dias para fornecedor Crítico. 2) Conteúdo: score anterior vs. atual, dimensão que causou a queda, trend histórico. | 5 | P0 |
| US-013 | Marcar alerta como tratado | Como Supply Chain Manager, quero registrar que estou tratando um alerta e adicionar nota sobre a ação tomada, para ter rastreabilidade das respostas. | 1) Dropdown de status: Aberto / Em tratamento / Resolvido / Falso positivo. 2) Campo de nota ao mudar status. 3) Status e nota visíveis no histórico do alerta. 4) Timestamp de cada mudança de status registrado. | 3 | P0 |
| US-014 | Configurar canais de notificação | Como Supply Chain Manager, quero escolher receber alertas por e-mail e/ou WhatsApp, para que as notificações cheguem no canal que eu uso mais. | 1) Opções: e-mail (padrão, sempre ativo) e WhatsApp Business. 2) Configuração de WhatsApp: inserir número, receber mensagem de verificação, confirmar. 3) Configuração por tipo de alerta e por nível de urgência. | 5 | P1 |
| US-015 | Receber resumo diário de alertas | Como Supply Chain Manager, quero receber todo dia de manhã um resumo dos alertas abertos e das entregas do dia, para começar o dia com visibilidade. | 1) E-mail às 7h30 (configurável). 2) Conteúdo: alertas abertos por prioridade, entregas do dia com status, score médio vs. ontem. 3) Pode ser desativado nas configurações. | 3 | P1 |

---

## Épico 4: Relatórios

| ID | Título | História | Critérios de Aceitação | Story Points | Prioridade |
|---|---|---|---|---|---|
| US-016 | Relatório semanal automático | Como Supply Chain Manager, quero receber todo sexta-feira um relatório consolidado da semana, para não precisar compilar manualmente para o S&OP. | 1) Enviado toda sexta às 7h (configurável). 2) Conteúdo: resumo executivo, alertas da semana, OTIF do período, top 5 fornecedores em risco. 3) Formato HTML no e-mail + PDF em anexo. 4) Destinatários adicionais configuráveis. | 8 | P0 |
| US-017 | Exportar relatório em PDF | Como Supply Chain Manager, quero exportar o relatório da semana em PDF, para enviar ou imprimir para reunião. | 1) Botão "Exportar PDF" disponível em todos os relatórios. 2) PDF gerado em < 60 segundos. 3) Layout profissional com logo da empresa e data/hora. 4) Download automático. | 3 | P1 |
| US-018 | Exportar relatório em PowerPoint | Como Supply Chain Manager, quero exportar um relatório formatado em PPTX, para usar diretamente na reunião de S&OP sem montar apresentação. | 1) Template com 8-12 slides cobrindo: resumo, riscos, entregas, KPIs, próximas semanas. 2) Gerado em < 90 segundos. 3) Logotipo da empresa no template (configurável). | 5 | P1 |
| US-019 | Dashboard de ROI para CFO | Como Supply Chain Manager, quero uma tela de impacto mostrando alertas gerados e economia estimada, para apresentar o valor do produto à diretoria. | 1) Métricas: alertas gerados, alertas tratados, estimativa de rupturas evitadas, estimativa de economia (baseada em custo médio configurável pelo usuário). 2) Período selecionável (30/90/180 dias). 3) Exportável em PDF. | 8 | P1 |

---

## Épico 5: Administração e Segurança

| ID | Título | História | Critérios de Aceitação | Story Points | Prioridade |
|---|---|---|---|---|---|
| US-020 | Convidar novos usuários | Como administrador da conta, quero convidar colegas para usar o SupplyLens, para que o time todo tenha acesso às informações. | 1) Formulário de convite com e-mail e papel (Admin/Editor/Viewer). 2) E-mail de convite enviado em < 2 minutos. 3) Convite expira em 7 dias. 4) Admin pode revogar convites pendentes. | 3 | P1 |
| US-021 | Controle de permissões por papel | Como administrador, quero definir o que cada usuário pode ver e fazer, para garantir que usuários externos (como auditores) só vejam o que é adequado. | 1) Papéis: Admin (tudo), Editor (pode tratar alertas, adicionar notas), Viewer (somente leitura). 2) Mudança de papel em tempo real (sem necessidade de relogin). | 5 | P1 |
| US-022 | Autenticação por SSO | Como administrador de TI, quero que os usuários façam login com as credenciais corporativas (Azure AD / Google Workspace), para não precisar gerenciar senhas separadas. | 1) Suporte a SAML 2.0 para Azure AD e Google Workspace. 2) Provisionamento automático de usuários via SCIM (opcional). 3) Documentação de configuração clara para admin de TI. | 8 | P2 |
| US-023 | Histórico de auditoria | Como administrador, quero ver um log de todas as ações realizadas na plataforma, para ter rastreabilidade e conformidade. | 1) Log de: logins, alertas tratados, notas adicionadas, configurações alteradas. 2) Filtrável por usuário, data, tipo de ação. 3) Exportável em CSV. 4) Retido por 12 meses. | 5 | P2 |

---

## Épico 6: Integrações Avançadas

| ID | Título | História | Critérios de Aceitação | Story Points | Prioridade |
|---|---|---|---|---|---|
| US-024 | Integração com Serasa Experian | Como Supply Chain Manager, quero que o score dos fornecedores inclua dados de saúde financeira da Serasa, para identificar risco financeiro antes de uma ruptura. | 1) Score financeiro integrado à dimensão "Saúde Financeira" do health score. 2) Atualização semanal. 3) Indicação clara de que dado vem da Serasa. 4) Usuário pode ver o dado bruto além do score. | 8 | P1 |
| US-025 | Alertas de eventos externos | Como Supply Chain Manager, quero ser alertado sobre eventos externos que podem afetar fornecedores (greves, enchentes, acidentes), para avaliar impacto antes que chegue em mim. | 1) Monitoramento de feeds de notícias e dados do IBGE/INMET. 2) Alerta quando evento é detectado na região de um fornecedor Crítico ou Importante. 3) Alerta contém: descrição do evento, fornecedores potencialmente afetados, sugestão de ação. | 13 | P2 |
| US-026 | Integração com Slack | Como Supply Chain Manager, quero receber alertas no Slack, para que as notificações apareçam onde meu time já trabalha. | 1) Webhook Slack configurável. 2) Alerta formatado com emojis de prioridade e link clicável para o sistema. 3) Usuário escolhe em qual canal receber. | 3 | P2 |
| US-027 | API para clientes enterprise | Como integrador técnico de um cliente enterprise, quero acessar dados do SupplyLens via API REST, para integrar com outros sistemas internos. | 1) API REST documentada no padrão OpenAPI 3.0. 2) Autenticação via API key. 3) Endpoints: listar fornecedores, obter score, obter alertas. 4) Rate limit: 1.000 req/hora. 5) Sandbox disponível. | 13 | P2 |
| US-028 | Integração Senior Sistemas | Como Supply Chain Manager usuário do Senior, quero conectar meu ERP Senior ao SupplyLens, para não ficar fora da plataforma por causa do meu sistema. | 1) Mesmo fluxo das integrações Totvs e SAP. 2) Suporte Senior Sistemas versão 5.8+. 3) Importa: fornecedores, pedidos, recebimentos. | 8 | P2 |
