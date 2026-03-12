# MEGA PROMPT — Dashboard Operacional Auton Health v2.0

## OBJETIVO
Refatorar e expandir o dashboard existente em `/src/App.jsx` (React + Tailwind + Recharts + Lucide) adicionando **5 novos blocos visuais** que completam a visao 360 da operacao comercial. O arquivo deve continuar sendo um unico `App.jsx` com mock data, sem API, pronto para rodar com `npm run dev`.

---

## REGRAS DE DESIGN (OBRIGATORIO — NAO ALTERAR)

### Paleta de Cores
```js
const CORES = {
  sdr:      { primary: '#1B4F72', light: '#D4E6F1', mid: '#2E86C1' },
  closer:   { primary: '#B7500A', light: '#FAE5D3', mid: '#E67E22' },
  spin:     { primary: '#4A235A', light: '#F5EEF8', mid: '#8E44AD' },
  verde:    '#1D6A40',
  amarelo:  '#D4AC0D',
  vermelho: '#922B21',
};
```

### Semaforo de Status (verde/amarelo/vermelho)
- **Verde**: ratio >= 1.0 (meta atingida) → `bg-green-50 text-green-800 border-green-200`
- **Amarelo**: ratio >= 0.85 (atencao) → `bg-yellow-50 text-yellow-800 border-yellow-200`
- **Vermelho**: ratio < 0.85 (abaixo) → `bg-red-50 text-red-800 border-red-200`
- Para metricas inversas (tempo — menor = melhor): ratio <= 1.0 = verde, <= 1.3 = amarelo, > 1.3 = vermelho

### Card Pattern (TODOS os cards usam)
```
bg-white rounded-xl shadow-sm border border-gray-100 p-6
```
KPI cards adicionam: `hover:shadow-md transition-shadow` + `borderTop: 3px solid {corDoGrupo}`

### Tipografia
| Nivel | Classes |
|---|---|
| H1 (titulo pagina) | `text-xl font-bold text-gray-900` |
| H2 (secao) | `text-lg font-bold text-gray-800` |
| H3 (titulo grafico) | `text-base font-bold text-gray-800` |
| Label KPI | `text-xs text-gray-500 font-medium uppercase tracking-wide` |
| Valor KPI | `text-2xl font-bold text-gray-900` |
| Meta label | `text-xs text-gray-400` |
| Header tabela | `text-xs font-semibold text-gray-500 uppercase tracking-wider` |
| Corpo tabela | `text-sm text-gray-700` |

### Chart Styling (TODOS os graficos Recharts)
- CartesianGrid: `strokeDasharray="3 3" stroke="#E2E8F0"`
- Axis ticks: `{ fontSize: 12, fill: '#718096' }`
- Margins: `{ top: 5, right: 20, left: 0, bottom: 5 }`
- Legend: `iconType="circle" wrapperStyle={{ fontSize: 12 }}`
- Linhas de meta: `strokeDasharray="5 5"` com label fontSize 10-11
- Bar radius: `[4, 4, 0, 0]` (vertical), `[0, 4, 4, 0]` (horizontal)
- Line strokeWidth: 2 (normal), 2.5 (destaque)
- Area fillOpacity: 0.3 (destaque), 0.6-0.8 (stacked)

### Grid e Layout
- Container: `max-w-[1440px] mx-auto px-6`
- KPIs: `grid grid-cols-4 gap-4`
- Graficos em par: `grid grid-cols-2 gap-6`
- Secoes: `space-y-6`

### InfoTooltip
Cada metrica, header de grafico, header de tabela DEVE ter o icone `<Info size={14}>` com popover hover mostrando:
- Texto explicativo (o que e a metrica)
- Formula de calculo

### Icones (lucide-react)
- SDR = azul (`CORES.sdr.primary`)
- Closer = laranja (`CORES.closer.primary`)
- SPIN = roxo (`CORES.spin.primary`)
- Alertas = `text-orange-600` ou `text-red-600`
- Insights = `text-purple-600` (Brain), `text-green-600` (CheckCircle2), `text-amber-600` (Lightbulb)

---

## O QUE JA EXISTE (NAO MEXER — apenas referenciar)

O dashboard atual ja possui 7 secoes completas:

### Secao 1 — KPI Cards (12 cards, grid 4x3)
Demos Agendadas/sem, Taxa Show-Up, Taxa BANT+, Resposta 1o Contato, Tempo 1o Atendimento, Ligacoes SDR/sem, Score SPIN, Taxa Fechamento/Demo, % Plano Professional, Ticket Medio, Taxa Indicacao, MRR Acumulado

### Secao 2 — Funil Visual (8 etapas CSS + barras horizontais)
Leads Recebidos → Contato Inicial → Conexao → BANT+ → Demo Agendada → Show-Up → Proposta → Fechamento

### Secao 3 — Performance SDR (4 graficos)
Volume SDR (AreaChart), Taxas SDR (LineChart), Tempo 1o Atendimento (BarChart), Atividade SDR (ComposedChart: ligacoes + emails + tentativas/lead)

### Secao 4 — Performance Closer (6 graficos)
Score SPIN (ComposedChart), Distribuicao Scores A/B/C (BarChart stacked), MRR e Fechamento (ComposedChart dual-axis), Ciclo Medio (BarChart), Follow-up pos-Demo (ComposedChart), Ticket e Indicacao (ComposedChart dual-axis)

### Secao 5 — Analise de Objecoes (2 graficos)
Frequencia com neutralizacao (ComposedChart horizontal), Heatmap semanal (tabela CSS)

### Secao 6 — Tabela Semanal (13 colunas, ordenavel)
Semana, Ligacoes, Demos, Show-ups, Qualific., 1o Atend., Score SPIN, Fech%, MRR, Ticket, Ciclo, Indic%, Obj.Dominante

### Secao 7 — Alertas e Recomendacoes IA (~12 regras programaticas)
Insights automaticos com titulo + descricao + acao recomendada

---

## NOVOS BLOCOS A IMPLEMENTAR

### BLOCO 8 — Ranking de Canais de Aquisicao

**Objetivo**: Mostrar de qual canal vem cada lead e qual canal converte melhor.

**Mock Data** — Adicionar campo `canal` em SDR_DATA (distribuicao por semana):
```js
// Adicionar ao SDR_DATA e CLOSER_DATA
const CANAIS_DATA = [
  { canal: 'Outbound BDR',     leads: 480, contatos: 210, qualificados: 95, demos: 72, fechamentos: 18, mrr: 38700, cicloMedio: 16, cor: CORES.sdr.primary },
  { canal: 'Social Selling',   leads: 320, contatos: 148, qualificados: 68, demos: 48, fechamentos: 14, mrr: 29400, cicloMedio: 13, cor: CORES.sdr.mid },
  { canal: 'Indicacao',        leads: 180, contatos: 92,  qualificados: 52, demos: 35, fechamentos: 8,  mrr: 18900, cicloMedio: 9,  cor: CORES.verde },
  { canal: 'Inbound MKT',      leads: 140, contatos: 45,  qualificados: 18, demos: 11, fechamentos: 3,  mrr: 5880,  cicloMedio: 22, cor: CORES.amarelo },
  { canal: 'Parceiros',        leads: 76,  contatos: 17,  qualificados: 8,  demos: 5,  fechamentos: 0,  mrr: 0,     cicloMedio: 0,  cor: CORES.closer.mid },
];
```

**Componente** `RankingCanais`:
- Card com titulo "Ranking de Canais de Aquisicao" + icone + InfoTooltip
- **4 abas** horizontais (pills): Volume | Faturamento | Conversao | Ciclo
- Cada aba mostra barras horizontais rankeadas do maior ao menor
- Cada barra tem: label do canal, barra colorida com a cor do canal, valor a direita
- Abaixo das barras, mostrar mini-tabela com todos os canais e suas metricas cruzadas
- METRICAS_INFO para canal, cada aba e cada metrica derivada

**Layout**: Card full-width como o funil

---

### BLOCO 9 — Ranking de Vendedores (SDR + Closer)

**Objetivo**: Performance individual de cada rep.

**Mock Data**:
```js
const VENDEDORES_SDR = [
  { nome: 'Ana Lima',     ligacoes: 1250, emails: 1680, qualificados: 112, demos: 68, taxaQualif: 78, showRate: 91, tempoResp: 2.8 },
  { nome: 'Carlos M.',    ligacoes: 1080, emails: 1420, qualificados: 95,  demos: 56, taxaQualif: 72, showRate: 87, tempoResp: 3.5 },
  { nome: 'Fernanda R.',  ligacoes: 920,  emails: 1280, qualificados: 78,  demos: 42, taxaQualif: 68, showRate: 82, tempoResp: 4.1 },
];

const VENDEDORES_CLOSER = [
  { nome: 'Rafael S.',   demos: 52, propostas: 38, fechamentos: 18, mrr: 42300, winRate: 34.6, scoreSpin: 8.4, ticketMedio: 2350, ciclo: 10 },
  { nome: 'Juliana P.',  demos: 44, propostas: 30, fechamentos: 14, mrr: 29400, winRate: 31.8, scoreSpin: 7.8, ticketMedio: 2100, ciclo: 13 },
  { nome: 'Marcos T.',   demos: 38, propostas: 22, fechamentos: 11, mrr: 21180, winRate: 28.9, scoreSpin: 7.1, ticketMedio: 1925, ciclo: 16 },
];
```

**Componente** `RankingVendedores`:
- Card com titulo "Ranking de Vendedores" + icone Users + InfoTooltip
- **2 abas** (SDR | Closer) estilo pill toggle como o periodo
- **Aba SDR**: Tabela rankeada por qualificados com colunas: Pos, Nome, Ligacoes, Emails, Qualificados, Demos, Tx.Qualif, Show Rate, Tempo Resp — com badges de destaque no #1
- **Aba Closer**: Tabela rankeada por MRR com colunas: Pos, Nome, Demos, Propostas, Fechamentos, MRR, Win Rate, Score SPIN, Ticket, Ciclo — com badges de destaque no #1
- Primeira posicao tem icone de medalha dourada ou fundo sutil diferenciado
- InfoTooltip em cada header de coluna
- METRICAS_INFO para cada metrica do ranking

**Layout**: Card full-width

---

### BLOCO 10 — Meta vs Realizado (Gauges Visuais)

**Objetivo**: 3 gauges semicirculares mostrando % de atingimento.

**Mock Data**: Usar dados ja existentes:
- Faturamento (MRR): `sum(closer, 'mrr')` vs `METAS.mrrAcumulado`
- Vendas (fechamentos): `sum(closer, 'fechamentos')` vs meta de fechamentos (adicionar `METAS.fechamentosTotal: 50`)
- SQLs (qualificados): `sum(sdr, 'qualificados')` vs meta (adicionar `METAS.qualificadosTotal: 240`)

**Componente** `MetaVsRealizado`:
- Card com titulo "Meta vs Realizado" + icone Target + InfoTooltip
- **3 gauges lado a lado** (grid-cols-3)
- Cada gauge e um semicirculo SVG customizado (arco de 180 graus):
  - Fundo cinza claro (`#E2E8F0`)
  - Preenchimento com cor do semaforo (verde/amarelo/vermelho baseado no %)
  - Dentro do arco: % de atingimento em texto grande (`text-3xl font-bold`)
  - Abaixo do arco: label da metrica + "X de Y" (ex: "R$ 92.880 de R$ 89.820")
- Nao usar biblioteca externa — fazer com SVG inline (<path> com arc)
- InfoTooltip em cada gauge

**Layout**: grid-cols-3 dentro de um card full-width

---

### BLOCO 11 — Pipeline Ativo (Lista de Oportunidades)

**Objetivo**: Mostrar deals abertos em andamento com risco de stall.

**Mock Data**:
```js
const PIPELINE_DATA = [
  { empresa: 'Hospital Sao Lucas',       valor: 4500, estagio: 'Negociacao', diasParado: 3,  closer: 'Rafael S.' },
  { empresa: 'Clinica Vida Nova',         valor: 3200, estagio: 'Proposta',   diasParado: 7,  closer: 'Juliana P.' },
  { empresa: 'Centro Medico Premium',     valor: 2800, estagio: 'Negociacao', diasParado: 12, closer: 'Marcos T.' },
  { empresa: 'Consultorio Dr. Silva',     valor: 2200, estagio: 'Proposta',   diasParado: 2,  closer: 'Rafael S.' },
  { empresa: 'Lab Diagnosticos Plus',     valor: 1800, estagio: 'Negociacao', diasParado: 15, closer: 'Juliana P.' },
  { empresa: 'Rede Saude Integral',       valor: 3800, estagio: 'Demo',       diasParado: 1,  closer: 'Rafael S.' },
  { empresa: 'Instituto Cardiologico',    valor: 2600, estagio: 'Proposta',   diasParado: 5,  closer: 'Marcos T.' },
  { empresa: 'Clinica Santa Clara',       valor: 1500, estagio: 'Negociacao', diasParado: 18, closer: 'Juliana P.' },
];
// Risco: diasParado > 10 = Alto (vermelho), 5-10 = Medio (amarelo), < 5 = Baixo (verde)
```

**Componente** `PipelineAtivo`:
- Card com titulo "Pipeline Ativo" + icone Briefcase + InfoTooltip
- Header com: valor total do pipeline (soma de todos os `valor` em R$) + quantidade de deals
- **Tabela** com colunas: Empresa, Valor (R$), Estagio (badge colorido), Dias Parado, Risco (badge verde/amarelo/vermelho), Closer
- Ordenada por risco (alto primeiro) depois por valor (maior primeiro)
- Badge de estagio: Demo = azul (`bg-blue-50`), Proposta = amarelo (`bg-yellow-50`), Negociacao = laranja (`bg-orange-50`)
- Badge de risco: Baixo = verde, Medio = amarelo, Alto = vermelho (mesmo padrao de status badges)
- InfoTooltip em cada header

**Layout**: Card full-width

---

### BLOCO 12 — Motivos de Perda

**Objetivo**: Entender por que deals sao perdidos (diferente de objecoes — objecoes ocorrem durante, perdas sao o resultado final).

**Mock Data**:
```js
const MOTIVOS_PERDA = [
  { motivo: 'Preco/Orcamento',       quantidade: 28, percentual: 32.2 },
  { motivo: 'Escolheu concorrente',  quantidade: 16, percentual: 18.4 },
  { motivo: 'Sem budget aprovado',   quantidade: 14, percentual: 16.1 },
  { motivo: 'Timing inadequado',     quantidade: 12, percentual: 13.8 },
  { motivo: 'Sem resposta (ghosting)', quantidade: 9,  percentual: 10.3 },
  { motivo: 'Perfil fora do ICP',    quantidade: 8,  percentual: 9.2 },
];
```

**Componente** `MotivosDePerdaChart`:
- Card com titulo "Motivos de Perda" + icone AlertTriangle + InfoTooltip
- Layout `grid-cols-2`:
  - **Esquerda**: Donut chart (PieChart do Recharts com innerRadius)
    - Cada fatia com cor distinta (usar palette: `CORES.vermelho`, `CORES.closer.primary`, `CORES.amarelo`, `CORES.sdr.mid`, `#85C1E9`, `CORES.sdr.light`)
    - Centro do donut: total de perdas em texto grande
    - Legend abaixo ou ao lado com labels + %
  - **Direita**: Barras horizontais rankeadas (mesmo padrao do ranking de objecoes)
    - Cada barra mostra: motivo, barra preenchida proporcional, % e quantidade
- InfoTooltip explicando diferenca entre motivos de perda (final) vs objecoes (durante processo)

**Layout**: grid-cols-2 dentro de card full-width

---

## ORDEM DAS SECOES NO LAYOUT FINAL

```
1.  Header (existente)
2.  KPI Cards — 12 cards (existente)
3.  Meta vs Realizado — 3 gauges (NOVO - Bloco 10)
4.  Funil Visual (existente)
5.  Ranking de Canais (NOVO - Bloco 8)
6.  Performance SDR (existente)
7.  Performance Closer (existente)
8.  Ranking de Vendedores (NOVO - Bloco 9)
9.  Pipeline Ativo (NOVO - Bloco 11)
10. Analise de Objecoes (existente)
11. Motivos de Perda (NOVO - Bloco 12)
12. Tabela Semanal (existente)
13. Alertas e Recomendacoes IA (existente — EXPANDIR com novos insights)
14. Footer (existente)
```

---

## NOVOS INSIGHTS A ADICIONAR NO PAINEL IA

Adicionar regras programaticas para:
1. **Pipeline em risco**: Se >= 3 deals com diasParado > 10, gerar alerta "Pipeline com deals estagnados"
2. **Canal com melhor ROI**: Identificar canal com maior taxa de conversao lead→fechamento
3. **Vendedor destaque**: SDR ou Closer com melhor performance relativa
4. **Motivo de perda dominante**: Se um motivo > 30% das perdas, gerar alerta

---

## NOVAS METAS A ADICIONAR

```js
// Adicionar ao objeto METAS existente:
fechamentosTotal: 50,
qualificadosTotal: 240,
pipelineAtivo: 25000,  // R$ total de pipeline minimo saudavel
```

---

## NOVOS METRICAS_INFO A ADICIONAR

Para CADA nova metrica, criar entrada no `METRICAS_INFO` com:
- `texto`: Descricao em 1-2 frases do que e a metrica
- `calculo`: Formula ou variaveis envolvidas

Incluir entradas para:
- Cada canal (volume, faturamento, conversao, ciclo)
- Cada coluna do ranking de vendedores
- Cada gauge (meta vs realizado)
- Cada coluna do pipeline
- Cada motivo de perda
- Cada novo insight

---

## IMPORTS NECESSARIOS

Adicionar ao Recharts:
```js
PieChart, Pie, Cell (Cell ja existe)
```

Adicionar ao Lucide:
```js
Trophy, Medal, Layers, PieChart as PieChartIcon, AlertOctagon, MapPin
```

---

## CHECKLIST DE QUALIDADE

- [ ] Todos os novos componentes seguem o padrao de card (`bg-white rounded-xl shadow-sm border border-gray-100 p-6`)
- [ ] Todas as metricas tem InfoTooltip com texto + calculo
- [ ] Cores seguem paleta CORES (SDR=azul, Closer=laranja, SPIN=roxo)
- [ ] Semaforo verde/amarelo/vermelho aplicado consistentemente
- [ ] Graficos seguem padrao (grid, axis, margin, legend, tooltip)
- [ ] Tabelas seguem padrao de estilo (header, body, footer)
- [ ] Seletor de periodo (4/8/12 semanas) filtra dados nos novos blocos onde aplicavel
- [ ] Dados mock sao realistas para B2B SaaS medico
- [ ] Formatacao pt-BR (R$, virgula decimal, ponto milhar)
- [ ] Zero erros de console
- [ ] Tudo em um unico arquivo App.jsx
- [ ] Sem bibliotecas novas (apenas React, Recharts, Lucide, Tailwind)

---

## ENTREGA

Um unico arquivo `src/App.jsx` completo e funcional com todas as 13 secoes, pronto para rodar com `npm run dev`. Manter toda a estrutura existente intacta e adicionar os 5 novos blocos na ordem especificada.
