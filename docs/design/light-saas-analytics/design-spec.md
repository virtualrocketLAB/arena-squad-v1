# Light SaaS Analytics Dashboard — Design Spec

Referência visual para dashboards de CRM/analytics do ecossistema (ex.: CRM Super Estoque).
Direção oposta à referência anterior (command center escuro): **SaaS claro, minimalista, executivo**.

Protótipo navegável: [`prototype/crm-dashboard.html`](prototype/crm-dashboard.html)

---

## 1. Conceito

A interface transmite organização, leveza e confiabilidade. A hierarquia é construída com
espaço em branco, tamanhos de card, números em destaque, pontos de cor e alinhamento —
não com bordas fortes, sombras pesadas ou cores saturadas.

Prioridade de leitura: **3 KPIs executivos → gráfico principal de evolução → comparativo
secundário → distribuição → tabela operacional → alertas**.

---

## 2. Tokens

### Estruturais

| Token | Valor | Uso |
|---|---|---|
| `--bg` | `#E7EBEE` | Fundo geral (cinza azulado claro) |
| `--surface` | `#FFFFFF` | Cards |
| `--text-primary` | `#111318` | Números e títulos |
| `--text-secondary` | `#687078` | Rótulos e apoio |
| `--text-muted` | `#969DA5` | Metadados, eixos |
| `--border` | `#E5E9ED` | Bordas de controles, linhas de tabela |
| `--track` | `#EDF0F3` | Barras inativas, trilhas de progresso |

### Acento (marca)

| Token | Valor | Uso |
|---|---|---|
| `--accent` | `#5542D6` | Roxo principal — seleção, filtros ativos, série destacada |
| `--accent-soft` | `#8170ED` | Roxo claro |
| `--blue` | `#4085EA` | Azul |
| `--cyan` | `#20C3C4` | Ciano — **apenas acentos não-dados** (ícones, chips) |
| `--turquoise` | `#42D7D0` | Turquesa — **apenas acentos não-dados** |

### Paleta categórica de gráficos (validada)

Os tons `#20C3C4`/`#42D7D0` da referência **falham contraste 3:1 sobre branco** e não
podem carregar dados. A paleta categórica usa passos mais escuros das mesmas matizes,
validada (CVD, floor de visão normal, contraste) em ordem fixa — nunca ciclada:

```text
1. #5542D6  roxo
2. #0B9298  ciano escuro
3. #8170ED  roxo claro
4. #1E8A6E  verde-petróleo
5. #4085EA  azul
```

A 6ª categoria em diante agrupa em "Outros" (cinza `#969DA5`) — nunca gerar novas matizes.
A cor segue a entidade, nunca a posição: filtrar séries não repinta as sobreviventes.

### Semânticas

| Token | Valor | Uso |
|---|---|---|
| `--positive` | `#27BDA9` | Marcas/ícones positivos |
| `--positive-bg` | `#DFF7F2` | Fundo de badge positivo |
| `--positive-text` | `#14806C` | Texto de badge (contraste AA sobre `--positive-bg`) |
| `--negative` | `#E95D79` | Marcas/ícones negativos |
| `--negative-bg` | `#FDE7ED` | Fundo de badge negativo |
| `--negative-text` | `#D6455D` | Texto de badge |

**Regra semântica de cor:** a cor do badge segue *se a variação é boa para o negócio*,
não a direção numérica. Aumento de conversão → verde; aumento de tempo de resposta ou
de leads perdidos → vermelho; redução de CAC → verde. (A referência original errava
nisso no Bounce Rate.)

---

## 3. Tipografia

Fontes: Inter, Manrope, Geist, SF Pro Display ou Plus Jakarta Sans.

| Elemento | Tamanho | Peso |
|---|---:|---:|
| Número principal de KPI | 20–26 px | 600 |
| Número de gráfico | 20–24 px | 500–600 |
| Título de card | 11–13 px | 500 |
| Texto secundário | 10–12 px | 400 |
| Tabela | 10–12 px | 400 |
| Botões e filtros | 10–12 px | 400–500 |
| Percentuais/badges | 9–10 px | 500 |

- Números grandes usam figuras proporcionais; `tabular-nums` **somente** em colunas de tabela e eixos.
- Texto nunca veste a cor da série — valores, legendas e eixos usam tokens de texto;
  a identidade vem da marca colorida ao lado.
- Sem títulos grandes, sem caixa alta em excesso, sem bold generalizado.

---

## 4. Geometria e espaçamento

```text
Grid:              12 colunas · gap 14–16 px · padding externo 24–32 px
Padding de card:   16–20 px
Raio de card:      8–10 px      Botões: 6–8 px      Badges: 4–6 px
Cards de KPI:      70–80 px de altura
Botões compactos:  26–32 px
Linhas de tabela:  38–44 px
Campos de filtro:  30–36 px
Sombra de card:    0 1px 2px rgba(17,19,24,.04) — quase invisível
```

A separação card/fundo vem do contraste branco × cinza azulado, não de bordas.
Bordas (`--border`) só em controles: filtros, selects, botões, checkboxes, linhas de tabela.

---

## 5. Estrutura da página

```text
┌─────────────────────────────────────────────────────────────┐
│ CRM Performance                 Período  Canal  Responsável │
├─────────────────┬─────────────────┬─────────────────────────┤
│ Leads captados  │ Conversão geral │ Receita gerada          │
├─────────────────────────────────┬───────────────────────────┤
│ Evolução do funil               │ Vendas por dia            │
│ Connected stacked bar chart     │ Barras com dia destacado  │
├─────────────────────────┬───────────────────────────────────┤
│ Origem dos leads        │ Performance por responsável       │
│ Donut semicircular      │ Tabela operacional                │
├─────────────────────────────────────────────────────────────┤
│ Alertas, insights e oportunidades                           │
└─────────────────────────────────────────────────────────────┘
```

Correções sobre a referência original (que era só a área central de uma tela):
título geral da página, período/filtros globais, timestamp de atualização e uma
faixa operacional de alertas (leads parados, SLA, gargalos) — sem ela a dashboard
só serve para visão executiva.

---

## 6. Componentes

### Card de KPI
Ícone pequeno + rótulo + ícone de info · número principal · badge de variação com seta.
Todo KPI declara o período de comparação (ex.: "vs. período anterior") — número sem
contexto não entra.

### Evolução do funil — connected stacked bar chart
Colunas empilhadas por período (5 estágios: leads, atendidos, qualificados, propostas,
vendas) conectadas por faixas translúcidas (~12% de opacidade da cor da série).
Lê crescimento do total, participação de cada estágio e mudança de composição.
**Máximo 5–6 categorias.** Cabeçalho com valor agregado + variação + impacto absoluto.

### Vendas por dia — barras semanais
Uma barra por dia; somente a selecionada em roxo, demais em `--track`. Valor no topo
apenas da barra destacada; o restante via tooltip. A seleção pode filtrar o resto da tela.

### Origem dos leads — donut semicircular
Segmentos categóricos com gap de 2px em cor de superfície. **Sempre acompanhado da
lista com valores escritos** — a leitura nunca depende do tamanho dos arcos. Uso
restrito a métricas secundárias de distribuição (menos preciso que barras horizontais).

### Tabela operacional
Sem linhas verticais; separação por alinhamento, espaçamento e hairlines horizontais.
Barra de progresso usa `--accent` sobre `--track` (percentual da meta, conversão, SLA).
Números em `tabular-nums`, alinhados à direita.

### Botões e filtros
Fundo branco, borda `--border`, texto 10–12px, ícone antes do texto, raio 6px.
Estados: padrão / hover / ativo / pressionado / desabilitado / com filtro aplicado.
Filtro ativo: borda e texto roxos, fundo lilás muito claro, badge com contagem.

---

## 7. Linguagem dos gráficos

- Fundo branco, sem moldura interna, sem eixos pesados; gridlines hairline (1px, sólidas) em cinza recessivo.
- Barras ≤ 24px de espessura; ponta de dado com raio 4px, base quadrada no baseline.
- Gap de 2px em cor de superfície entre segmentos empilhados e barras adjacentes — nunca stroke.
- Linhas 2px; marcadores ≥ 8px com anel de 2px em cor de superfície.
- Legenda sempre presente com ≥ 2 séries; rótulos diretos seletivos (endpoint, extremo,
  a série da história) — nunca um número em cada ponto.
- Um eixo só. Duas medidas de escala diferente → dois gráficos ou small multiples.
- Hover com tooltip é padrão em todo gráfico; alvo de hit maior que a marca.
- Toda visualização tem vista de tabela acessível (no protótipo: `<details>` "Ver dados em tabela").
- Categorias não selecionadas em cinza; seleção por destaque, não por remoção.

---

## 8. Conteúdo da adaptação CRM (Super Estoque)

| Bloco | Métrica |
|---|---|
| KPI 1 | Leads captados — 5.840 · +15,8% |
| KPI 2 | Conversão geral — 14,6% · +2,4 p.p. |
| KPI 3 | Receita gerada — R$ 186.420 · +18,7% |
| Funil | leads → atendidos → qualificados → propostas → vendas, out/nov/dez |
| Dia da semana | vendas por dia, dia selecionado destacado |
| Origem | Meta Ads 42% · WhatsApp 31% · Orgânico 17% · Outros 10% |
| Tabela | responsável · leads · conversão (barra) · SLA · receita |
| Alertas | leads sem ação, SLA estourado, oportunidades |

---

## 9. Prompt de geração (resumo executivo)

> Criar uma dashboard SaaS clara, minimalista e premium, com fundo cinza azulado
> (#E7EBEE), cards brancos, bordas suaves, bastante espaço em branco, tipografia
> moderna, números dominantes e uso moderado de roxo, azul e ciano. Gráficos limpos,
> sem excesso de eixos ou decoração. Hierarquia: três indicadores executivos, um
> gráfico principal de evolução (connected stacked bars), um comparativo semanal,
> uma distribuição semicircular e uma tabela operacional, mais faixa de alertas.
> Simples na superfície; profundidade via filtros, tooltips, seleção cruzada e
> detalhamento. Cores de dados apenas da paleta categórica validada; badges seguem
> o sentido de negócio da métrica, não a direção numérica.
