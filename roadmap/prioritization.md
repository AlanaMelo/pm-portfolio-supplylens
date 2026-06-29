# SupplyLens — Framework de Priorização e Decisões

---

## 1. Como Chegamos nas Decisões

### Princípios de Priorização

1. **Viabilidade técnica antes de desejabilidade de feature:** Priorizamos o que é viável construir com a equipe atual antes de features ideais. Um produto que funciona imperfeitamente supera um produto perfeito que nunca é lançado.

2. **Time-to-value mínimo:** A pergunta central de toda decisão de priorização é: "Quanto tempo leva para o usuário receber seu primeiro valor?" Features que encurtam esse tempo têm prioridade natural.

3. **Dados do usuário, não opiniões internas:** Toda feature P0 deve ser justificada por achados de user research. Se não conseguimos citar uma entrevista ou dado que valide o problema, a feature vai para o backlog até que tenhamos evidência.

4. **RICE para comparações entre initiatives:** Usamos RICE como ferramenta de conversação, não como oráculo. O score facilita a discussão explicitando os trade-offs, mas a decisão final considera contexto estratégico.

### Alinhamento com OKRs

**OKR Q2 2024**
- **Objective:** Lançar MVP com qualidade suficiente para converter 15 clientes beta
- **KR1:** 15 clientes com integração ERP ativa e pelo menos 1 alerta recebido (0 → 15)
- **KR2:** Onboarding time médio < 2 horas (baseline a medir)
- **KR3:** NPS de produto ≥ 40 no beta

A priorização do Q2 (Totvs, SAP, Health Score, Alertas) deriva diretamente desses KRs — todas são condições necessárias para alcançar qualquer um deles.

---

## 2. Trade-offs Considerados

### Trade-off 1: Integração Totvs vs. SAP primeiro

**Opção A (escolhida):** Totvs e SAP em paralelo no Q2  
**Opção B:** Somente Totvs no Q2, SAP no Q3

**Por que escolhemos A:**
- 38% dos prospects mapeados usam SAP B1 — atrasar SAP significa excluir 38% do beta
- A integração SAP B1 é tecnicamente mais padronizada que Totvs, o risco de atraso é menor
- Ter as duas integrações no Q2 fortalece o pitch de vendas para o pipeline atual

**Custo da decisão:** 3 person-months adicionais no Q2, requerendo contratação de 1 engenheiro de integrações antecipada.

### Trade-off 2: Visibilidade Tier 2 vs. Alertas Externos

**Opção A (escolhida):** Alertas externos (greves, clima) no Q4 2024  
**Opção B:** Visibilidade Tier 2 no Q4, alertas externos em 2025

**Por que escolhemos A:**
- Tier 2 requer que os próprios fornecedores Tier 1 integrem seus sistemas ao SupplyLens — complexidade de adoção de produto que não controlamos
- Alertas externos podem ser implementados com APIs de terceiros (IBGE, INMET, notícias) sem dependência de adoção externa
- Tier 2 é desejo de enterprise; alertas externos resolvem problema já articulado por usuários mid-market

### Trade-off 3: App mobile nativo vs. PWA

**Opção A (escolhida):** PWA para v1.0 + notificações push; app nativo na v1.5  
**Opção B:** Lançar com app nativo iOS/Android desde o início

**Por que escolhemos A:**
- App nativo requer 4+ meses de desenvolvimento adicional, atrasaria o beta em 1 quarter
- O caso de uso mobile mais urgente (receber alertas) é plenamente atendido por push notifications via PWA
- Análise de uso no beta pode informar se app nativo é realmente necessário — não queremos investir sem dado

---

## 3. O Que Ficou de Fora e Por Quê

### Marketplace de Fornecedores Alternativos (Backlog Q1 2025)

**O que é:** Diretório integrado de fornecedores qualificados que podem ser acionados quando o fornecedor atual está em risco.

**Por que ficou de fora do roadmap 2024:**
- Requer construção de um segundo produto (marketplace) com seus próprios usuários (fornecedores se cadastrando)
- O modelo de negócio do marketplace não está definido (comissão? assinatura para fornecedores?)
- Aumentaria o escopo do MVP para além do que a equipe atual consegue entregar com qualidade
- O problema que resolve (fornecedor alternativo) é relevante, mas o usuário ainda não validou que precisaria disso dentro do SupplyLens — poderia simplesmente ligar para um fornecedor que já conhece

**Como revisitar:** Quando 20+ clientes reportarem espontaneamente que precisam encontrar fornecedores alternativos dentro do produto.

### Módulo de Contratos de Fornecedores

**Por que ficou de fora:** Já existe soluções dedicadas (Docusign, Clicksign integrado ao ERP). Criar um módulo de contratos seria recriar algo que clientes já têm e que não é o nosso diferencial.

### Integração com Transportadoras (frete)

**Por que ficou de fora:** Visibilidade de frete (onde está o caminhão?) já é resolvida por Intelipost e outros. Nosso diferencial é o risco ANTES da entrega, não durante o transporte. Entrar em frete seria diluir o posicionamento.
