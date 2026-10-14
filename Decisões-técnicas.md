Este documento diferencia decisões já confirmadas de propostas ainda abertas. Não converter uma recomendação em contrato público sem registrar sua aprovação.

## Decisões confirmadas

| Tema | Decisão | Motivo |
|---|---|---|
| Produto | Biblioteca de componentes + template de dashboard separado | Permite adoção gradual e dependências opcionais |
| Base visual/comportamental | Material UI como base onde for útil; API e identidade próprias | Reaproveita semântica madura sem expor diretamente a API MUI como produto |
| Framework de demonstração | Next.js starter | Demonstrar App Router e SSR em um caso real |
| Framework principal | React + TypeScript | Escopo do produto |
| Aparência | Somente tema escuro; sem tema claro oficial | Mantém foco e reduz custo de manutenção |
| Cor official | `#FF6AC1`, rosa das keywords do Midnight Indigo | Continuidade visual com projeto existente |
| Fundo base | `#020108` como ponto de partida | Continuidade com Midnight Indigo |
| Intenções semânticas | `official`, `default`, `success`, `warning`, `error`, `info` | Linguagem visual consistente entre componentes |
| Gráficos | Avançados, interativos, com factories e motor isolado | API de alto nível sem prender toda UI ao motor |
| Internacionalização | JSON e provider extensível; convenção de chaves recomendada, não obrigatória | Fácil de manter e adaptar |
| Código aberto | MIT para o código próprio | Uso, forks e contribuições simples |
| Convenção de publicação | Um único pacote npm `@midnight-indigo/ui` com subpaths `@midnight-indigo/ui/...` | Mantém a hierarquia de marca e permite imports modulares sem fragmentar a publicação |
| API dos campos (F06, 11/10/2026) | Cada campo recebe as props comuns diretamente (`label`, `description`, `error`, `required`, `disabled`, `readOnly`, `loading`); `FormField` é público só para controles próprios, via render function | Um único padrão; sem wrapper obrigatório nem dois estilos concorrentes |
| Date/time pickers (F06, 11/10/2026) | `@mui/x-date-pickers` (versão community, MIT) + `date-fns` (MIT) como adapter, no subpath `@midnight-indigo/ui/forms/date-pickers` com peers opcionais | Campos por seções acessíveis, calendário e listas de horário na mesma base MUI, sem recursos pagos; `forms` não carrega essas dependências |
| React Hook Form (F06, 11/10/2026) | Adapter no subpath `@midnight-indigo/ui/forms/react-hook-form` (peer opcional `react-hook-form`); o núcleo tem `Form` próprio, sem motor de schema | Formulários funcionam sem biblioteca; a integração é opt-in e testada à parte |
| Imports internos (F06, 11/10/2026) | Nunca caminhos relativos (nem `../` nem `./`); subpath imports `#src/*`, `#test/*`... no `package.json` de cada workspace | Renomear ou mover arquivos não quebra imports; `#` é o prefixo exigido pelo Node (`$` foi considerado e não é aceito) |
| Overlays (F07, 11/10/2026) | `Dialog`, `ConfirmDialog` e `Drawer` sobre o `Modal` do MUI; `Popover`, `Menu` e `ContextMenu` sobre `Popover`/`Menu`; `Tooltip` sobre `Tooltip`; `Alert` e toasts em markup próprio. Markup, visual e API são da biblioteca; nenhuma prop ou classe do MUI faz parte da API pública | O MUI resolve o que é difícil de acertar (trap e restauração de foco, scroll lock, `aria-hidden` no resto da página, empilhamento de overlays aninhados, posicionamento e navegação de menu) |
| Clique fora (F07, 11/10/2026) | Desligado por padrão em `Dialog` e `Drawer` (`closeOnOutsideClick`), ligado em `Popover`, `Menu` e `ContextMenu`, nunca em `ConfirmDialog`; o clique só conta se começar e terminar no scrim | Evita perda de dados em overlays que costumam ter formulários |
| Toasts (F07, 11/10/2026) | `ToastProvider` + `useToast` próprios: anúncio por duas live regions que existem antes do toast (polite; assertive para `warning`/`error`), uma vez, quando o toast fica visível; mesmo texto ou mesmo `id` atualiza em vez de empilhar; `error` persiste até ser dispensado, mínimo de 5 s (10 s com ação), pausa com ponteiro/foco/página oculta; atalho F8 | Anúncios sem repetição e tempo ajustável (WCAG 2.2.1); erros não somem antes de serem lidos |
| Camadas (F07, 11/10/2026) | Tokens `layer.*` (`z-index` em passos de 100: sticky 1100, drawer 1200, dialog 1300, popover 1400, toast 1500, tooltip 1600) e `backdrop.scrim`, também mapeados para `theme.zIndex` do MUI; `Portal` público | O consumidor empilha camadas próprias sem conhecer os valores do MUI; menus abertos dentro de dialogs ficam por cima |
| Tooltip (F07, 11/10/2026) | Só texto (`content: string`); descreve o gatilho (`aria-describedby`) e nunca o nomeia; um gatilho sem nome próprio é reportado no console | Tooltip nunca é a única fonte de informação necessária nem prende o foco |
| Subpath `layout` (F08, 11/10/2026) | Novo subpath público `@midnight-indigo/ui/layout` com `Container`, `Stack`, `Grid`/`GridItem` e `useBreakpoint`, separado de `navigation` e de `dashboard`; também reexportado pela raiz | Primitivas de layout servem qualquer aplicação e não devem exigir o dashboard nem a navegação |
| Breakpoints (F08, 11/10/2026) | Cinco classes de janela, mobile first: `compact` 0, `medium` 600, `expanded` 840, `large` 1200, `extraLarge` 1600 px, exportadas por `@midnight-indigo/ui/tokens` (valores puros, não CSS variables); media queries em `em`; mapeadas para `xs`…`xl` do tema MUI. Props responsivas (`{ compact, medium, ... }`) viram CSS no servidor; `useBreakpoint` só para comportamento | Media queries não leem custom properties; `em` acompanha o tamanho de texto do usuário; layout correto no primeiro paint, sem depender de hidratação |
| Links do host (F08, 11/10/2026) | `NavigationProvider` recebe o componente de link do framework (`next/link`, adaptador do React Router) e todos os links internos da biblioteca renderizam por ele; sem provider, `<a>` simples. Next.js não é dependência nem peer da `ui` | Navegação no cliente sem acoplar a biblioteca a um framework |
| Tabs × navegação (F08, 11/10/2026) | `Tabs` (padrão WAI-ARIA, botões que trocam painéis da mesma página) e `TabNavigation` (lista de links com `aria-current`, cada aba uma URL) são componentes distintos com o mesmo visual | A semântica acompanha o que acontece: link, ação ou tab |
| Sidebar (F08, 11/10/2026) | A partir de `permanentFrom` (`expanded`), coluna de 16 rem que recolhe para rail de 4,5 rem (nomes mantidos, tooltip só repete); abaixo, o mesmo conteúdo num `Drawer` modal aberto por `SidebarMenuButton`. Nada depende de hover | Navegação utilizável por teclado e em viewport pequena em todos os estados |
| Tabelas (F09, 12/10/2026) | Markup próprio sobre `<table>` nativo (`Table` + primitivas) e um `DataTable` configurado por colunas; nenhuma biblioteca de grid (MUI X Data Grid Pro/Premium são pagos; o `@mui/x-data-grid` community é MIT, mas não é dependência). Sem `role="grid"`: interativos são só os botões de ordenação, a paginação e o conteúdo das células | Semântica de tabela do HTML; API e visual da biblioteca; navegação por célula só faz sentido com edição, fora desta entrega |
| Processamento de dados (F09, 12/10/2026) | `DataTable` processa no cliente (ordenação por `Intl.Collator`, filtro sem caixa/acento com índice pré-calculado e `useDeferredValue`, paginação) até ~10 000 linhas, com benchmark em CI (10k linhas: ordenar < 250 ms, filtrar < 25 ms; ampliado no F17 para 100k e 1M linhas e para o navegador); acima disso, `processing="server"`: a tabela só renderiza a página recebida e reporta ordenação/página. Só a página atual vai para o DOM | Não fingir que uma tabela visual resolve grande volume; virtualização, seleção, multi-sort, filtros por coluna e header fixo ficam documentados como fora da primeira entrega |
| Anúncios de dados (F09, 12/10/2026) | Mudanças de ordenação, página e filtro são anunciadas por uma região `role="status"` (vazia até a primeira interação); `aria-sort` só na coluna ordenada; `aria-rowcount`/`aria-rowindex` quando há paginação; loading com `aria-busy`, erro com `role="alert"`, vazio como conteúdo estático. Todo texto vem de `labels` | Estado perceptível por tecnologia assistiva sem anúncios repetidos; textos traduzíveis até o provider de i18n (F11) |
| Formatação de JSX (F09, 12/10/2026) | Filhos JSX seguem a regra dos statements: linha em branco antes e depois de filho multilinha, nenhuma entre filhos de uma linha; conteúdo inline (texto misturado com elementos) fica como escrito. Regra local `jsx-children-spacing` no lugar de `@stylistic/jsx-newline` | Mesma leitura em TS e TSX; aplicada ao repositório inteiro com `--fix` |
| Testes no navegador (F17, 12/10/2026) | Workspace `fixtures/browser` com Playwright (Chromium): E2E, axe-core com contraste e regressão visual do starter servido em produção, e uma app Vite de cenários para performance. Baselines visuais por sistema operacional; o CI compara o de Linux, regenerado pelo workflow *Update visual baselines* (label `update-visual-baselines` no PR, ou execução manual). Qualquer erro ou aviso no console reprova o teste | O jsdom não faz layout nem pinta: hidratação, contraste, aparência e tempo só se verificam num navegador |
| Performance com grandes volumes (F17, 12/10/2026) | Em jsdom, contagens (tamanho do DOM, chamadas, commits do React por interação), nunca tempo; no navegador, latência de interação pela Event Timing API (base do INP) abaixo de 200 ms e renderização com orçamento de ~3× o medido. Arquivos `*.performance.test.ts(x)` em série; `PERFORMANCE_BUDGET_FACTOR` escala os orçamentos | O build de desenvolvimento do React e do Emotion esconde o custo real; contagens não oscilam com a máquina e pegam regressões de complexidade |
| Limite de opções do Combobox (F17, 12/10/2026) | `Combobox` renderiza no máximo `maxVisibleOptions` correspondências (padrão 100) e mostra e anuncia `labels.moreOptions(shown, total)` | 10 000 `<li>` levavam ~800 ms para abrir; virtualizar complicaria o `aria-activedescendant` do `useAutocomplete` |
| Revalidação e ponteiro (F17, 12/10/2026) | Quando um `pointerdown` tira o foco de um campo, o `Form` revalida só depois do `pointerup` | Mensagens mudando entre pressionar e soltar deslocavam o layout e o clique se perdia (o checkbox não marcava) |
| Audit de licenças (F17, 12/10/2026) | `pnpm check:licenses` aceita MIT, ISC, 0BSD, BSD-2/3, Apache-2.0 e BlueOak nas dependências de produção da fixture de consumidor e do starter; exceções nominais: OFL-1.1 (`@fontsource-variable/geist`) e CC-BY-4.0 (`caniuse-lite`, dados) | Código MIT e gratuito; ferramentas de desenvolvimento não chegam ao usuário |
| Internacionalização (F11, 13/10/2026) | `i18next` + `react-i18next` como peers opcionais só do subpath `@midnight-indigo/ui/i18n`: `I18nProvider` (locale, fallback, resources estáticos e `loadMessages` dinâmico, `timeZone`, `currency`), `useI18n`, `useFormatters`, `createI18n` e `createFormatters`. Uma instância por provider/chamada, nunca a global. Os componentes leem seus textos de um contexto interno sem dependência (prop `labels` > provider > default em inglês); a biblioteca publica o namespace `midnight-indigo` em pt-BR e en-US. Chaves sempre camelCase: `pluralSeparator` e `contextSeparator` = `.`, plurais e contextos como objetos aninhados (`count: { one, other }`). Locale, fuso e moeda nunca são inferidos um do outro nem do runtime; formatar data sem fuso ou moeda sem código lança erro | Ecossistema maduro (plurais por `Intl.PluralRules`, contexto, namespaces, backends) sem tornar `forms`, `feedback` etc. dependentes dele; mesma saída no servidor e no navegador |
| Tipografia oficial (D02, 13/10/2026) | [Geist Sans](https://vercel.com/font) substitui a Inter provisória: token `fontFamily.sans` = `'Geist Variable', Geist, ui-sans-serif, system-ui, ...`; o starter self-hosta `@fontsource-variable/geist` (OFL-1.1, pesos 100–900) | Decisão final após pesquisa; mesma arquitetura (biblioteca sem arquivo de fonte, nenhuma requisição externa), só mudam o token e o pacote do starter |
| Dashboard (F12, 14/10/2026) | O subpath `@midnight-indigo/ui/dashboard` só compõe os outros: `DashboardLayout` (skip link, `Sidebar` sticky com variantes `collapsible`/`expanded`/`rail`, top bar com menu e marca abaixo do breakpoint, `main` focável), `PageHeader`, `FilterBar` (`form role="search"`), `KpiGrid` (lista de `StatCard`) e `DashboardPanel` (`section` nomeada, com `toolbar` e `footer`). Navegação, marca, top bar, breadcrumbs e conteúdo são slots/dados do consumidor; links pelo `NavigationProvider`. Gráficos entram como filhos, nunca importados: o subpath não alcança `charts`. Novo `collapsible` no `Sidebar` para as variantes fixas. Dados e API de demonstração ficam no starter (`src/dashboard/`), nunca no pacote | Opt-in e sem acoplamento: trocar links, conteúdo, marca e paleta não exige fork, e quem não usa o dashboard não carrega nada dele |
| Motor de gráficos (F10, 13/10/2026) | [Apache ECharts](https://echarts.apache.org/) 6.1 (Apache-2.0; dependências zrender BSD-3-Clause e tslib 0BSD) como `optional peerDependency` usada só pelo subpath `@midnight-indigo/ui/charts`, atrás de um adaptador (`charts/chart-engine`, único módulo que importa o motor), carregado por `import()` dinâmico quando o primeiro `Chart` monta. Registra só line, bar, pie e gauge com grid, tooltip, legend e dataZoom, renderers canvas (padrão) e SVG. API: factories tipadas (`createLineChart`, `createAreaChart`, `createBarChart`, `createComposedChart`, `createPieChart`, `createGaugeChart`) que validam, preenchem defaults e congelam uma definição independente do motor, desenhada por `<Chart chart={...}>`; a forma `<Chart type="line" ...>` proposta no contrato foi descartada (um único caminho, com inferência pelos factories). Legenda, zoom e tabela de dados são HTML (botões); setas percorrem os pontos com anúncio em `role="status"`; resumo textual gerado; série diferenciada por cor, marcador, traço e padrão | Motor maduro, modular e de licença permissiva; ~203 kB gzip num chunk à parte, baixado só por quem usa gráficos; a acessibilidade não depende do canvas nem das opções ARIA do motor |
| Bundle budgets (F16, 14/10/2026) | `bundle-budgets.json` guarda, em bytes gzip, baseline e orçamento (baseline + 10%) do JS inicial e sob demanda de cada entrada pública (empacotada pelo Vite a partir do output compilado, peers externos, ECharts incluído) e de cada rota do starter (scripts do HTML de `next start`, tudo incluído). `pnpm check:bundle` roda no job `check`, publica gzip e brotli no resumo do job e reprova orçamento estourado, entrada sem orçamento e motor de gráficos em JS inicial. Aumentar orçamento só com `--update` num PR que explica o crescimento | Orçamentos a partir de medição real, não de intuição; a raiz não pode crescer em silêncio nem puxar o motor |
| Estabilidade do tema (F16, 14/10/2026) | `UiProvider` mantém o objeto de tema anterior enquanto o novo for igual (comparado pelo JSON, já que o tema é dado puro) | `theme={createUiTheme(config)}` inline custava ~20× num re-render com 600 componentes; memoização só onde a medição mostrou custo |
| Recursos no unmount (F16, 14/10/2026) | Todo listener de `window`/`document`/media query, observer, interval, timer e instância do motor é liberado no unmount, também com overlay aberto ou espera pendente; um teste monta os componentes que os usam, interage, desmonta e compara com o estado inicial | Rotas, abas e dialogs montam e desmontam repetidamente; um vazamento acumula trabalho em cada evento |

## Propostas de implementação

- Monorepo `pnpm`, com `packages/ui` como único pacote npm publicável, exports explícitos por subpath e apps/templates não publicados como pacotes da biblioteca.
- Next.js App Router para o starter e a documentação.
- Apache ECharts como motor de gráficos: decidido no F10 ([D04](#d04-motor-de-gráficos)).
- React Hook Form como integração opcional, não requisito do pacote base.
- Vitest, Testing Library, Playwright e axe-core para a estratégia de testes.

## Decisões que permanecem abertas

### D01. Disponibilidade do namespace npm

**Decisão provisória confirmada:** marca `Midnight Indigo: UI`; pacote npm principal `@midnight-indigo/ui`; subpaths públicos no formato `@midnight-indigo/ui/charts`, `@midnight-indigo/ui/dashboard`, `@midnight-indigo/ui/forms` e equivalentes.

**Pendente antes do release:** confirmar que a conta/organização controla o scope `@midnight-indigo`, verificar disponibilidade e ajustar o repositório GitHub para `midnight-indigo-ui`. Se o scope não estiver disponível, registrar a alternativa antes de mudar os contratos/documentos.

### D02. Tipografia oficial

**Decidida (13/10/2026):** [Geist Sans](https://vercel.com/font), self-hosted pela aplicação, com fallback para fontes do sistema. Substitui a Inter, escolha provisória do F04 (11/10/2026). Detalhes em [`packages/ui/docs/foundations.md`](https://github.com/DigUu-RL/midnight-indigo-ui/blob/main/packages/ui/docs/foundations.md).

- A biblioteca não distribui arquivo de fonte nem faz requisições: o token `fontFamily.sans` é `'Geist Variable', Geist, ui-sans-serif, system-ui, ...`, e `fontFamily.mono` usa só fontes do sistema.
- O starter instala `@fontsource-variable/geist` (um arquivo variável por subset, pesos 100–900) e importa no layout raiz; o bundler serve os arquivos da própria origem. `next/font/local` com os mesmos arquivos também serve. O pacote `geist` da Vercel (`geist/font/sans`) não foi usado porque o `next/font` gera um nome de família com hash, que não casa com o token.
- Licença: SIL Open Font License 1.1 — permite empacotar, hospedar e redistribuir com software, inclusive comercial; não permite vender a fonte isolada nem manter o nome Geist numa versão modificada. Compatível com o MIT do código.
- Verificado por teste no starter: nenhum host do Google Fonts no HTML, existe `@font-face` de `Geist Variable`, todos apontam para a mesma origem e o arquivo responde `font/woff2`.

### D03. Estratégia final de styling e Next.js

Prototipar o motor de estilos recomendado pela versão selecionada do MUI e sua integração de cache no App Router. Revalidar Emotion/integração oficial, renderização em streaming, CSS no servidor, hidratação e compatibilidade com a versão de React adotada.

**Escolha provisória (F03, 11/10/2026):** React 19.3 + MUI 9.5 com Emotion 11 + Next.js 16.4 (Turbopack). Detalhes em [`packages/ui/docs/theme.md`](https://github.com/DigUu-RL/midnight-indigo-ui/blob/main/packages/ui/docs/theme.md).

- Os tokens chegam aos componentes como CSS custom properties (`--mi-*`). O `UiProvider` (`'use client'`) as injeta num `<style href precedence>` hoistable do React 19, que vai para o `<head>` do primeiro flush e é deduplicado no streaming, em providers aninhados e na hidratação. Por isso o tema não depende do Emotion.
- Os estilos do MUI (Emotion) são coletados no servidor por `AppRouterCacheProvider` de `@mui/material-nextjs/v16-appRouter`, que a **aplicação** coloca em volta do `UiProvider`. A biblioteca não depende de Next.js.
- O tema (`UiTheme`) é dado puro e congelado, então um Server Component pode criá-lo e passá-lo ao provider. O tema do MUI é criado dentro do provider (`toMuiTheme`) e não faz parte da API pública padrão.
- Os stylesheets usam cascade layers, em ordem crescente de prioridade: `midnight-indigo.defaults` (`styles.css`), `midnight-indigo.theme` (provider) e o CSS da aplicação sem layer. Isso independe da ordem de carregamento.
- O build `unbundle` do tsdown preserva a diretiva `'use client'` por arquivo, e um teste da fixture de consumidor garante isso.
- Verificado por teste no starter, que serve o build de produção: tema e estilos do MUI no `<head>` do primeiro flush, fundo do canvas renderizado no servidor (sem flash), chunk de `Suspense` chegando depois do shell e nenhum CSS duplicado. A hidratação foi verificada com `hydrateRoot` no jsdom.

Ainda falta validar: hidratação e navegação num navegador real (Playwright, F17) e temas diferentes em providers aninhados, que ainda não são suportados porque o tema é declarado em `:root`.

### D04. Motor de gráficos

**Decidida (F10, 13/10/2026):** Apache ECharts 6.1, depois do protótipo pedido aqui. Detalhes em [`packages/ui/docs/charts.md`](https://github.com/DigUu-RL/midnight-indigo-ui/blob/main/packages/ui/docs/charts.md) e no [[Contrato de gráficos|Contrato-de-gráficos]].

- **Licença:** `echarts` Apache-2.0, `zrender` BSD-3-Clause, `tslib` 0BSD, todas na lista do `pnpm check:licenses`. Nenhum plugin de terceiros.
- **Modularidade e bundle:** imports por `echarts/core`, `echarts/charts`, `echarts/components` e `echarts/renderers`, só com o que as factories usam. No build Vite da suíte de navegador o motor fica num chunk próprio de ~605 kB (203 kB gzip, 171 kB brotli), fora do chunk inicial; sem o renderer SVG seriam só 8 kB gzip a menos, então os dois ficam. A entrada `charts` não importa o motor (prova na fixture de consumidor); nenhum outro subpath alcança `charts`.
- **Datasets grandes:** amostragem LTTB nas linhas e `dataZoom` com `filterMode: 'filter'`: 100 000 pontos × 3 séries desenhados em ~0,7 s; com 10 000 pontos, teclado, legenda e zoom em ~100 ms.
- **Acessibilidade:** o ECharts não tem navegação por teclado e o canvas é opaco para leitores de tela; a biblioteca esconde o desenho e oferece resumo, anúncios, botões e tabela de dados. O decal (padrão de preenchimento) funciona via `itemStyle.decal` sem o componente ARIA.
- **Achados do protótipo no ECharts 6:** `decal: 'none'` quebra o pipeline de estilo (a propriedade é omitida); `grid.containLabel` exige `LegacyGridContainLabel` (substituído pelo `outerBounds` padrão); `showTip` por `dataIndex` falha em série amostrada (o tooltip é posicionado pelo pixel da categoria); `axisPointer.triggerEmphasis` precisa ficar no eixo, senão cada movimento redesenha todas as séries.
- **Manutenção:** projeto da Apache Software Foundation, release 6.1 em maio de 2026; trocar de motor exige só um novo adaptador e um novo tradutor de opção (`chart-option`), sem mudar as factories nem o `Chart`.

### D05. Exposição pública dos tokens

Decisão: tokens serão exportados por `@midnight-indigo/ui/tokens` e consumidos internamente pelos demais subpaths. Não haverá pacote npm independente de tokens na estratégia inicial. Reavaliar apenas se houver evidência real de que esse domínio precisa de ciclo de versão ou dependências próprias.

### D06. Estratégia de build

Escolher ferramenta de build após uma prova de conceito que publique ESM e declarations, preserve CSS e assets, suporte exports por subpath e valide tree-shaking no consumidor. Evitar escolher a ferramenta somente por popularidade. O artefato publicável inicial será um único pacote com vários pontos de entrada.

**Escolha provisória (F01, 11/10/2026):** tsdown 0.23 (rolldown), `unbundle`, ESM-only, declarations por entrada. Já validado: ESM + `.d.ts` por subpath, CSS copiado, publint `--strict`, attw e consumo via `NodeNext`/`Bundler`. Ainda falta validar: tree-shaking no bundle de um consumidor real e CSS/assets gerados a partir de tokens (F02/F16). Até lá, a decisão continua aberta.

### D07. Fonte de ícones

Comparar `@mui/icons-material` com uma alternativa modular. Verificar bundle gerado, semântica dos ícones, APIs de import e compatibilidade de licença.

**Situação após o F04 (11/10/2026):** continua aberta. O F04 entregou só o primitivo, independente de set: `Icon` (SVG inline, `currentColor`, tamanhos `iconSize`) e `iconAccessibilityProps`, cujo tipo exige `label` (funcional) **ou** `decorative`. Qualquer set escolhido depois se encaixa nessa regra. A estratégia de import é do F05.

**Estratégia de uso definida no F05 (11/10/2026):** os componentes recebem ícones por slots (`startIcon`/`endIcon` do `Button`, `children` do `IconButton`, `icon` do `Chip`, `avatar`/`action` do `CardHeader`) e não dependem de nenhum set. Ícones em slots são decorativos, porque o controle já tem nome (texto do `Button` ou `label` obrigatório do `IconButton`). Os poucos glifos desenhados pelos próprios componentes (check, fechar, chevrons) são traços simples feitos para a biblioteca, sem licença de terceiros. Detalhes em [`packages/ui/docs/components.md`](https://github.com/DigUu-RL/midnight-indigo-ui/blob/main/packages/ui/docs/components.md#slots-and-icons). A escolha do set recomendado continua aberta.

### D08. Limites de suporte

Definir versões mínimas de Node.js, React, navegadores e assistive technologies antes do release beta. A baseline de pesquisa não equivale a uma política de suporte.

## Baseline de versões consultada

Em 8 de outubro de 2026, as fontes oficiais apontam React 19.3, Next.js 16.4 e Material UI 9 como versões atuais relevantes. Essa informação deve ser novamente verificada no início da implementação e na preparação de cada release; patch versions e a compatibilidade entre todas as dependências devem ser confirmadas por build e testes.
