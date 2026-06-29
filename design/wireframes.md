# SupplyLens — Wireframes (Descrição em Texto e ASCII)

---

## Tela 1: Dashboard Principal

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  SupplyLens                          🔔 3 alertas    Marcos R. ▾   [?]      │
├─────────────────────────────────────────────────────────────────────────────┤
│  [Dashboard] [Fornecedores] [Alertas] [Relatórios] [Configurações]          │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  Bom dia, Marcos. Você tem 3 alertas que precisam de atenção.               │
│                                                                             │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐             │
│  │  🔴  RISCO ALTO │  │  🟡  ATENÇÃO    │  │  🟢  OK         │             │
│  │                 │  │                 │  │                 │             │
│  │        2        │  │        5        │  │       28        │             │
│  │  fornecedores   │  │  fornecedores   │  │  fornecedores   │             │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘             │
│                                                                             │
│  ┌───────────────────────────────────┐  ┌───────────────────────────────┐  │
│  │  ⚠️  ALERTAS ABERTOS (3)          │  │  📦 ENTREGAS ESTA SEMANA      │  │
│  ├───────────────────────────────────┤  ├───────────────────────────────┤  │
│  │  🔴 Metalúrgica Omega             │  │  Segunda: 3 entregas ✓        │  │
│  │     Padrão de atraso detectado    │  │  Terça:   2 entregas ⚠️       │  │
│  │     Impacto: Linha B  [Tratar]    │  │  Quarta:  4 entregas ✓        │  │
│  │  ─────────────────────────────── │  │  Quinta:  1 entrega  🔴        │  │
│  │  🟡 Distribuidora Sul             │  │  Sexta:   2 entregas ✓        │  │
│  │     Score caiu 18 pts este mês    │  │                               │  │
│  │     [Ver detalhes]                │  │  OTIF da semana: 87%          │  │
│  │  ─────────────────────────────── │  └───────────────────────────────┘  │
│  │  🟡 Plásticos ABC                 │                                     │
│  │     3 pedidos sem confirmação     │  ┌───────────────────────────────┐  │
│  │     [Confirmar]                   │  │  📊 SCORE MÉDIO DA CADEIA     │  │
│  └───────────────────────────────────┘  │                               │  │
│                                         │    ████████████░░  73/100     │  │
│                                         │    ▲ +3 pts vs. mês passado   │  │
│                                         └───────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Notas de UX:**
- Cards de semáforo são clicáveis — levam para lista de fornecedores filtrada
- Alertas têm botão de ação inline (não precisa navegar para outra tela)
- Dashboard carrega dados críticos first (above the fold), dados secundários com lazy loading
- Atualização automática a cada 4 horas, com timestamp visível

---

## Tela 2: Perfil do Fornecedor

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  ← Voltar    Metalúrgica Omega Ltda.              🔴 Score: 42   [Editar]   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌──────────────────────────┐  ┌──────────────────────────────────────────┐ │
│  │  📋 DADOS CADASTRAIS      │  │  📈 HEALTH SCORE — Últimos 12 Meses      │ │
│  │                          │  │                                          │ │
│  │  CNPJ: 12.345.678/0001-9 │  │  100 │                                  │ │
│  │  Contato: João Silva     │  │   80 │  ╭─────╮                         │ │
│  │  Tel: (11) 9xxxx-xxxx    │  │   60 │  │     ╰─╮      ╭╮              │ │
│  │  E-mail: joao@omega.com  │  │   42 │──│       ╰──────╯╰──────── ●    │ │
│  │  Cidade: São Paulo/SP    │  │   20 │                                  │ │
│  │                          │  │    0 └─────────────────────────────     │ │
│  │  Criticidade: 🔴 CRÍTICO │  │      jan  fev  mar  abr  mai  jun       │ │
│  │  Categoria: Metais       │  └──────────────────────────────────────────┘ │
│  └──────────────────────────┘                                               │
│                                                                             │
│  ┌────────────────────────────────────────┐  ┌────────────────────────────┐ │
│  │  📊 DESEMPENHO POR DIMENSÃO            │  │  ⚠️  ALERTAS RECENTES      │ │
│  │                                        │  │                            │ │
│  │  Pontualidade    ████░░░░  52/100       │  │  30/mai 🔴 Padrão atraso  │ │
│  │  Qualidade       ███████░  71/100       │  │  15/mai 🟡 Score em queda │ │
│  │  Volume          ████████  80/100       │  │  02/abr 🟡 Atraso pedido  │ │
│  │  Saúde Financ.   ████░░░░  48/100       │  │                            │ │
│  │  Compliance      ██████░░  65/100       │  │  [Ver todos os alertas]    │ │
│  └────────────────────────────────────────┘  └────────────────────────────┘ │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────────┐ │
│  │  📝 NOTAS E HISTÓRICO                                       [+ Nota]    │ │
│  │  29/mai - Marcos R.: "Liguei para João, disse que problema foi resolvido│ │
│  │           mas não enviou confirmação por escrito. Monitorar de perto."  │ │
│  │  15/abr - Ana S.: "Visita à fábrica realizada. Capacidade OK."          │ │
│  └─────────────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Tela 3: Detalhe do Alerta

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  ← Alertas   🔴 ALERTA CRÍTICO — Metalúrgica Omega                         │
│              Criado: 30/mai/2024 às 14:32                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌──────────────────────────────────────────────────────────────────────┐   │
│  │  O QUE ACONTECEU?                                                    │   │
│  │                                                                      │   │
│  │  A Metalúrgica Omega apresentou 3 atrasos nas últimas 6 semanas,     │   │
│  │  resultando em queda do health score de 72 → 42 (-30 pontos).        │   │
│  │  Há um pedido de R$ 48.500 com entrega prevista para 05/jun que       │   │
│  │  ainda não foi confirmado pelo fornecedor.                           │   │
│  └──────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  ┌──────────────────────────┐  ┌───────────────────────────────────────┐   │
│  │  📦 PEDIDO EM RISCO      │  │  ⚡ IMPACTO POTENCIAL                 │   │
│  │                          │  │                                       │   │
│  │  PO #2024-1847           │  │  Linha de produção: Linha B           │   │
│  │  Item: Parafuso M12 Fl.  │  │  Início de impacto: 06/jun            │   │
│  │  Qtd: 15.000 unidades    │  │  Estoque atual: 2 dias de produção    │   │
│  │  Valor: R$ 48.500        │  │  Criticidade: ALTA                    │   │
│  │  Prazo: 05/jun/2024      │  └───────────────────────────────────────┘   │
│  └──────────────────────────┘                                               │
│                                                                             │
│  ┌──────────────────────────────────────────────────────────────────────┐   │
│  │  💡 AÇÕES SUGERIDAS                                                  │   │
│  │                                                                      │   │
│  │  1. [📞 Ligar para João Silva]  (11) 9xxxx-xxxx                      │   │
│  │  2. [🔄 Ver fornecedores alternativos]  2 homologados disponíveis    │   │
│  │  3. [📧 Comunicar planejamento de produção]                          │   │
│  └──────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  Status:  [Em tratamento ▾]    Nota: ________________________  [Salvar]     │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Tela 4: Configuração de Integrações

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  Configurações → Integrações ERP                                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌──────────────────────────────────────────────────────────────────┐       │
│  │  ✅ TOTVS PROTHEUS — Conectado                           [Editar] │       │
│  │  Última sincronização: 30/mai/2024 às 16:00                       │       │
│  │  Fornecedores importados: 347 | Pedidos em aberto: 82             │       │
│  │  [Sincronizar agora]                                              │       │
│  └──────────────────────────────────────────────────────────────────┘       │
│                                                                             │
│  ┌──────────────────────────────────────────────────────────────────┐       │
│  │  ○  SAP BUSINESS ONE                      [+ Conectar]           │       │
│  │  Conecte sua conta SAP B1 para importar dados automaticamente     │       │
│  └──────────────────────────────────────────────────────────────────┘       │
│                                                                             │
│  ┌──────────────────────────────────────────────────────────────────┐       │
│  │  ○  SERASA EXPERIAN                       [+ Conectar]           │       │
│  │  Enriqueça o health score com dados de crédito dos fornecedores   │       │
│  └──────────────────────────────────────────────────────────────────┘       │
│                                                                             │
│  FREQUÊNCIA DE SINCRONIZAÇÃO                                                │
│  ○ A cada 2 horas   ● A cada 4 horas   ○ Diária (meia-noite)               │
│                                                                             │
│  [Salvar configurações]                                                     │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Tela 5: Relatório de Exceções

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  Relatórios → Relatório de Exceções — Semana 22/2024                        │
│  Período: 27/mai – 02/jun/2024                  [📥 Exportar PDF] [📊 PPTX] │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  RESUMO EXECUTIVO                                                           │
│  ─────────────────────────────────────────────────────────────────────      │
│  Esta semana: 5 alertas gerados | 3 resolvidos | 2 em tratamento            │
│  OTIF da semana: 87% (meta: 92%) ⚠️                                         │
│  Score médio da cadeia: 73 (+3 vs. semana anterior) ✅                      │
│                                                                             │
│  ⚠️  EXCEÇÕES DA SEMANA (requer atenção)                                    │
│  ─────────────────────────────────────────────────────────────────────      │
│                                                                             │
│  Fornecedor             Problema              Impacto         Status        │
│  ─────────────────────  ─────────────────────  ──────────────  ──────────   │
│  Metalúrgica Omega      Padrão de atraso       Linha B / Alto  Em tratam.   │
│  Distribuidora Sul      Score em queda (-18)   Linha A / Méd.  Em tratam.   │
│  Plásticos ABC          3 pedidos não confirm.  Linha C / Baixo Monitorando  │
│                                                                             │
│  📦 ENTREGAS ATRASADAS ESTA SEMANA                                          │
│  ─────────────────────────────────────────────────────────────────────      │
│  PO #2024-1803  Polímeros do Sul     2 dias de atraso   Recebido 29/mai     │
│  PO #2024-1821  Conexões e Cia       1 dia de atraso    Pendente            │
│                                                                             │
│  ✅  PRÓXIMA SEMANA — ENTREGAS PREVISTAS (12 pedidos)                       │
│  Score de risco geral: BAIXO — 10 entregas no prazo, 2 com atenção          │
└─────────────────────────────────────────────────────────────────────────────┘
```
