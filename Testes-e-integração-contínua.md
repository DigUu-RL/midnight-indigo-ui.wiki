# Testes e integração contínua

Estratégia de testes do monorepo (F17, [#18](https://github.com/DigUu-RL/midnight-indigo-ui/issues/18)): o que cada camada garante, quais comandos rodam cada uma e como reproduzir localmente uma falha do CI.

## Camadas

| Camada | Onde | Ferramentas | O que garante |
| --- | --- | --- | --- |
| Unidade e comportamento | `packages/ui/src/**/index.test.tsx` | Vitest (pool `vmThreads`: cada arquivo num contexto de VM dentro de uma thread, um terço do tempo do pool padrão; os testes de streaming no servidor, que precisam do `ReadableStream` do Node, ficam no projeto `node-streams`), Testing Library, user-event, jsdom | Comportamento observável por teclado e ponteiro, estados, textos traduzíveis, CSS gerado |
| Acessibilidade em jsdom | os mesmos testes (`expectNoAxeViolations`) | axe-core | Papéis, nomes e atributos ARIA de cada componente (sem contraste: o jsdom não pinta) |
| Performance em Node | `packages/ui/src/**/*.performance.test.ts(x)` | Vitest (arquivos em série) | Trabalho limitado pela página e não pelos dados (contagens) e orçamentos de tempo do processamento de linhas |
| Exports e artefato | `packages/ui/test/exports-map.test.ts`, `fixtures/consumer` | Vitest, `node:test`, `tsc` | Lista pública de subpaths, tipos do output compilado, grafo de imports (botão não carrega charts nem dashboard; dashboard não carrega charts), tarball do `pnpm pack` |
| Pacote | `pnpm check:package` | publint, attw | `exports`, `types` e formato ESM do pacote publicado |
| Renderização no servidor | `templates/nextjs-starter/test` | `node:test` sobre `next start` | HTML inicial, CSS no `<head>`, streaming, sem duplicação de estilos nem flash; cada página nos dois idiomas (`<html lang>`, título e `h1` traduzidos, nenhuma chave de mensagem sem tradução, link para a mesma página no outro idioma); redirecionamentos do proxy (`Accept-Language`, cookie, caminho e query mantidos); 404 traduzida e estilizada; shell da visão geral e cenário pela URL; mesmas chaves em `en-us.json` e `pt-br.json` |
| Explorador de componentes | `templates/nextjs-starter/test/explorer.test.ts`, `explorer-pages.test.ts`; axe em `fixtures/browser/test/starter/accessibility.test.ts`; playground em `fixtures/browser/test/starter/explorer.test.ts` | `node:test`, compilador do TypeScript, `next start`, Playwright | Catálogo coerente com a API gerada; textos de cada componente, exemplo e nota nos dois idiomas; exemplos importam só `@midnight-indigo/ui/*` e React; `component-api.json` igual ao que o gerador produz do build atual (rode `node scripts/generate-explorer-api.ts` no starter); tradução pt-BR de cada prop descrita, a partir do texto inglês atual; snippet do playground compila para cada valor de cada controle, com as amostras dos `slots`; textos e props das `parts` nos dois idiomas; amostra renderizada igual ao código do snippet; páginas servidas com importação, variantes, código de cada exemplo igual ao arquivo, props traduzidas, sumário e nenhum realçador no JS do navegador; axe em um teste por página do explorador, depois de as tabelas de props que transbordam virarem regiões focáveis (o que só acontece após a hidratação); amostras de objeto e de lista de elementos renderizadas e escritas no snippet; funções de amostra vindas do módulo cliente renderizadas no servidor, com as declarações no snippet; snippet com declarações e imports de tipo escritos uma vez; parte sem props com a frase em vez da tabela; valores de `enum` na ordem da biblioteca e tipos juntados dos membros de uma união; no navegador, um controle muda o componente e o código, um texto obrigatório em branco mantém o valor inicial com uma mensagem de erro, e o filtro do playground do `DataTable` filtra as linhas com as colunas de amostra; snippet de um modal com o botão e o estado de `open`, e as props de fechamento existindo na API; campos dos `types` gerados e com textos nos dois idiomas; página de um modal sem grade, com o botão no playground e o estado no código; página do `Menu` com a tabela `Fields of MenuItemOption` e o `import type`; no navegador, o `Dialog` do playground abre pelo botão com as props escolhidas e fecha no Escape devolvendo o foco, o `ConfirmDialog` fecha pelos dois botões, o `Menu` abre com os itens de amostra e o `ContextMenu` abre pelo teclado (Shift+F10) com o rótulo escolhido; a rota de cada subpath só alcança o playground e os exemplos daquele subpath (manifesto de referências de cliente do build), `routePathOf`/`publicPathOf` (`explorer-routes.test.ts`), o link de idioma da página usa o caminho público, e no navegador a navegação leva de `Chip` a `Dialog` (outro subpath, outra rota) na URL pública, com o link atual marcado e sem erro de hidratação; um campo do playground mantém o texto digitado quando as props mudam (o `error` escolhido o torna `aria-invalid` e o descreve), e a página do `NumberField` escreve no snippet os números do catálogo como expressões; a página do `CheckboxGroup` marca os valores de amostra, declara as opções e escreve o `defaultValue` como array no snippet; no navegador, o controle `indeterminate` mostra o traço da `Checkbox` do playground (propriedade do DOM) e o `Combobox` do playground filtra as opções de amostra e escolhe uma pelo teclado; a página do `FormField` renderiza o controle da função cliente e o escreve no snippet, e a do `ErrorSummary` escreve `focusKey={null}`; no navegador, o `Form` do playground foca o resumo num envio vazio e anuncia o `successMessage` escolhido num envio válido; exemplos podem importar também `date-fns/locale/*`; um subpath aninhado tem rota `forms-date-pickers` (`routeSegmentOf`); no navegador, o `DatePicker` da página pt-BR mostra a data de amostra em `dd/mm/aaaa`, abre o painel com o foco no campo e aplica um dia escolhido, o `DateRangePicker` escolhe as pontas em dois meses e preenche os dois campos, e o axe passa com o painel e a lista de anos abertos |
| Seletores de data e horário | `packages/ui/src/forms/date-pickers/**/*.test.ts(x)` | Vitest (jsdom), Testing Library, user-event com relógio falso | Máscara, ordem das partes e relógio pelo locale; texto só vira valor quando completo e real (`31/02` não); dias excluídos por limites, passado, futuro e `shouldDisableDate`; seleção de intervalo, `maxDays` e períodos predefinidos; nomes curtos dos dias que cabem na coluna (`seg`, `ter`); painel aberto pelo clique sem tirar o foco do campo, Aplicar/Cancelar/Esc; teclado da grade (setas, Page Up/Down) atravessando meses; lista de anos virtualizada que cresce no fim; deslizamento na direção da navegação; listas de horário com passo e limites. Os testes consultam os dias pelo `aria-label` (`getByLabelText`), não por papel: o `getByRole` com nome varre o papel e a visibilidade de cada um dos ~100 botões do painel, e sob a carga paralela do `pnpm check` passava dos 5 s |
| E2E do starter | `fixtures/browser/test/starter` | Playwright (Chromium) | Cada página nos dois idiomas aberta direto e recarregada (hidratação sem erros) e com axe; navegação no cliente pela sidebar e pelos breadcrumbs; troca de idioma que mantém a página e é lembrada; pedidos (filtros, estado vazio, ordenação, páginas), formulário de cliente (erros do servidor traduzidos, toast, reset), editor de paleta (prévia isolada, contraste, cor inválida, copiar e baixar o `theme.json`), relatórios (gráficos lazy, tabela de dados), 404; visão geral (skip link, teclado, rail, filtros, cenários loading/empty/error, drawer, sem rolagem horizontal a 390 px); galeria de componentes (formulário, overlays, navegação, tabela). Qualquer erro ou aviso no console reprova o teste, salvo os declarados em `expectedConsoleMessages` (o 404 do próprio documento) |
| Componentes no navegador | `fixtures/browser/test/components` + app de cenários | Playwright (Chromium) | Componentes que o jsdom não exercita, como os gráficos desenhados pelo motor real: teclado, toque, redimensionamento e axe com contraste |
| Acessibilidade no navegador | `fixtures/browser/test/starter` (`accessibility`, `pages`, `dashboard`, `appearance`, `reports`) | axe-core (WCAG 2.2 A/AA) | Página renderizada e pintada, **contraste incluído**: cada página da aplicação nos dois idiomas, a 404, a galeria com overlays abertos e no celular |
| Regressão visual | `fixtures/browser/test/visual` | Playwright `toHaveScreenshot` | Cada seção da galeria de componentes (tokens, tipografia, componentes, formulário, overlays, navegação, dados) e estados após interação; a visão geral em desktop, rail, erro e celular; pedidos, relatórios, formulário de cliente (com erros), editor de paleta e a 404 em português (canvas dos gráficos mascarados) |
| Estilos nativos | `fixtures/browser/test/native` + cenário `?scenario=native` | Playwright em Chromium (canal `chromium`, com barras de rolagem), Firefox e WebKit (projetos `native-*`) | Screenshots da página, de um contêiner rolável, dos controles nativos e da seleção com foco; autofill real no Chromium (`Autofill.trigger` do DevTools) com o interior dos campos idêntico antes e depois; axe com contraste; `forced-colors` emulado; `?baseline=false` sem estilo global. Regressão "zero estilo do navegador" (F43): um catálogo com todos os tipos de `input`, os demais controles, os estados de campo e os elementos de conteúdo, coberto por uma lista conferida no teste; uma varredura falha se qualquer controle da página tiver `appearance` diferente de `none`; screenshots do catálogo, dos estados (com hover e foco) e do conteúdo. Firefox headless esconde e WebKit sobrepõe as barras: lá valem o `scrollbar-color` computado e os pseudo-elementos interpretados (F20) |
| Performance no navegador | `fixtures/browser/test/performance` + app de cenários (`fixtures/browser/src`) | Playwright, Event Timing API | Latência de interação (como o INP) e tempo de renderização com grandes volumes, no build de produção |
| Recursos no unmount | `packages/ui/test/unmount-cleanup.test.tsx` | Vitest, jsdom, `test/resource-tracker.ts` | Montar, abrir, focar e desmontar dezenas de componentes (formulário, tabela, gráficos, toasts, overlays, dashboard) devolve todo listener de `window`/`document`, listener de media query, observer (`Resize`/`Intersection`/`Mutation`), interval e frame de animação |
| Bundle budgets | `scripts/check-bundle-size.ts` + `bundle-budgets.json` | Vite (rolldown), zlib | JS inicial e sob demanda (gzip e brotli) de cada entrada pública e de cada rota do starter abaixo do orçamento; o motor de gráficos nunca no JS inicial |
| Licenças | `scripts/check-licenses.ts`, regras em `scripts/license-policy.ts` (testadas em `license-policy.test.ts`) | `pnpm licenses` | Dependências de produção do que distribuímos com licença permissiva; os sets `@iconify-json/*` aceitam também CC0-1.0, Unlicense, OFL-1.1 e CC-BY-4.0, e um set GPL ou CC-BY-SA reprova (F19) |
| Ícones | `packages/ui/src/icons`, `src/shared/glyphs`, `templates/nextjs-starter/test/icon-browser.test.ts` | Vitest, `node:test` | Renderização no servidor sem requisição, tipo que exige `label` ou `decorative`, aliases e transformações, ids únicos, slots (Button, IconButton, Alert, Toast, Chip, Tabs, prefixo de campo); glifos iguais ao Tabler instalado; cada set listado é dependência e está nos `ICON-NOTICES`; busca, filtros, detalhe e atribuição servidos pelo build |
| Starter gerado | `templates/nextjs-starter/scripts/check-generated-starter.ts` (`pnpm check:starter`) e `test/create-starter.test.ts` | pnpm, `next build`/`next start` | Uma cópia gerada fora do monorepo (`pnpm create:starter --pack`) instala, faz o build e serve cada página nos dois idiomas; a cópia não tem arquivos do repositório nem versões `workspace:`/`catalog:`, e o tsconfig não estende o do monorepo. Um teste do starter também reprova imports fora dos subpaths públicos |

Os testes exercitam comportamento real; snapshots ficam restritos às regras de CSS dos estados e às imagens da regressão visual, que mudam só por intenção.

## Comandos

| Comando | O que roda |
| --- | --- |
| `pnpm build` | Pacote, starter e app de cenários. **Rode antes** dos testes de artefato, do starter e do navegador |
| `pnpm test` | Unidade, comportamento, exports, fixture de consumidor (inclui o tarball) e SSR do starter |
| `pnpm test:performance` | Suíte de performance em Node (`packages/ui`) |
| `pnpm test:browser` | E2E, acessibilidade e visual do starter e componentes no navegador; depois performance no navegador, sozinha |
| `pnpm check:licenses` | Audit de licenças |
| `pnpm update:icon-sets` | Regenera os sets de ícones do starter (dependências, `src/icons/icon-sets.ts`, `ICON-NOTICES*.md`) a partir dos metadados do Iconify; depois, `pnpm install` |
| `pnpm check:bundle` | Bundle budgets (exige `pnpm build`); `node scripts/check-bundle-size.ts --update` regrava baselines e orçamentos |
| `pnpm create:starter <pasta> [--pack]` | Gera uma cópia independente do starter (`--pack`: com o tarball do build local) |
| `pnpm check:starter` | Gera, instala (precisa do registry), faz o build e serve uma cópia do starter (exige o build da biblioteca) |
| `pnpm check` | Gate completo do job `check`: build, typecheck, lint, format, testes, performance em Node, publint/attw, limpeza de `src/`, licenças, bundle budgets. `scripts/check.ts` roda o build, depois lado a lado o lint, a cadeia typecheck → format → source → licenças → bundle e a cadeia testes → `check:package` (o `attw --pack` não empacota junto com a fixture), e por fim a performance sozinha; uma linha por etapa com o tempo, e a saída só da etapa que falhar (≈3 min, contra ≈6 min em série) |

No pacote do navegador (`pnpm --filter @midnight-indigo/browser-tests run <script>`): `test:e2e`, `test:visual` (projetos `visual` e `native-*`), `test:visual:update` e `test:performance`. Na primeira vez, instale os navegadores: `pnpm --filter @midnight-indigo/browser-tests exec playwright install chromium firefox webkit`.

## CI

`.github/workflows/ci.yml` roda em todo PR e em `main`:

- **check** (Ubuntu com Node 22 e 24, Windows com Node 24): `pnpm build`, `typecheck`, `lint`, `format:check`, `test`, `test:performance`, `check:package`, `check:source`, `check:licenses`, `check:bundle` (a tabela de tamanhos vai para o resumo do job) e a verificação de que nenhum arquivo gerado ficou fora do `.gitignore`.
- **generated starter** (Ubuntu, Node 24): build da biblioteca e `pnpm check:starter`.
- **browser** (Ubuntu; Chromium, e Firefox e WebKit para os estilos nativos): build, E2E, visual e performance no navegador. O relatório do Playwright (traces das falhas, diffs visuais e medições) é publicado como artefato `playwright-report` mesmo quando tudo passa.

## Reproduzir uma falha localmente

| Falhou no CI | Rode localmente |
| --- | --- |
| `pnpm test` | `pnpm build && pnpm test` (a fixture e o starter usam o output compilado). Um arquivo só: `pnpm --filter @midnight-indigo/ui exec vitest run src/forms/combobox` |
| `pnpm test:performance` | `pnpm test:performance`. Numa máquina mais lenta, escale todos os orçamentos: `PERFORMANCE_BUDGET_FACTOR=2 pnpm test:performance` (PowerShell: `$env:PERFORMANCE_BUDGET_FACTOR=2`) |
| E2E | `pnpm build` e `pnpm --filter @midnight-indigo/browser-tests run test:e2e`. Para ver o navegador: acrescente `-- --headed` ou `-- --ui` |
| Trace de uma falha | Baixe o artefato `playwright-report` do run e rode `pnpm --filter @midnight-indigo/browser-tests exec playwright show-trace <caminho>/trace.zip`, ou abra o relatório com `playwright show-report <pasta>` |
| Visual | Veja o diff (esperado, atual e diferença) no relatório. Mudança intencional: atualize os baselines (abaixo) |
| Performance no navegador | `pnpm build` e `pnpm --filter @midnight-indigo/browser-tests run test:performance`. As medições aparecem nas anotações de cada teste no relatório HTML |
| `check:licenses` | `pnpm check:licenses` lista pacote, versão e licença fora da lista permitida |
| `check:package` | `pnpm build && pnpm check:package` |
| generated starter | `pnpm --filter @midnight-indigo/ui run build && pnpm check:starter`; a saída mostra cada página pedida, com status e idioma. Para inspecionar a cópia: `pnpm create:starter ../aurora --pack`, `cd ../aurora`, `pnpm install`, `pnpm dev` |
| `check:bundle` | `pnpm build && pnpm check:bundle`. A saída diz qual entrada passou do orçamento e quanto; crescimento intencional: `--update` e explicação no PR (ver [Bundle budgets](#bundle-budgets)) |

Os servidores (`next start` na porta 3100 e `vite preview` na 4173) são iniciados pelo Playwright; fora do CI, um servidor já aberto nessas portas é reutilizado.

## Regressão visual

A renderização de fontes muda entre sistemas operacionais, então há um conjunto de baselines por sistema em `fixtures/browser/test/__screenshots__/<plataforma>/`. O CI compara o conjunto `linux`.

Depois de uma mudança visual **intencional**:

1. Local (seu sistema): `pnpm build` e `pnpm --filter @midnight-indigo/browser-tests run test:visual:update`; revise as imagens no diff do commit.
2. Linux: adicione o label `update-visual-baselines` ao PR (ou, para uma branch sem PR, *Actions → Update visual baselines → Run workflow*). O workflow regenera e faz commit das imagens de Linux na branch e remove o label; revise o commit e rode o CI de novo (commits feitos pelo workflow não disparam outros workflows).

Cada seção da galeria de componentes (`/gallery`) tem a própria imagem, para que uma diferença aponte o componente que mudou; as páginas da aplicação têm uma imagem cada (`visual/pages.test.ts`, `visual/dashboard.test.ts`).

## Performance

A meta é que os componentes continuem rápidos com grandes volumes de dados. Por isso o volume é testado explicitamente, em duas frentes:

- **Contagens, em jsdom** (independem da máquina): o DOM do `DataTable` tem o mesmo tamanho com 1 000 e 100 000 linhas; os textos pesquisáveis são lidos uma vez e não de novo ao ordenar, paginar ou filtrar; cada valor de ordenação é lido uma vez por ordenação; um commit do React por ordenação ou troca de página e no máximo dois por filtro; a paginação de 1 bilhão de linhas tem tantos itens quanto a de 10 páginas; o `Combobox` renderiza no máximo 100 opções com 100 000. Tempo não é medido em jsdom: React e Emotion rodam o build de desenvolvimento, cujo custo esconde o do componente.
- **Tempo, no navegador** (build de produção, Chromium): a latência de interação é medida pela Event Timing API, a mesma base do INP, da entrada até o próximo frame pintado, e deve ficar abaixo de **200 ms** (INP "bom" pelas Core Web Vitals). Renderização inicial e tempo bloqueado (long tasks) também são registrados.

Os orçamentos de tempo ficam em cerca de 3 a 4 vezes o medido num notebook de desenvolvimento: folgados para um runner compartilhado, apertados para pegar uma mudança de complexidade. A tabela abaixo traz as medições de referência (notebook, 12/10/2026).

| Cenário (navegador) | Medido |
| --- | --- |
| `DataTable`, 10 000 linhas no cliente: renderização | ~140–210 ms |
| ordenar por texto / por número | ~80–130 ms / ~32 ms |
| próxima página / digitar no filtro | ~32 ms / ~40–48 ms |
| `DataTable`, 10 000 000 linhas pelo servidor: renderização / ir à última página | ~90 ms / ~32–48 ms |
| `Combobox`, 10 000 opções: abrir / digitar | ~64 ms / ~32 ms (antes do limite de opções: ~800 ms para abrir) |
| `Combobox`, 100 000 opções: abrir / digitar | ~80 ms / ~160 ms |
| `Select` nativo, 10 000 opções: renderização | ~370–600 ms |
| `List`, 1 000 itens: renderização | ~200 ms |
| `Chart` de linha, 3 séries × 1 000 / 10 000 / 100 000 pontos (com uma barra empilhada e um donut): até o motor desenhar, download incluído (13/10/2026) | ~0,4 s / ~0,4 s / ~0,7 s (orçamentos 1,5 / 2 / 4 s) |
| `Chart`, 10 000 pontos: próximo ponto / ocultar série / zoom | ~100 ms / ~100 ms / ~100 ms |
| 200 cards × ~10 componentes (F16, 14/10/2026): renderização / digitar num campo / alternar um switch / atualizar todos os cards | ~510 ms / ~48 ms / ~40 ms / ~370 ms (orçamentos 1,5 s / 200 ms / 200 ms / 1,1 s) |
| Motor de gráficos (chunk próprio do build Vite) | ~203 kB gzip, 171 kB brotli (orçamento 260 kB gzip); chunk inicial ~128 kB gzip, sem o motor |

Processamento em Node (orçamento entre parênteses): ordenar 10 000 linhas por texto ~50 ms (250 ms); 100 000 linhas por texto ~740 ms (3 s), por número ~90 ms (400 ms); filtrar 1 000 000 linhas com índice ~75 ms (400 ms). Ordenar texto com `Intl.Collator` é o limite: ~7 s para 1 000 000 linhas, então colunas de texto grandes devem ser ordenadas no banco.

Limites documentados: `DataTable` no cliente até ~10 000 linhas (acima, `processing="server"`); `Combobox` lista no máximo `maxVisibleOptions` (padrão 100) e pede para digitar e refinar; `List` e `Select` renderizam todos os itens e não são virtualizados.

## Bundle budgets

`pnpm check:bundle` (F16, [#17](https://github.com/DigUu-RL/midnight-indigo-ui/issues/17)) mede o que uma aplicação baixa, comprimido como é servido (gzip nível 9 e brotli), e compara o gzip com `bundle-budgets.json`:

- **Cada entrada pública do pacote** é empacotada a partir do output compilado pelo Vite, como numa aplicação, com tudo o que exporta mantido. As peer dependencies (React, MUI, Emotion, i18next, ...) ficam de fora: são medidas com o starter. O ECharts entra, porque é o pacote que decide quais módulos dele carrega. JS inicial = chunk da entrada e o que ele importa; sob demanda = chunks de `import()`.
- **Um ícone importado** (F19): `IconifyIcon` com um ícone de um módulo que exporta três, empacotado com tree-shaking; reprova se os dados dos outros dois chegarem ao bundle.
- **Cada página do starter** (as seis da aplicação em `/en-us`, ícones incluídos desde o F19 — o outro idioma carrega os mesmos scripts — e `/gallery`) é servida por `next start`; o JS inicial são os scripts do HTML (Next, React, MUI e biblioteca incluídos). O motor de gráficos é medido à parte, como chunk sob demanda, e reprova se aparecer num script inicial.

Orçamento = baseline medida + 10%, arredondado para 256 bytes. Reprova também quem não tem orçamento (subpath novo) ou orçamento sem medição (subpath removido). A tabela vai para o stdout e para o resumo do job no GitHub.

Baseline (14/10/2026, gzip / brotli). No F13, as rotas do starter mudaram: a antiga `/dashboard` virou a home `/en-us` (+4 kB: o shell com as páginas, os links de idioma e as abas de cenário), e a antiga `/` virou `/gallery` (+2,5 kB):

| Entrada | JS inicial | Sob demanda |
| --- | --- | --- |
| `@midnight-indigo/ui` (raiz) | 27,0 / 24,0 kB | — |
| `/tokens` · `/theme` · `/buttons` | 6,2 · 5,6 · 4,2 kB | — |
| `/forms` · `/forms/date-pickers` · `/forms/react-hook-form` | 15,8 · 4,5 · 0,4 kB | — |
| `/feedback` · `/layout` · `/navigation` · `/data-display` | 12,2 · 3,5 · 11,1 · 13,5 kB | — |
| `/charts` | 19,0 / 17,1 kB | 203,5 / 171,3 kB (motor) |
| `/i18n` · `/dashboard` | 6,6 · 11,5 kB | — |
| starter `/en-us` (visão geral) · `/en-us/orders` · `/en-us/reports` (F13) | 291,6 / 254,7 kB · 279,9 / 244,2 kB · 285,1 / 249,1 kB | motor 207,1 / 174,8 kB |
| starter `/en-us/customers/new` · `/en-us/settings/appearance` · `/gallery` (F13) | 279,1 / 243,4 kB · 276,1 / 240,8 kB · 307,6 / 268,7 kB | — |

No F19 (15/10/2026), os glifos do Tabler somaram ~0,8 kB gzip a cada entrada que desenha glifos (raiz 27,0 → 27,8 kB) e ~2 kB a cada rota do starter (com o item **Icons** na sidebar). Entradas novas: `/icons` 4,1 / 3,7 kB; um ícone importado 4,1 / 3,6 kB (renderizador, registro e só os dados desse ícone); starter `/en-us/icons` 277,3 / 241,9 kB.

No F20 (16/10/2026), a baseline de estilos nativos (`GlobalStyles` e as regras) somou ~0,8 kB gzip a `/theme` (5,6 → 6,4 kB) e ~0,7 kB à raiz (27,8 → 28,5 kB); `scrollbarStyles` e `autofillStyles` ~0,4 kB a cada entrada com contêiner rolável ou campo (`/forms`, `/feedback`, `/navigation`, `/data-display`, `/charts`, `/dashboard`) e ~0,9 kB a cada rota do starter.

Crescimento intencional: `node scripts/check-bundle-size.ts --update` regrava baselines e orçamentos, e o PR explica o porquê; o diff de `bundle-budgets.json` é a revisão.

## O que os testes do navegador já encontraram

Na entrega do F13, os testes do starter encontraram e o PR corrigiu:

- **404 renderizada só no cliente**: com o root layout em `app/[locale]`, um `notFound()` numa página dinâmica caía no caminho de recuperação de erro do Next 16 (`<html id="__next_error__">` vazio e a página desenhada depois da hidratação, sem estilos no primeiro paint). A 404 agora é `app/global-not-found.tsx`, um documento completo com providers, shell e textos no idioma do caminho.
- **Prefetch trocando o idioma**: o proxy gravava o cookie de idioma a cada página visitada, e o `next/link` faz prefetch do link do outro idioma assim que ele aparece; o Next tira os cabeçalhos de prefetch antes do proxy, então não dá para distingui-los. O cookie passou a ser gravado só no clique de um link de idioma.

Na entrega do F17, a suíte de navegador encontrou e o PR corrigiu:

- **Clique perdido no formulário**: depois de um envio inválido, clicar num checkbox não o marcava. O blur do campo anterior acontece no `pointerdown`, revalidava o formulário e o resumo de erros encolhia antes do `pointerup`, então o clique caía fora do alvo. O `Form` agora espera o ponteiro ser solto para atualizar as mensagens.
- **ARIA inválido no starter**: `aria-label` num `div` sem papel (o placeholder "Loading the team"), proibido pelo ARIA; o axe no jsdom não renderizava esse trecho.
- **`Combobox` com muitas opções**: 10 000 opções levavam ~800 ms para abrir. Agora ele lista no máximo `maxVisibleOptions` (padrão 100) e anuncia "Showing 100 of N options. Type to narrow the list.".

Na entrega do F16, as medições e a auditoria de recursos encontraram e o PR corrigiu:

- **Tema recriado a cada render**: `<UiProvider theme={createUiTheme(config)}>` num componente que renderiza de novo reconstruía o tema do MUI e renderizava de novo todo componente estilizado: ~148 ms contra ~7 ms com o mesmo objeto, para 600 componentes (jsdom). O `UiProvider` agora mantém o tema anterior enquanto o novo for igual (um tema é dado puro; o JSON é a identidade).
- **Revalidação pendente depois do unmount**: o `Form` que esperava o `pointerup` para revalidar deixava dois listeners no `document` e um timer se fosse desmontado antes do ponteiro ser solto. A espera agora é cancelada no unmount e no blur seguinte.

Na entrega do F10, os testes dos gráficos com o motor real encontraram e o PR corrigiu:

- **Opções que o ECharts 6 rejeita**: `decal: 'none'` derrubava o pipeline de estilo e `grid.containLabel` exige um módulo legado; o teste do adaptador desenha cada tipo com o motor real (renderer SVG no jsdom) e reprova qualquer aviso.
- **Teclado lento com séries longas**: com 10 000 pontos, cada tecla custava ~250 ms porque o ponteiro do eixo enfatizava todas as séries (`triggerEmphasis` precisa ficar no eixo) e ocultar série ou dar zoom reenviava os 30 000 valores ao motor. Agora a visão (legenda, zoom) é enviada sozinha, linhas usam amostragem LTTB e o zoom filtra a janela: ~100 ms, e 100 000 pontos desenham em ~0,7 s em vez de ~2,6 s.
- **Tooltip errado em série amostrada**: `showTip` por índice falha quando o ponto não está na amostra; o tooltip do teclado é posicionado pelo pixel da categoria.
- **Contagens sem separador**: o texto padrão em inglês lia "2 of 10000" enquanto a mensagem i18n lia "2 of 10,000"; os defaults agora formatam números como as mensagens.
