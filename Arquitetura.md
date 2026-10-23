## 1. Estratégia de repositório

Monorepo TypeScript com `pnpm` workspaces. O produto publicará **um único pacote npm principal**, `@midnight-indigo/ui`, com entradas públicas por subpath. Charts, dashboard, i18n, tokens, formulários e demais áreas seguem a mesma convenção de importação: `@midnight-indigo/ui/...`.

A separação por domínio será mantida dentro do código-fonte, sem transformar automaticamente cada domínio em um pacote npm diferente.

```text
repo/
├── packages/
│   └── ui/                   # único pacote npm publicável
│       ├── src/
│       │   ├── tokens/       # tokens semânticos e CSS variables
│       │   ├── theme/        # tema dark-only e configuração externa
│       │   ├── buttons/      # botões e ações
│       │   ├── forms/        # inputs, selects, grupos e validação visual
│       │   ├── feedback/     # alerts, dialogs, toast, tooltip e overlays
│       │   ├── layout/       # container, stack, grid e breakpoints em uso
│       │   ├── navigation/   # links, tabs, breadcrumbs, paginação e sidebar
│       │   ├── data-display/# cards, tabelas, listas, skeletons e KPIs
│       │   ├── charts/       # factories e adaptador do motor de gráficos
│       │   ├── i18n/         # provider, traduções e locale helpers
│       │   └── dashboard/    # layouts e padrões administrativos reutilizáveis
│       └── package.json      # exports públicos explícitos por subpath
├── templates/
│   └── nextjs-starter/       # aplicação iniciadora consumindo a API pública
├── fixtures/
│   ├── consumer/             # consumidor externo simulado (testes de artefato e do tarball)
│   └── browser/              # Playwright: E2E, acessibilidade, visual e performance no navegador
├── apps/
│   ├── docs/                 # documentação interativa
│   └── playground/           # fixtures para testes manuais e visuais
├── pnpm-workspace.yaml
└── README.md
```

Turborepo permanece candidato para orquestração/cache, sujeito à prova de que agrega valor. Não criar pacotes npm separados para `charts`, `dashboard`, `i18n` ou `tokens` sem uma decisão posterior explícita de mudar a estratégia de publicação.

## 2. Nomes npm e subpaths

O nome do produto é **Midnight Indigo: UI**. O pacote npm principal pretendido é `@midnight-indigo/ui`, pendente de verificação final de disponibilidade e propriedade do namespace.

O npm não trata `@midnight-indigo/ui/charts` como um segundo pacote independente. Essa forma será um **subpath exportado** pelo pacote `@midnight-indigo/ui`, declarado no campo `exports` do `package.json`. Assim, o consumidor instala um pacote e importa a área de que precisa:

```tsx
import { Button, Card } from '@midnight-indigo/ui';
import { TextField, Select, Checkbox } from '@midnight-indigo/ui/forms';
import { createLineChart, Chart } from '@midnight-indigo/ui/charts';
import { I18nProvider, useTranslation } from '@midnight-indigo/ui/i18n';
import { DashboardLayout } from '@midnight-indigo/ui/dashboard';
import { createUiTheme, UiProvider } from '@midnight-indigo/ui/theme';
import '@midnight-indigo/ui/styles.css'; // só para páginas sem UiProvider; com ele, o tema já é injetado
```

Os subpaths públicos previstos são `./tokens`, `./theme`, `./buttons`, `./forms` (com as integrações opcionais `./forms/date-pickers` e `./forms/react-hook-form`, cujas dependências são `optional peerDependencies`), `./feedback`, `./layout` (desde o F08), `./navigation`, `./data-display`, `./charts`, `./i18n`, `./dashboard`, `./icons` (desde o F19) e `./code` (desde o F14, com a peer opcional `shiki`), além da entrada principal `.` e dos estilos públicos. A lista definitiva deve ser intencional, documentada e coberta por testes de artefato.

Isso oferece uma hierarquia consistente e imports granulares, mas implica que **todos os subpaths compartilham o mesmo pacote e ciclo de versão**. As áreas serão separáveis na API e no bundle, não instaláveis nem versionáveis de forma independente.

O `templates/nextjs-starter` é uma aplicação completa de exemplo/partida, portanto permanece um template do repositório ou artefato de scaffolding; não é um módulo importável do pacote UI. Os componentes e layouts que o compõem são importados de `@midnight-indigo/ui/dashboard` e dos demais subpaths públicos (um teste do starter reprova qualquer import fora deles). `pnpm create:starter <pasta> [--pack]` gera uma cópia independente fora do monorepo (ver **Starter Next.js (F13)** abaixo).

## 3. Direção das dependências

```text
                         ┌── tokens ──> theme ──┐
@midnight-indigo/ui ─────┼── components/forms ──┼──> dashboard subpath
                         ├── i18n               │
                         └── charts (entrypoint separado; engine opcional)

        templates/nextjs-starter consome apenas os subpaths de que precisa
```

- O pacote npm contém todos os domínios, mas a entrada raiz não deve reexportar de modo que carregue módulos pesados por efeito colateral.
- `tokens` não depende de React.
- Componentes base e formulários não importam `charts` nem o motor de gráficos.
- `charts` usa um adaptador para o motor escolhido, sem vazar tipos internos desnecessários na API pública.
- O motor de gráficos (Apache ECharts, [D04](Decisões-técnicas#d04-motor-de-gráficos)) é `optional peerDependency`: quem importa `@midnight-indigo/ui/charts` instala `echarts`. A entrada `charts` não o importa; o `Chart` carrega o adaptador `charts/chart-engine` por `import()` dinâmico, então o bundler do consumidor o separa num chunk carregado quando o primeiro gráfico monta. Os `.d.ts` públicos não referenciam tipos do ECharts.
- `i18n` não depende de Next.js e pode ser usado em qualquer aplicação React.
- O subpath `dashboard` compõe componentes base. Integração de gráficos deve ser via slot/composição ou import explícito do subpath `charts`, sem puxar o engine silenciosamente.
- O starter consome os exports públicos como usuário externo, sem imports por caminhos internos do repositório.

## 4. Material UI como base comportamental

Material UI 9 é a baseline de protótipo. A biblioteca deve aproveitar componentes maduros onde eles reduzem risco de semântica, foco, navegação por teclado e overlays complexos. A implementação pública deve:

- expor nomes, tokens, variantes e contratos próprios;
- adaptar props em vez de repassar cegamente a API MUI inteira;
- manter escape hatch documentado quando isso não comprometer os invariantes;
- evitar criar wrappers que não ofereçam valor além de mudar o nome;
- isolar importações do MUI em adaptadores/componentes internos quando isso facilitar futuras trocas.

Não é necessário reconstruir do zero um diálogo, menu ou combobox acessível para provar originalidade. O diferencial é a experiência final, a consistência e a ergonomia da API.

**Componentes essenciais (F05):** botões, cards, chips, badges, avatar, divider, skeleton, progresso e carousel usam elementos nativos (`<button>`, `<hr>`, `role="progressbar"`) estilizados com `styled` de `@mui/material/styles` (Emotion) e só `themeVariables`; nenhum deles embrulha um componente do MUI, porque ali o MUI não reduziria risco de semântica ou foco. Componentes complexos (dialog, menu, combobox) continuam candidatos a usar o MUI por baixo (F06/F07).

**Overlays e feedback (F07):** os overlays usam o MUI por baixo e a biblioteca por cima. `Dialog`, `ConfirmDialog` e `Drawer` compartilham uma camada modal interna (`src/feedback/modal-layer/`) sobre o `Modal` do MUI, com scrim, painel e cabeçalho próprios; `Popover`, `Menu` e `ContextMenu` compartilham `src/feedback/anchored-overlay/` (placement lógico `start`/`end`, superfície e clonagem do gatilho) e `src/feedback/menu-surface/`; `Tooltip` configura o `Tooltip` do MUI. `Alert` e os toasts são markup próprio. Tudo é exportado por `@midnight-indigo/ui/feedback`. Detalhes em [`packages/ui/docs/feedback.md`](https://github.com/DigUu-RL/midnight-indigo-ui/blob/main/packages/ui/docs/feedback.md).

**Navegação e layout (F08):** `@midnight-indigo/ui/layout` (`Container`, `Stack`, `Grid`, `useBreakpoint`) e `@midnight-indigo/ui/navigation` (`Link`, `Breadcrumbs`, `Tabs`, `TabNavigation`, `Pagination`, `Sidebar`, `NavigationProvider`) são markup próprio estilizado com `styled`; o `Sidebar` reaproveita o `Drawer` do F07 abaixo do breakpoint e uma variante interna do `Tooltip` que nomeia (não descreve) os itens do rail. Os links internos passam pelo componente de link do host via `NavigationProvider`, então a biblioteca não importa Next.js. Os breakpoints ficam em `src/tokens/breakpoints.ts` e as props responsivas em `src/shared/responsive.ts`. Detalhes em [`packages/ui/docs/navigation.md`](https://github.com/DigUu-RL/midnight-indigo-ui/blob/main/packages/ui/docs/navigation.md).

**Exibição de dados (F09):** `@midnight-indigo/ui/data-display` ganhou as primitivas de tabela (`Table`, `TableHead`, `TableBody`, `TableFooter`, `TableRow`, `TableHeaderCell`, `TableCell`), o `DataTable`, `List`/`ListItem`, `StatCard`, `EmptyState`, `ErrorState`, `SkeletonText` e `SkeletonList`. Ordenação, filtro e paginação ficam num módulo puro (`src/data-display/row-processing/`), exportado para uso em servidores TypeScript e medido por benchmark; o `DataTable` reaproveita o `Pagination` do F08. Detalhes em [`packages/ui/docs/data-display.md`](https://github.com/DigUu-RL/midnight-indigo-ui/blob/main/packages/ui/docs/data-display.md).

**Dashboard (F12):** `@midnight-indigo/ui/dashboard` exporta `DashboardLayout`, `PageHeader`, `FilterBar`, `KpiGrid` e `DashboardPanel`, todos composições dos subpaths `layout`, `navigation`, `data-display` e `buttons`, estilizadas só com `themeVariables`. O layout recebe a navegação como dados (`items` do `Sidebar`) e o resto como slots (`brand`, `topbar`, `breadcrumbs`, `children`); um gráfico entra como filho do `DashboardPanel`, então o subpath não importa `charts` (a fixture de consumidor verifica o grafo). A página de demonstração é a home do starter (`/en-us`, `/pt-br`), sobre uma API simulada (`src/dashboard/mock-api.ts`) separada dos dados (`demo-data.ts`) e do layout; `?state=loading|empty|error` escolhe o cenário. Detalhes em [`packages/ui/docs/dashboard.md`](https://github.com/DigUu-RL/midnight-indigo-ui/blob/main/packages/ui/docs/dashboard.md).

**Starter Next.js (F13):** `templates/nextjs-starter` é a aplicação "Aurora Retail" sobre o App Router, sem backend nem autenticação. O locale é o primeiro segmento da URL (`/en-us`, `/pt-br`): `app/[locale]/layout.tsx` é o root layout (`<html lang>`, providers e o shell `DashboardLayout`), e cada página é gerada uma vez por locale. Um `proxy.ts` redireciona caminhos sem locale para o idioma escolhido nos links de idioma (cookie) ou o preferido pelo navegador (`Accept-Language`); a 404 de qualquer caminho sem rota é `app/global-not-found.tsx`, traduzida e dentro do shell. Páginas: visão geral de vendas (dashboard), pedidos (`DataTable` com filtros e estado vazio), relatórios (um gráfico de cada factory), novo cliente (formulário validado por Server Actions), aparência (editor de paleta que gera o `theme.json`) e ícones (navegador e atribuição, desde o F19). A galeria de componentes, em inglês, fica em `/gallery`, com root layout próprio, para revisão visual. Layouts e páginas são Server Components que traduzem títulos e metadados no servidor (`createI18n` por requisição); as folhas interativas são Client Components. Código por domínio em `src/` (`i18n/`, `shell/`, `dashboard/`, `orders/`, `reports/`, `customers/`, `appearance/`, `gallery/`); `src/app/` só tem rotas. Detalhes no [README do starter](https://github.com/DigUu-RL/midnight-indigo-ui/blob/main/templates/nextjs-starter/README.md).

**Ícones (F19):** `@midnight-indigo/ui/icons` exporta `Icon`, `IconifyIcon`, o registro de coleções (`registerIconCollection`, `resolveIconName`) e as funções puras de dados (`getIconData`, `renderIconData`, `scopeIdentifiers`). A raiz reexporta só o `Icon` e não carrega o renderizador nem o registro (a fixture de consumidor verifica o grafo). O renderizador renomeia os ids de cada ícone (`useId`) e escreve elementos vazios com tag de fechamento, para o HTML do servidor coincidir com o do navegador. No starter, `src/icons/` lê os sets instalados só no servidor (`node:fs`, cache dos 32 sets usados por último e índice de nomes montado na primeira busca, ~3 s) e serve o navegador de ícones em `/[locale]/icons` (busca em todos os sets, filtro por set e licença, prévia em tamanhos e intents, cópia do código) e a atribuição em `/[locale]/icons/attribution`; o explorador do F14 vai absorver o navegador. `pnpm update:icon-sets` regenera a lista de sets, as dependências do starter e os `ICON-NOTICES` a partir dos metadados do Iconify. Detalhes em [`packages/ui/docs/icons.md`](https://github.com/DigUu-RL/midnight-indigo-ui/blob/main/packages/ui/docs/icons.md).

**Código (F14):** `@midnight-indigo/ui/code` exporta `CodeBlock` (numeração e destaque de linhas, uma aba por arquivo, botão de copiar), `Code` (código em linha) e `highlightCode`, que realça com Shiki (peer opcional) e devolve tokens serializáveis cujas cores são `var(--mi-*)`. O grafo estático da entrada só tem React e MUI; o único `import()` dinâmico é o adaptador `code/highlighter`, que importa só `shiki/core` e `shiki/engine/javascript` (motor de regex em JavaScript, sem WebAssembly) e as gramáticas de `codeLanguages`. O realce roda no servidor (Server Component ou build) e o navegador recebe só os tokens. Na mesma fatia entraram `CopyButton` (`buttons`) e `TableOfContents` (`navigation`), infraestrutura do explorador; as abas de arquivo do `CodeBlock` e o `Tabs` compartilham o hook interno `useTabList`. Detalhes em [`packages/ui/docs/en-us/code.md`](https://github.com/DigUu-RL/midnight-indigo-ui/blob/main/packages/ui/docs/en-us/code.md).

**Explorador de componentes (F14, parte 2):** o starter ganhou `/[locale]/components`, com navegação agrupada por subpath e busca (sem acento nem caixa; sem JavaScript a lista inteira funciona), e uma página estática por componente e locale: importação, grade de variantes e estados, playground, exemplos com abas "Prévia"/"Código", tabela de props e notas de acessibilidade, com `TableOfContents`. Tudo parte de `src/explorer/catalog.ts` (dados puros: subpath, exemplos, props base, controles, variantes, estados, notas), que scripts e testes também leem. As props vêm de `src/explorer/component-api.json`, gerado por `scripts/generate-explorer-api.ts` com o compilador do TypeScript sobre os `.d.ts` publicados da biblioteca (tipo como escrito, `required`, padrão extraído de "Defaults to `x`", TSDoc e o tipo de controle: `enum`, `boolean`, `string`, `number`, `node`); entram as props declaradas pela biblioteca e os atributos nativos que o catálogo nomeia. A descrição em pt-BR fica em `prop-descriptions.pt-br.json`, que guarda o texto inglês traduzido, para um teste apontar traduções desatualizadas. Cada exemplo é um arquivo em `src/explorer/examples/<componente>/` que só importa `@midnight-indigo/ui/*` e React; a página lê o arquivo no build e o realça com `highlightCode`, então o código exibido é o executado. Server Components não passam componentes a Client Components, por isso o playground é criado por subpath (`createPlayground` em `src/explorer/playgrounds/`) e os bindings ligam cada componente ao seu playground e exemplos, tipados pelo catálogo (desde a #98, um arquivo por subpath em `src/explorer/bindings/`). O snippet do playground (`snippet.ts`) omite props no valor padrão e é um módulo TypeScript que compila. Piloto: `Button` e `Chip`.

**Páginas por subpath (F14, parte 3):** entregues por subpath, uma PR por vez; a parte 3a cobre `buttons` (`IconButton`, `CopyButton`) e `layout` (`Container`, `Stack`, `Grid`). O catálogo ganhou três campos. `slots` dá uma amostra às props que recebem um elemento (o ícone do `IconButton`, os filhos de um `Stack`): o código fica em `src/explorer/sample-code.ts` (dados puros, que o snippet escreve e o teste compila, com os imports do mesmo subpath mesclados) e o elemento em `src/explorer/samples.tsx`, renderizado no servidor e passado pronto ao playground; um teste de página confere que os dois coincidem. `parts` documenta subcomponentes na página do componente principal, cada um com sua tabela de props e entrada no sumário (`GridItem` em `Grid`); o gerador descreve as partes também, e a linha de importação nomeia todas. `sampleWidth: 'full'` mostra as amostras de layout na largura toda, com os limites desenhados; uma página sem variantes nem estados omite essa seção. O gerador lê uma prop responsiva (`Responsive<X>`) pelo seu valor único, então `gap` e `direction` viram `enum` com controle. Props do catálogo sem controle (o `value` do `CopyButton`) entram sempre no snippet. Para adicionar um componente: entrada no catálogo, exemplos em `src/explorer/examples/<slug>/`, ligação em `bindings/<subpath>.tsx` (e as amostras em `samples/<subpath>.tsx`), o componente no playground do subpath, `node scripts/generate-explorer-api.ts` (depois de `pnpm build`), mensagens `explorer.components.<nome>` (e `parts.<parte>`) nos dois idiomas e as traduções das props em `prop-descriptions.pt-br.json`. A parte 3b cobre a primeira metade de `data-display`: `Avatar`, `Badge`, `Card` (com `CardHeader` e `CardContent`), `Carousel`, `Divider`, `List` (com `ListItem`) e `StatCard`; a 3c fica com estados e tabelas (`Skeleton*`, `EmptyState`, `ErrorState`, `Table`, `DataTable`). Uma amostra pode ser também uma lista de elementos (os slides do `Carousel`, que um fragment fundiria num filho só) ou um objeto sem funções (o `change` do `StatCard`), que o Server Component passa ao playground. No playground, um texto obrigatório deixado em branco mostra um erro e mantém o valor inicial na prévia e no código, já que os componentes recusam nome vazio (`assertLabel`). A parte 3c fecha `data-display`: `Skeleton`, `SkeletonText`, `SkeletonList`, `EmptyState`, `ErrorState`, `Table` (com `TableHead`, `TableBody`, `TableFooter`, `TableRow`, `TableHeaderCell` e `TableCell`) e `DataTable`. As colunas e o `getRowId` do `DataTable` têm funções, que um Server Component não serializa: elas ficam em `src/explorer/client-samples.tsx` (`'use client'`), que `samples.tsx` importa; no servidor o import vira uma referência de cliente, que a página só repassa à grade e ao playground, e o navegador resolve para o valor real. No código, uma amostra pode declarar `typeImports` (uma linha `import type` por subpath, logo após a de valores) e `declarations` (a interface das linhas, as colunas, as linhas), escritas uma vez antes do componente mesmo quando várias amostras as compartilham. Uma parte sem props próprias (`TableRow`) mostra uma frase em vez de uma tabela vazia. O gerador junta os tipos escritos de uma prop declarada por cada membro de uma união (`processing` do `DataTable`: `'client' | 'server'`, sem o `never` do membro que a proíbe) e ordena os valores de um `enum` como a biblioteca os escreve, seguindo os aliases (`Responsive<StackDirection>`), em vez da ordem em que o checker criou os literais, que mudava ao entrar um componente novo. A parte 3d cobre `code` (`Code`, `CodeBlock`) e a parte em linha de `feedback` (`Alert`, `ProgressBar`, `Tooltip`); os overlays (`Popover`, `Menu`, `ContextMenu`, `Dialog`, `ConfirmDialog`, `Drawer`) e o `Toast` ficam para a 3e. Um exemplo pode ser um Server Component assíncrono (`ExampleComponent` em `bindings.tsx`): os do `CodeBlock` aguardam `highlightCode`, como o leitor faria. Uma amostra pode ser um texto (o código do `CodeBlock` do playground, declarado como constante no snippet). O gatilho do `Tooltip` é um elemento renderizado no servidor que o tooltip do navegador envolve. As colunas de `.playground` e `.example` são `minmax(0, 1fr)`: uma linha longa de código rola dentro do bloco em vez de alargar a página. A parte 3e cobre os overlays de `feedback` (`Popover`, `Menu`, `ContextMenu`, `Dialog`, `ConfirmDialog`, `Drawer`); o `Toast` ganha uma PR própria (3f), porque é documentado pelo hook `useToast` sobre o `ToastProvider` global do starter, e não pelas props de um componente. Os overlays ancorados usam o modelo de sempre: o gatilho é uma amostra (`slots.trigger`) e os itens de um menu são dados puros, sem `onSelect`. Os modais não cabem na grade (cobririam a página), então o catálogo ganhou `opener`: o texto de um botão e as props que pedem o fechamento (`onClose`, ou `onConfirm` e `onCancel`). O playground renderiza o botão, abre o overlay com `open` e o fecha quando ele pede; o snippet escreve o mesmo (`'use client'`, `useState`, o `Button` e o overlay com `open={open}` e as props de fechamento). O catálogo ganhou também `types`: tipos documentados com os seus campos (`MenuItemOption`, `MenuSeparator` em `Menu` e `ContextMenu`), numa tabela `Fields of …`, no sumário e numa linha `import type`; o gerador descreve uma interface pelos seus campos, como faz com as props de um componente. Com isso, o TSDoc do `size` do `ConfirmDialog` passou a dizer o padrão real (`'small'`, não o `'medium'` herdado do `Dialog`), e as props sem descrição (`children` do `Popover` e do `Drawer`, `title`/`label` do `Popover`, os campos dos itens de menu) ganharam a sua. A parte 3f documenta o `Toast` na página `ToastProvider` (`/components/toast-provider`), o componente que o subpath exporta. A aplicação renderiza o provider uma vez (o layout raiz do starter já o faz) e os componentes chamam `useToast().show()`, então o catálogo ganhou `trigger`: o hook, o tipo que ele retorna (`ToastApi`), o método (`show`), o tipo das opções (`ToastOptions`) e o texto de um botão. Os controles e as `baseProps` passam a ser os campos das opções (`controlledNameOf`), o playground renderiza um botão que chama o método com os valores em vez de renderizar o componente (os hooks vêm do playground do subpath, `createPlayground(componentes, { useToast })`), e o snippet escreve o mesmo: `useToast()` tipado e `toast.show({ … })`, numa linha quando cabe. Não há grade de variantes nem um segundo `ToastProvider` na página: os toasts do playground e dos exemplos aparecem na região global (F8), como numa aplicação. A linha de importação inclui o hook, e `ToastOptions`, `ToastAction` e `ToastApi` têm as suas tabelas de campos; o TSDoc ganhou as descrições que faltavam (`message`, os campos de `ToastAction`, `dismiss`/`dismissAll`, `children` e `placement` do provider) e o padrão de `limit` em code span. A parte 3g abre o subpath `forms` (rota, bindings e playground próprios, conforme a #98) com os campos de texto: `TextField`, `TextArea`, `PasswordField`, `SearchField` e `NumberField`; as escolhas (`Checkbox`, `RadioGroup`, `Switch`, `Select`, `Combobox`, `Slider`), a estrutura de formulário (`Form`, `FormField`, `Fieldset`, `FileUpload`…) e os subpaths `date-pickers` e `react-hook-form` vêm nas fatias seguintes. Os campos não têm slots, então os bindings de `forms` passam `samples: {}` e o arquivo `samples/forms.tsx` nasce com o primeiro slot do subpath. As `baseProps` dão um `defaultValue` aos campos (`Swordfish II`, `Mars`…), para que `disabled` e `readOnly` se distingam na grade e o botão de limpar do `SearchField` apareça; números do catálogo (`min`, `max`, `defaultValue` do `NumberField`) entram no snippet como expressões. Props numéricas sem padrão (`rows`, `maxLength`) não têm controle, porque o campo numérico do playground as poria em `0`: ficam nos exemplos. Na biblioteca, `NumberFieldProps` estende a nova `TextControlBaseProps` (as props comuns sem `onValueChange`) em vez de `Omit<TextControlProps, "onValueChange">`: o tipo mapeado do `Omit` perdia a ordem de declaração, e a tabela de props saía embaralhada. A parte 3h (PR #103) traz as escolhas de `forms`: `Checkbox`, `CheckboxGroup`, `RadioGroup`, `Switch`, `Select`, `Combobox` e `Slider`. As opções são amostras de dados puros (`crewOptions`, `shipOptions`, `planetOptions`, `bountyOptions`, em `samples/forms.tsx`), que o snippet declara como constantes tipadas (`readonly ChoiceOption[]`, `SelectOption`, `ComboboxOption`, com o `import type`); uma amostra pode ser também uma lista de textos (o `defaultValue` do `CheckboxGroup`, escrito `{['spike', 'jet']}`). `ChoiceOption`, `SelectOption`, `SelectOptionGroup` e `ComboboxOption` têm tabelas de campos (`types`). `Checkbox` e `Switch` não têm controle de `label`: ele é opcional no tipo (o nome pode vir de `aria-label`), e um rótulo em branco deixaria o controle sem nome, o que lança erro; as `baseProps` os marcam (`defaultChecked`) para que `indeterminate` e `disabled` mostrem as suas marcas. Na biblioteca, `SwitchProps` passa a ser a nova `ChoiceControlBaseProps` (as props comuns sem `indeterminate`, que `CheckboxProps` estende) em vez de `Omit<CheckboxProps, "indeterminate">`, pelo mesmo motivo do `NumberField`; os defaults do `Slider` (`min`, `max`, `step`) e o `maxVisibleOptions` do `Combobox` foram para code spans, e os campos das opções, `options`, `orientation`, `filter` e `size` ganharam descrição. A parte 3i (PR #104) traz a estrutura de `forms`: `Form`, `FormField`, `Fieldset`, `FormActions`, `SubmitButton`, `ErrorSummary` e `FileUpload`. O playground do `Form` envia uma amostra de campos renderizada no servidor (`hunterFields`); o filho do `FormField` é uma função, então a amostra (`departureControl`) vem de `client-samples.tsx` e o snippet a escreve como expressão; o `ErrorSummary` da página recebe `focusKey={null}` (amostra `noFocusKey`, um valor `null`), para não roubar o foco ao carregar. `FormSubmission` (o que `useFormSubmission` devolve), `FormLabels`, `FormFieldControlProps` e `ErrorSummaryItem` têm tabelas de campos. Na biblioteca, `SubmitButtonProps` passa a ser uma interface própria, que documenta os seus padrões (`'official'`, `'solid'`) em vez de herdar por `Omit` os do `Button`; os campos acima ganharam TSDoc. O axe da página nova revelou que o `FileUpload` desabilitado pintava o texto da zona com a cor de desabilitado: os limites mantêm `text.secondary` e a dica de soltar some, já que o campo desabilitado não aceita soltar arquivos.

**Uma rota por subpath no explorador ([#98](https://github.com/DigUu-RL/midnight-indigo-ui/issues/98)):** o Next pré-carrega todo módulo cliente que uma rota alcança, então a rota única `[component]` fazia cada página baixar o JS de todos os subpaths documentados (e `next/dynamic` não divide: os módulos continuam no manifesto de referências de cliente da rota). Agora cada subpath tem a sua rota, `app/[locale]/components/<subpath>/[component]/page.tsx`, feita por `createComponentRoute(subpath, bindings)` de `src/explorer/component-page.tsx` (a página em si); `dynamicParams = false` fica literal no arquivo da rota, como o Next exige. Os bindings (`src/explorer/bindings/<subpath>.tsx`) trazem o playground, as amostras (`src/explorer/samples/<subpath>.tsx`) e, por componente, o componente e os exemplos; o tipo `SubpathBindings<'feedback'>` exige exatamente os componentes, exemplos e amostras daquele subpath no catálogo. As URLs públicas não mudaram: o `proxy.ts` reescreve `/[locale]/components/<slug>` para a rota do subpath (`routePathOf` em `src/explorer/routes.ts`). Como uma página estática lê no prerender o caminho da rota, e o navegador o público, quem lê a URL (`AppShell`, `LocaleSwitcher`, `ExplorerNavigation`) passa por `publicPathOf`, sem o qual o link atual e o link de idioma divergiriam entre servidor e cliente; `routes.ts` não importa o catálogo, para não levá-lo ao shell de toda página. Um subpath novo ganha a sua rota copiando outra; um subpath aninhado (`forms/date-pickers`) vira um segmento só (`forms-date-pickers`, por `routeSegmentOf`) na rota, nos nomes de arquivo e na chave de mensagens. O JS inicial de `/en-us/components/chip` caiu de 327,4 kB para 306,3 kB gzip, e a medição de bundle passou a incluir `/en-us/components/dialog` (outro subpath).

**Organização do código:** uma pasta por componente, `src/<domínio>/<componente>/index.tsx` com o teste em `index.test.tsx` ao lado. Só `src/<domínio>/index.ts` é entrada pública; utilidades e componentes internos compartilhados ficam em `src/shared/` (sem `index.ts`, portanto sem subpath). O build `unbundle` gera um módulo por componente, e a fixture de consumidor segue o grafo de imports de `buttons`, `data-display`, `feedback`, `forms`, `layout` e `navigation` para provar que não alcançam `charts` nem `dashboard`, que `dashboard` só depende de React e MUI e não alcança `charts`, e que `forms` não carrega date-fns nem React Hook Form (`forms/date-pickers` só alcança `date-fns` e os seus locales); o grafo estático de `charts` só tem React e MUI, e seu único `import()` dinâmico é o adaptador do motor, que só importa subpaths do `echarts`.

**Imports internos:** nenhum caminho relativo (nem `../` nem `./`). `@/` é a raiz do workspace do arquivo que importa, e arquivos de código vão sem extensão: `import { Glyph } from '@/src/shared/glyphs/index'` (`@/test/...`, `@/scripts/...`; a raiz tem `@/eslint-rules/...`); os demais mantêm a sua (`@/src/messages/en-us.json`). tsc, Vite/Vitest (`resolve.tsconfigPaths`), tsdown e Next.js leem o alias de `paths` no `tsconfig.json` de cada workspace. O Node não resolve `@/` nem imports sem extensão, então `tools/node-aliases` registra um hook de resolução (`module.registerHooks`) que o pnpm carrega em todo processo Node que inicia (`nodeOptions: --import=@midnight-indigo/node-aliases` no `pnpm-workspace.yaml`); por isso scripts e testes Node rodam pelo pnpm. O starter gerado fora do monorepo não usa o hook: só o Next resolve `@/` ali, e `check:starter` limpa o `NODE_OPTIONS`. O tsdown reescreve os imports no `dist` (a fixture verifica que nenhum `@/` vaza para o pacote publicado). Outro workspace é importado pelo nome do pacote. A regra `no-restricted-imports` do ESLint impõe isso, inclusive a ausência de extensão.

## 5. Styling e SSR

A camada visual será dirigida por tokens em CSS custom properties. O subpath `@midnight-indigo/ui/theme` cria o adaptador de tema para MUI e expõe o provider próprio. O starter usa a integração oficial correspondente à versão instalada do MUI e Next.js para extração/inserção de estilos no App Router.

A combinação de MUI, engine de estilos e App Router foi prototipada no F03 ([D03](Decisões-técnicas#d03-estratégia-final-de-styling-e-nextjs)). O resultado:

- o `UiProvider` injeta as variáveis do tema como `<style>` hoistable do React 19;
- a aplicação envolve o provider com `AppRouterCacheProvider` (`@mui/material-nextjs`) para que os estilos do MUI sejam extraídos no servidor;
- um teste no starter verifica HTML inicial, CSS no servidor, streaming e ausência de duplicação e de flash, em todas as páginas e nos dois idiomas (F13), inclusive na 404.

Hidratação e navegação em navegador real são cobertas pelos testes E2E do F17 (Playwright sobre o build de produção; ver [[Testes e integração contínua|Testes-e-integração-contínua]]). Referência de uso: [`packages/ui/docs/theme.md`](https://github.com/DigUu-RL/midnight-indigo-ui/blob/main/packages/ui/docs/theme.md).

Componentes interativos são Client Components quando necessário. No starter, layouts e páginas são Server Components (títulos, descrições e metadados traduzidos no servidor) e só as folhas interativas — filtros, tabelas, gráficos, formulários, o shell, que lê a rota — são Client Components.

## 6. Exports públicos e build

O campo `exports` deve enumerar as entradas públicas, encaminhando cada subpath para os artefatos ESM e declarations correspondentes. Exemplo conceitual:

```json
{
  "name": "@midnight-indigo/ui",
  "exports": {
    ".": "./dist/index.js",
    "./tokens": "./dist/tokens/index.js",
    "./theme": "./dist/theme/index.js",
    "./buttons": "./dist/buttons/index.js",
    "./forms": "./dist/forms/index.js",
    "./feedback": "./dist/feedback/index.js",
    "./layout": "./dist/layout/index.js",
    "./navigation": "./dist/navigation/index.js",
    "./data-display": "./dist/data-display/index.js",
    "./charts": "./dist/charts/index.js",
    "./i18n": "./dist/i18n/index.js",
    "./dashboard": "./dist/dashboard/index.js",
    "./styles.css": "./dist/styles.css"
  }
}
```

É apenas um mapa conceitual; o manifesto final precisará também incluir condições ESM/types quando necessário e refletir os caminhos reais do build. Não expor registries ou internals. Testes devem importar **todos os subpaths públicos** a partir do output empacotado, simulando o consumidor.

## 7. Dependências sugeridas

| Área | Candidato inicial | Condição |
|---|---|---|
| UI e comportamento | `@mui/material` v9 | Prototipar API própria e SSR antes de congelar |
| Ícones | Iconify (`@iconify-json/*`), renderizado offline pelo `IconifyIcon`; Tabler nos glifos internos | Decidido no F19 ([D07](Decisões-técnicas#d07-fonte-de-ícones)): sem runtime do Iconify, sem rede, licença auditada por set |
| Gráficos | Apache ECharts 6.x | Acessível via `@midnight-indigo/ui/charts`; engine opcional e isolado |
| Traduções | `i18next` + `react-i18next` | JSON é o formato público; evitar API exclusiva de Next |
| Form state adapter | `react-hook-form` como integração opcional | Não obrigar todas as aplicações a usá-lo |
| Schema validation | exemplo opcional com Zod | Não incluir motor de validação no núcleo sem necessidade |
| Teste unitário | Vitest + Testing Library | Exercitar comportamento observável |
| Teste E2E | Playwright (desde o F17) | Hidratação, navegação, fluxos críticos, regressão visual e performance no navegador |
| A11y | axe-core em jsdom e no navegador (com contraste) | Complementar a revisão manual |
| Release | Changesets | Versionamento único do pacote publicável |

Todos os candidatos devem ser revalidados por compatibilidade com versões, licença, manutenção e requisitos de pacote antes da inclusão.

## 8. Convenções

- TypeScript strict e `exactOptionalPropertyTypes` quando viável.
- API pública documentada e versionada; evitar expor tipos internos do MUI sem intenção explícita.
- Tokens semânticos em vez de hexadecimais dispersos.
- Testes de integração importam o output compilado quando aplicável.
- Declarar `dependencies`, `peerDependencies` e `optionalDependencies`/peers com intenção explícita.
- Dependências opcionais e pesadas ficam em subpaths separados ou são carregadas dinamicamente.
- A entrada raiz e cada subpath têm testes de bundle/import que provem que importar um botão não carrega o engine de gráficos (grafo de imports na fixture de consumidor) e orçamentos de tamanho medidos em CI (`pnpm check:bundle`, ver [Bundle budgets](Testes-e-integração-contínua#bundle-budgets)).

---
