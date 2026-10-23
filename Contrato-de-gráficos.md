## Objetivo

Entregar gráficos rápidos de construir por meio de funções de alto nível, sem exigir que o consumidor conheça os detalhes do motor escolhido. O motor pode ser Apache ECharts como primeira implementação, isolado atrás de adaptadores.

## Contratos de API desejados

```tsx
<Chart
  type="line"
  data={sales}
  x="month"
  series={[
    { key: 'revenue', label: 'Revenue' },
    { key: 'expenses', label: 'Expenses' },
  ]}
/>
```

```ts
const chart = createLineChart({
  data: sales,
  x: 'month',
  series: [{ key: 'revenue', label: 'Revenue' }],
  interaction: { tooltip: true, zoom: true },
});
```

As assinaturas são propostas. Antes de estabilizar, testar os tipos com dados inferidos, union de séries e datasets vazios. Uma factory não deve virar uma API de opções gigantesca que apenas replica o engine.

## Tipos de visualização

Primeira entrega: line, area, bar/column, stacked bar, pie/donut, composed chart e KPI/gauge. Após validação de demanda e acessibilidade: scatter, heatmap e histogram. A arquitetura deve permitir novas visualizações sem editar um único componente monolítico.

## Interatividade

- Tooltip e legenda configuráveis.
- Zoom/pan onde o gráfico suporta escala significativa.
- Seleção/filtro de séries, brush ou drill-down quando pertinente.
- Redimensionamento responsivo e descarte correto de instâncias.
- Eventos tipados, sem expor automaticamente todos os eventos internos do motor.
- Atualização de dados sem reconstruir a instância inteira em todo render.
- Estados loading, empty, error e stale data.

## Tema e cores

Por padrão, os gráficos usam o tema escuro da biblioteca e séries distintas com contraste suficiente. A cor `official` pode identificar a primeira série ou seleção, mas não deve ser usada para todas as séries simultaneamente. Paletas customizadas são aceitas. Padrões, marcadores e legendas complementam a cor para pessoas com deficiência de visão cromática.

## Performance e modularidade

- A entrada raiz `@midnight-indigo/ui` não importa o motor de gráficos.
- O módulo público é `@midnight-indigo/ui/charts`. O engine deve ser opcional e resolvido apenas para consumidores que utilizam esse subpath; validar a estratégia de optional peer dependency e instalação na prova de conceito.
- Imports modulares quando suportados pela versão escolhida do engine.
- Lazy loading disponível para gráficos abaixo da dobra ou em tabs ocultas.
- Não recriar gráficos em cada render React; atualizações devem preservar estado/interação quando possível.
- Medir tamanhos de bundle e renderização em datasets definidos no benchmark.

## Acessibilidade

- Habilitar e configurar recursos de descrição ARIA do motor selecionado quando existirem.
- Título e resumo acessível que expliquem o objetivo do gráfico e, quando razoável, os principais dados/tendências.
- Tabela ou resumo textual opcional para conjuntos de dados que não possam ser consumidos adequadamente pelo gráfico visual.
- Legenda e filtros operáveis por teclado.
- Não comunicar categorias exclusivamente pela cor.
- Testar navegação por teclado, leitor de tela e zoom; gráficos não podem ser considerados acessíveis apenas porque o motor dispõe de opções ARIA.

## Riscos

- Um único engine pode crescer bastante no bundle; isolar pacote e imports.
- Cada tipo de gráfico tem semântica diferente; evitar que uma factory genérica esconda limitações.
- Recursos sofisticados de zoom/brush aumentam complexidade, especialmente para teclado e mobile.
- As licenças do engine e dos plugins devem ser auditadas antes de incluí-los.

## Implementação (F10)

Subpath `@midnight-indigo/ui/charts`, sobre Apache ECharts 6.1 (peer opcional; decisão em [D04](Decisões-técnicas#d04-motor-de-gráficos)). Referência completa da API em [`packages/ui/docs/charts.md`](https://github.com/DigUu-RL/midnight-indigo-ui/blob/main/packages/ui/docs/charts.md).

```tsx
const sales = createLineChart({
  data,
  x: 'month',
  categoryLabel: 'Month',
  series: [
    { key: 'revenue', label: 'Revenue' },
    { key: 'costs', label: 'Costs', formatValue: currency },
  ],
  interaction: { zoom: true },
});

<Chart chart={sales} title="Sales" locale="pt-BR" onSelect={({ datum }) => drillDown(datum)} />
```

- **Factories** (`createLineChart`, `createAreaChart`, `createBarChart` com `orientation` e `stacked`, `createComposedChart` com eixo secundário, `createPieChart` com `donut`, `createGaugeChart`): o datum é inferido de `data`; `x` aceita só campos texto/número e `key` só campos numéricos (`number | null | undefined`, com lacunas). Configuração inválida (sem série, rótulo vazio ou repetido, mínimo ≥ máximo) lança erro. A definição é congelada e não depende do motor. A forma `<Chart type="line" ...>` foi descartada: um único caminho.
- **Interações por tipo:** tooltip, legenda e seleção (drill-down por `onSelect`) em todos os tipos com dados; zoom/pan só nos de eixo de categoria (roda com Ctrl, pinça, slider, botões e teclas + e −); gauge sem interação. Brush, scatter, heatmap e histogram ficam para depois.
- **Estados:** `status` `loading` (placeholder, `aria-busy`, anúncio) e `error` (com `onRetry`; também quando o motor não carrega), vazio quando não há dado ou só lacunas, e `stale` mantém o gráfico com aviso de dados desatualizados.
- **Tema:** cores dos tokens `chart.*` do tema (`UiProvider`), lidas como valores porque o canvas não resolve `var()`; a primeira série é o rosa oficial e cada série seguinte recebe outro token; `palette` e `color` por série substituem. Marcador, traço e padrão por série; animação desligada com movimento reduzido.
- **Instância:** criada uma vez por gráfico e descartada no unmount; dados novos são mesclados, legenda e zoom enviam só a visão, troca de tipo substitui a opção; `ResizeObserver` redimensiona sem recriar; o zoom sobrevive a dados novos. `lazy` adia motor e desenho até o gráfico chegar perto da viewport.
- **Alternativas textuais:** resumo gerado (ou `summary`), anúncio de cada ponto pelo teclado e tabela de dados paginada (`DataTable`) a um botão. Todos os textos estão no namespace `midnight-indigo` (chave `chart`) em pt-BR e en-US.
- **Medições** (Chromium, build de produção, 3 séries): 1 000 / 10 000 / 100 000 pontos desenhados em ~0,4 / ~0,4 / ~0,7 s desde o início do render (download do motor incluído); com 10 000 pontos, próximo ponto, ocultar série e zoom em ~100 ms; motor em chunk próprio de ~203 kB gzip.
