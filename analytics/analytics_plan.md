# SupplyLens — Plano de Analytics

---

## 1. Stack de Analytics

| Ferramenta | Papel | Justificativa |
|---|---|---|
| **Segment** | CDP — coleta e roteamento de eventos | Padrão da indústria, fácil integração frontend/backend, garante consistência |
| **Amplitude** | Análise de produto — funnéis, retenção, cohorts | Melhor UX para PMs, funnéis e cohorts nativos sem SQL |
| **dbt + BigQuery** | Data warehouse e transformações | Métricas de negócio complexas que requerem joins com dados de cobrança |
| **Looker** | Dashboards executivos | Compartilhamento com stakeholders não-técnicos |
| **Hotjar** | Gravações de sessão | Diagnóstico de problemas de UX no onboarding |

---

## 2. Eventos a Trackear

### Grupo 1: Onboarding

| Evento | Propriedades | Trigger |
|---|---|---|
| `onboarding_started` | `user_id`, `plan`, `source` | Primeiro acesso após cadastro |
| `erp_type_selected` | `erp_type` (totvs/sap/senior) | Usuário seleciona tipo de ERP |
| `erp_credentials_submitted` | `erp_type`, `attempt_number` | Usuário submete credenciais |
| `erp_connection_success` | `erp_type`, `time_to_connect_seconds` | Conexão estabelecida com sucesso |
| `erp_connection_failed` | `erp_type`, `error_code`, `attempt_number` | Falha na conexão |
| `supplier_import_started` | `total_suppliers_found` | Importação iniciada |
| `supplier_import_completed` | `suppliers_imported`, `duration_seconds` | Importação finalizada |
| `supplier_classified` | `supplier_id`, `criticality`, `method` (auto/manual) | Classificação definida |
| `alert_config_saved` | `alert_types_enabled`, `channels_configured` | Configuração de alertas salva |
| `onboarding_completed` | `time_to_complete_minutes`, `suppliers_critical` | Último passo do wizard concluído |

### Grupo 2: Engajamento Principal

| Evento | Propriedades | Trigger |
|---|---|---|
| `dashboard_viewed` | `user_id`, `session_id`, `load_time_ms` | Usuário abre dashboard principal |
| `supplier_profile_viewed` | `supplier_id`, `criticality`, `current_score` | Usuário abre perfil de fornecedor |
| `alert_received` | `alert_id`, `alert_type`, `supplier_id`, `channel` | Alerta enviado ao usuário |
| `alert_opened` | `alert_id`, `time_to_open_hours` | Usuário clica no alerta |
| `alert_status_updated` | `alert_id`, `new_status`, `has_note` | Usuário muda status do alerta |
| `report_generated` | `report_type` (semanal/manual), `format` | Relatório gerado |
| `report_exported` | `format` (pdf/pptx), `report_type` | Relatório exportado/baixado |
| `supplier_note_added` | `supplier_id`, `note_length` | Nota adicionada ao fornecedor |
| `supplier_search_performed` | `query_length`, `results_count` | Busca de fornecedor realizada |
| `filter_applied` | `filter_type`, `filter_value` | Filtro aplicado na listagem |

### Grupo 3: Alertas e Risco

| Evento | Propriedades | Trigger |
|---|---|---|
| `risk_signal_detected` | `supplier_id`, `signal_type`, `severity` | Sistema detecta sinal de risco |
| `score_changed` | `supplier_id`, `old_score`, `new_score`, `delta`, `reason` | Health score muda significativamente (±10 pts) |
| `alert_rule_created` | `rule_type`, `threshold`, `channel` | Nova regra de alerta criada |
| `alert_rule_disabled` | `rule_id`, `reason` | Regra de alerta desativada |

### Grupo 4: Administração e Configuração

| Evento | Propriedades | Trigger |
|---|---|---|
| `user_invited` | `invitee_role`, `inviter_id` | Novo usuário convidado |
| `erp_sync_manual` | `erp_type`, `sync_duration_seconds` | Usuário força sincronização manual |
| `plan_upgrade_viewed` | `current_plan`, `viewed_plan` | Usuário abre tela de upgrade |
| `subscription_upgraded` | `old_plan`, `new_plan`, `mrr_delta` | Upgrade de plano realizado |

---

## 3. Funil de Conversão Instrumentado

```
[1] Trial iniciado          → event: trial_started
         ↓ (meta: 80%)
[2] ERP conectado           → event: erp_connection_success
         ↓ (meta: 75%)
[3] Onboarding completo     → event: onboarding_completed
         ↓ (meta: 60%)
[4] Primeiro alerta recebido → event: alert_received (first)
         ↓ (meta: 55%)
[5] Alerta aberto/tratado   → event: alert_status_updated (first)
         ↓ (meta: 40%)
[6] Segundo login (D+3)     → session created, D+3
         ↓ (meta: 30%)
[7] Conversão para pago     → event: subscription_activated
```

**Taxas de conversão benchmark (meta para 12M):**
- Trial → ERP conectado: 80%
- ERP conectado → Onboarding completo: 92%
- Onboarding completo → Primeiro alerta: 78%
- Primeiro alerta → Alerta tratado: 85%
- D+3 return → Conversão paga: 55%
- **Trial → Pago (end-to-end):** ~28%

---

## 4. Data Model Simplificado

```sql
-- Contas
accounts (id, name, erp_type, plan, created_at, mrr)

-- Usuários
users (id, account_id, role, created_at, last_seen_at)

-- Fornecedores
suppliers (id, account_id, erp_supplier_id, name, criticality, current_score, created_at)

-- Histórico de Score
supplier_score_history (id, supplier_id, score, calculated_at, breakdown_json)

-- Alertas
alerts (id, account_id, supplier_id, type, severity, status, created_at, resolved_at, channel)

-- Eventos de Analytics (via Segment → BigQuery)
events (anonymous_id, user_id, event_name, properties_json, received_at)
```
