# SupplyLens — Jornada do Usuário: Supply Chain Manager

**Persona:** Marcos Ribeiro — Gerente de Cadeia de Suprimentos  
**Cenário:** Segunda-feira de manhã, semana típica de trabalho

---

## Jornada ANTES do SupplyLens (Estado Atual)

### Fase 1: Início da Semana — Inventário Manual de Riscos

| | |
|---|---|
| **Ação** | Marcos abre seu computador e acessa o Totvs. Exporta relatório de pedidos de compra em aberto para Excel. Filtra pedidos com entrega nos próximos 15 dias. |
| **Pensamento** | "Quantos pedidos críticos tenho esta semana? Preciso saber o que pode dar errado antes que dê." |
| **Emoção** | 😐 Neutro mas já um pouco ansioso com o volume de informação |
| **Ponto de Dor** | A exportação do ERP demora 8 minutos e o formato muda sem aviso. Excel está com 400 linhas de pedidos sem priorização. |
| **Oportunidade** | Dashboard com pedidos críticos da semana, já filtrados e priorizados por risco |

### Fase 2: Ligações de Confirmação

| | |
|---|---|
| **Ação** | Liga para 8 fornecedores para confirmar entregas críticas. Anota respostas em post-its e no arquivo de Excel. Dois fornecedores não atendem. Manda WhatsApp. |
| **Pensamento** | "Esse fornecedor já atrasou mês passado. Preciso ficar de olho." |
| **Emoção** | 😤 Frustrado com o processo manual. Sente que está "apagando incêndio" em vez de prevenir. |
| **Ponto de Dor** | Cada ligação leva 10–20 minutos. Às vezes o contato está em férias e não tem backup. Informação fica em post-it que se perde. |
| **Oportunidade** | Status de confirmação integrado ao ERP; histórico de comportamento do fornecedor visível sem ligar |

### Fase 3: Reunião de S&OP (Sexta-feira)

| | |
|---|---|
| **Ação** | Das 7h às 10h da manhã, Marcos compila o relatório de supply chain. Exporta dados do ERP, consolida com dados das ligações, formata em PowerPoint com 12 slides. |
| **Pensamento** | "Sou engenheiro de produção. Meu trabalho é resolver problemas de cadeia, não montar apresentação." |
| **Emoção** | 😩 Exausto, entediado com o processo, levemente ressentido |
| **Ponto de Dor** | 3 horas de trabalho de baixo valor toda semana, sem exceção. Dados às vezes estão desatualizados quando chega na reunião. |
| **Oportunidade** | Relatório semanal automático, gerado na quinta-feira para revisão na sexta-feira de manhã |

### Fase 4: A Crise

| | |
|---|---|
| **Ação** | Na quarta-feira às 14h, o supervisor de produção liga: "Acabou o parafuso flangeado M12 no estoque. Linha B vai parar em 3 horas." Marcos corre para encontrar solução de emergência. |
| **Pensamento** | "Isso já estava para acontecer. Aquele fornecedor tinha dado sinal de problema. Por que não agi antes?" |
| **Emoção** | 😱 Pânico, vergonha, adrenalina. Depois: exaustão e frustração consigo mesmo. |
| **Ponto de Dor** | O sinal estava lá (o fornecedor tinha atrasado entregas 2 vezes no mês anterior), mas não havia sistema para conectar os pontos automaticamente. |
| **Oportunidade** | Alerta automático quando padrão de atraso é detectado, antes que a ruptura aconteça |

---

## Jornada DEPOIS do SupplyLens (Estado Futuro)

### Fase 1: Segunda de Manhã — Briefing Inteligente

| | |
|---|---|
| **Ação** | Marcos abre o SupplyLens. O dashboard mostra: 3 fornecedores em amarelo, 1 alerta aberto de alta prioridade (Fornecedor X com padrão de atraso detectado), 12 entregas na semana — 10 no prazo, 2 com risco. |
| **Pensamento** | "Ok, meu problema real desta semana é o Fornecedor X. O resto parece controlado." |
| **Emoção** | 😌 Aliviado. Sensação de controle. |
| **Melhoria** | De 45 minutos de coleta manual para 5 minutos de revisão contextualizada |

### Fase 2: Tratamento de Alerta Proativo

| | |
|---|---|
| **Ação** | Marcos clica no alerta do Fornecedor X. Vê que houve 3 atrasos nas últimas 6 semanas e o score caiu de 72 para 51. Sistema sugere ação: "Contatar João Silva (11 99xxx-xxxx)" e mostra 2 fornecedores alternativos homologados. |
| **Pensamento** | "Vou ligar agora, antes que vire problema. Se ele não resolver, já sei quem posso acionar." |
| **Emoção** | 😊 Confiante. Sentindo-se proativo, não reativo. |
| **Melhoria** | Agiu em D-10 em vez de D+0 (quando a linha pararia) |

### Fase 3: Relatório de S&OP Automático

| | |
|---|---|
| **Ação** | Na quinta-feira às 8h, Marcos recebe o relatório semanal automático no e-mail. Revisa em 15 minutos, adiciona 2 comentários contextuais, e encaminha para a diretoria. |
| **Pensamento** | "Vou usar esse tempo que sobrou para analisar a base de fornecedores do novo projeto de expansão." |
| **Emoção** | 😊 Satisfeito. Sensação de usar o tempo em trabalho de valor. |
| **Melhoria** | 3 horas → 20 minutos. 2,5 horas de tempo devolvido por semana. |

### Fase 4: Reunião com CFO (3 meses de uso)

| | |
|---|---|
| **Ação** | Marcos apresenta para a CFO Renata o dashboard de ROI do SupplyLens: "Nos últimos 3 meses, o sistema gerou 12 alertas críticos. Tratamos 11 antes da ruptura. Estimativa de economia: R$ 480.000 em compras de emergência evitadas." |
| **Pensamento** | "Isso é o tipo de conversa que eu queria ter com a diretoria. Dados, impacto, decisões." |
| **Emoção** | 😁 Orgulhoso. Sentindo-se um profissional de nível superior. |
| **Melhoria** | Elevou o status do departamento de supply chain. Garantiu renovação do contrato sem negociação. |

---

## Mapa de Oportunidades por Fase

| Fase | Ponto de Dor | Feature do SupplyLens |
|---|---|---|
| Inventário de riscos | Coleta manual, dados desatualizados | Dashboard com sincronização automática |
| Confirmação de fornecedores | Ligações manuais sem histórico | Health score + histórico + contato integrado |
| Relatório S&OP | 3h de trabalho manual toda semana | Relatório semanal automático |
| Gestão de crise | Descoberta tardia de problemas | Alertas preditivos com antecedência |
| Justificativa de investimento | Sem dados de ROI | Dashboard executivo de impacto |
