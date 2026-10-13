# Testes e integração contínua

Estratégia de testes do monorepo (F17, [#18](https://github.com/DigUu-RL/midnight-indigo-ui/issues/18)): o que cada camada garante, quais comandos rodam cada uma e como reproduzir localmente uma falha do CI.

## Camadas

| Camada | Onde | Ferramentas | O que garante |
| --- | --- | --- | --- |
| Unidade e comportamento | `packages/ui/src/**/index.test.tsx` | Vitest, Testing Library, user-event, jsdom | Comportamento observável por teclado e ponteiro, estados, textos traduzíveis, CSS gerado |
| Acessibilidade em jsdom | os mesmos testes (`expectNoAxeViolations`) | axe-core | Papéis, nomes e atributos ARIA de cada componente (sem contraste: o jsdom não pinta) |
| Performance em Node | `packages/ui/src/**/*.performance.test.ts(x)` | Vitest (arquivos em série) | Trabalho limitado pela página e não pelos dados (contagens) e orçamentos de tempo do processamento de linhas |
| Exports e artefato | `packages/ui/test/exports-map.test.ts`, `fixtures/consumer` | Vitest, `node:test`, `tsc` | Lista pública de subpaths, tipos do output compilado, grafo de imports (botão não carrega charts), tarball do `pnpm pack` |
| Pacote | `pnpm check:package` | publint, attw | `exports`, `types` e formato ESM do pacote publicado |
| Renderização no servidor | `templates/nextjs-starter/test` | `node:test` sobre `next start` | HTML inicial, CSS no `<head>`, streaming, sem duplicação de estilos nem flash |
| E2E do starter | `fixtures/browser/test/starter` | Playwright (Chromium) | Hidratação sem erros, formulário, overlays, navegação, tabela, drawer no celular; qualquer erro ou aviso no console reprova o teste |
| Acessibilidade no navegador | `fixtures/browser/test/starter/accessibility.test.ts` | axe-core (WCAG 2.2 A/AA) | Página renderizada e pintada, **contraste incluído**, também com overlays abertos e no celular |
| Regressão visual | `fixtures/browser/test/visual` | Playwright `toHaveScreenshot` | Cada seção do starter (tokens, tipografia, componentes, formulário, overlays, navegação, dados) e estados após interação |
| Performance no navegador | `fixtures/browser/test/performance` + app de cenários (`fixtures/browser/src`) | Playwright, Event Timing API | Latência de interação (como o INP) e tempo de renderização com grandes volumes, no build de produção |
| Licenças | `scripts/check-licenses.ts` | `pnpm licenses` | Dependências de produção do que distribuímos com licença permissiva |

Os testes exercitam comportamento real; snapshots ficam restritos às regras de CSS dos estados e às imagens da regressão visual, que mudam só por intenção.

## Comandos

| Comando | O que roda |
| --- | --- |
| `pnpm build` | Pacote, starter e app de cenários. **Rode antes** dos testes de artefato, do starter e do navegador |
| `pnpm test` | Unidade, comportamento, exports, fixture de consumidor (inclui o tarball) e SSR do starter |
| `pnpm test:performance` | Suíte de performance em Node (`packages/ui`) |
| `pnpm test:browser` | E2E, acessibilidade e visual do starter; depois performance no navegador, sozinha |
| `pnpm check:licenses` | Audit de licenças |
| `pnpm check` | Gate completo do job `check`: build, typecheck, lint, format, testes, performance em Node, publint/attw, limpeza de `src/`, licenças |

No pacote do navegador (`pnpm --filter @midnight-indigo/browser-tests run <script>`): `test:e2e`, `test:visual`, `test:visual:update` e `test:performance`. Na primeira vez, instale o Chromium: `pnpm --filter @midnight-indigo/browser-tests exec playwright install chromium`.

## CI

`.github/workflows/ci.yml` roda em todo PR e em `main`:

- **check** (Ubuntu com Node 22 e 24, Windows com Node 24): `pnpm build`, `typecheck`, `lint`, `format:check`, `test`, `test:performance`, `check:package`, `check:source`, `check:licenses` e a verificação de que nenhum arquivo gerado ficou fora do `.gitignore`.
- **browser** (Ubuntu, Chromium): build, E2E, visual e performance no navegador. O relatório do Playwright (traces das falhas, diffs visuais e medições) é publicado como artefato `playwright-report` mesmo quando tudo passa.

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

Os servidores (`next start` na porta 3100 e `vite preview` na 4173) são iniciados pelo Playwright; fora do CI, um servidor já aberto nessas portas é reutilizado.

## Regressão visual

A renderização de fontes muda entre sistemas operacionais, então há um conjunto de baselines por sistema em `fixtures/browser/test/__screenshots__/<plataforma>/`. O CI compara o conjunto `linux`.

Depois de uma mudança visual **intencional**:

1. Local (seu sistema): `pnpm build` e `pnpm --filter @midnight-indigo/browser-tests run test:visual:update`; revise as imagens no diff do commit.
2. Linux: adicione o label `update-visual-baselines` ao PR (ou, para uma branch sem PR, *Actions → Update visual baselines → Run workflow*). O workflow regenera e faz commit das imagens de Linux na branch e remove o label; revise o commit e rode o CI de novo (commits feitos pelo workflow não disparam outros workflows).

Cada seção do starter tem a própria imagem, para que uma diferença aponte o componente que mudou.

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

Processamento em Node (orçamento entre parênteses): ordenar 10 000 linhas por texto ~50 ms (250 ms); 100 000 linhas por texto ~740 ms (3 s), por número ~90 ms (400 ms); filtrar 1 000 000 linhas com índice ~75 ms (400 ms). Ordenar texto com `Intl.Collator` é o limite: ~7 s para 1 000 000 linhas, então colunas de texto grandes devem ser ordenadas no banco.

Limites documentados: `DataTable` no cliente até ~10 000 linhas (acima, `processing="server"`); `Combobox` lista no máximo `maxVisibleOptions` (padrão 100) e pede para digitar e refinar; `List` e `Select` renderizam todos os itens e não são virtualizados.

## O que os testes do navegador já encontraram

Na entrega do F17, a suíte de navegador encontrou e o PR corrigiu:

- **Clique perdido no formulário**: depois de um envio inválido, clicar num checkbox não o marcava. O blur do campo anterior acontece no `pointerdown`, revalidava o formulário e o resumo de erros encolhia antes do `pointerup`, então o clique caía fora do alvo. O `Form` agora espera o ponteiro ser solto para atualizar as mensagens.
- **ARIA inválido no starter**: `aria-label` num `div` sem papel (o placeholder "Loading the team"), proibido pelo ARIA; o axe no jsdom não renderizava esse trecho.
- **`Combobox` com muitas opções**: 10 000 opções levavam ~800 ms para abrir. Agora ele lista no máximo `maxVisibleOptions` (padrão 100) e anuncia "Showing 100 of N options. Type to narrow the list.".
