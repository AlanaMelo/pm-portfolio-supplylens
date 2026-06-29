# SupplyLens — Visão Geral do Produto

## 1. Contexto do Problema

### O Cenário da Indústria Manufatureira no Brasil

O Brasil possui aproximadamente 178.000 empresas industriais de médio porte, com faturamento entre R$ 30M e R$ 300M anuais. Essas empresas têm em comum uma característica crítica: **dependem de cadeias de suprimentos complexas com múltiplos fornecedores**, mas operam com ferramentas de visibilidade inadequadas para o nível de risco que enfrentam.

A pandemia de COVID-19 (2020–2022) expôs de forma brutal essa fragilidade. Segundo a Confederação Nacional da Indústria (CNI), **67% dos fabricantes de médio porte sofreram pelo menos uma ruptura crítica de suprimento em 2021**, contra 41% em 2019. A causa não foi apenas a escassez global — foi a **falta de visibilidade antecipada** que permitiu às empresas agirem proativamente.

### O Problema Específico

O Supply Chain Manager típico de uma fabricante média:

- Gerencia entre 80 e 400 fornecedores ativos
- Usa planilhas Excel como sistema principal de monitoramento
- Depende de e-mail e ligações para obter status de pedidos críticos
- Recebe informações do ERP com 24 a 72 horas de atraso
- Não tem visibilidade sobre a situação financeira ou operacional dos fornecedores
- Descobre problemas quando o almoxarife reporta estoque zerado

O ciclo atual é reativo por design. A informação chega tarde, fragmentada e sem contexto de risco.

### Custo da Invisibilidade

Com base em entrevistas com 24 fabricantes entre janeiro e março de 2024, identificamos os seguintes impactos financeiros médios por empresa por ano:

| Tipo de Impacto | Frequência Média | Custo Médio por Evento | Custo Anual |
|---|---|---|---|
| Parada de linha não planejada | 3,2x/ano | R$ 180.000 | R$ 576.000 |
| Compra de emergência com frete expresso | 8,7x/ano | R$ 45.000 | R$ 391.500 |
| Multa contratual por atraso de entrega ao cliente | 1,8x/ano | R$ 95.000 | R$ 171.000 |
| Horas extras para recuperação de produção | Contínuo | R$ 8.500/mês | R$ 102.000 |
| **Total médio anual** | | | **R$ 1.240.500** |

Empresas com melhores práticas de visibilidade (aquelas que usam alguma ferramenta, mesmo que básica) reportam **41% menos eventos de ruptura** do que a média.

---

## 2. Oportunidade de Mercado

### Por Que Agora?

Três fatores convergem para criar uma janela de oportunidade:

**1. Maturidade das integrações de ERP:** SAP, Totvs e Senior publicaram APIs REST robustas nos últimos 3 anos, tornando viável a integração sem projetos de TI custosos.

**2. Democratização de dados externos:** Plataformas de dados de risco financeiro (Serasa Experian, Boa Vista), dados logísticos (Correios API, transportadoras) e dados de eventos externos (alertas climáticos, greves) estão disponíveis a custos acessíveis.

**3. Pressão regulatória ESG:** A partir de 2025, grandes clientes (montadoras, varejistas de grande porte) passaram a exigir relatórios de due diligence da cadeia de suprimentos para conformidade com normas como a CSRD europeia e os requisitos de ESG da B3. Fabricantes médios precisam provar que monitoram seus fornecedores.

### Tamanho do Mercado

**TAM (Total Addressable Market):** Mercado global de Supply Chain Visibility Software — US$ 3,2B em 2024, crescendo 14,3% ao ano (Gartner, 2024).

**SAM (Serviceable Addressable Market):** Fabricantes de médio porte no Brasil e América do Sul com ERPs modernizados — aproximadamente 12.400 empresas. A R$ 48.000/ano de ticket médio: **R$ 595M/ano**.

**SOM (Serviceable Obtainable Market — 3 anos):** Capturando 2,5% do SAM até 2027 — **R$ 14,9M ARR**.

---

## 3. Visão do Produto

### Declaração de Visão

> **SupplyLens é o sistema nervoso da cadeia de suprimentos para fabricantes de médio porte — permitindo que gestores tomem decisões proativas antes que problemas se tornem crises.**

### O que SupplyLens Não É

- ❌ Não é um ERP: não substitui SAP, Totvs, ou Senior
- ❌ Não é uma plataforma de procurement: não gerencia pedidos de compra
- ❌ Não é um WMS: não controla estoque internamente
- ❌ Não é um BI genérico: não serve para qualquer tipo de análise de dados

### O que SupplyLens É

- ✅ Uma camada de visibilidade e alertas em cima dos sistemas existentes
- ✅ Um detector precoce de riscos na cadeia de suprimentos
- ✅ Um acelerador de decisões para Supply Chain Managers
- ✅ Um gerador de relatórios automáticos para stakeholders internos e externos

---

## 4. Princípios de Design do Produto

### Princípio 1: Alertas Antes de Dashboards

O usuário não vai ao SupplyLens para olhar um painel bonito. O SupplyLens encontra o usuário onde ele está (WhatsApp, e-mail, Slack) com a informação certa no momento certo. Dashboards existem para investigação, não para monitoramento.

### Princípio 2: Contexto Sempre

Um alerta sem contexto é ruído. Cada notificação deve responder: *o que aconteceu, com qual fornecedor, qual o impacto potencial, e o que o usuário pode fazer agora*. Nunca entregamos dados brutos — entregamos decisões facilitadas.

### Princípio 3: Zero Disruption na TI

A equipe de TI de um fabricante médio tem 3 a 8 pessoas e está sobrecarregada. A integração deve ser configurável pelo próprio Supply Chain Manager em menos de 2 horas, sem customização de código. Se exigir ticket de TI, não vai ser usado.

### Princípio 4: Confiança pelo Histórico

O score de risco de um fornecedor só tem valor se o usuário confiar nele. Isso exige transparência: mostrar *por que* o score está como está, com quais dados, e com que grau de certeza. Caixas-pretas criam ceticismo, não adoção.

### Princípio 5: Cresce com o Usuário

A empresa com 12 fornecedores críticos e a empresa com 300 devem ter a mesma experiência de valor. O produto escala com o número de fornecedores monitorados e com a sofisticação do usuário — onboarding simples, profundidade disponível para quem quiser.
