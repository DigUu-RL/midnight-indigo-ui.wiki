## 1. Regra de tema

O produto é **dark-only**. Não implementar toggle claro/escuro, tema claro oficial ou detecção de preferência clara do sistema. Os consumidores poderão personalizar as cores dentro do modelo visual escuro, mas o projeto não garante que qualquer combinação arbitrária passe por contraste ou acessibilidade.

## 2. Tokens de base

Implementados no F02 (#3) em `@midnight-indigo/ui/tokens`. **Fonte da verdade:** [`packages/ui/docs/tokens.md`](https://github.com/DigUu-RL/midnight-indigo-ui/blob/main/packages/ui/docs/tokens.md), gerado a partir do código com todos os tokens, variáveis CSS (`--mi-*`), propósitos e a tabela de contraste auditada em CI. A tabela abaixo resume os valores principais.

| Token | Valor | Função |
|---|---|---|
| `surface.canvas` | `#05040E` | Fundo principal (F36) |
| `surface.field` | `#080615` | Campos, controles de escolha e blocos de código (F36, substitui `sunken`) |
| `surface.sidebar` | `#0A0819` | Sidebar, top bar e navegação (F36, substitui `base`) |
| `surface.tableHeader` | `#0F0C24` | Cabeçalho de tabela (F36) |
| `surface.raised` | `#13102B` | Cards, painéis e tabelas |
| `surface.dialog` | `#17132F` | Dialogs e drawers (F36) |
| `surface.overlay` | `#1B1638` | Menus, popovers, tooltips e toasts, a camada mais clara |
| `border.subtle` | `#1E1940` | Divisores (decorativa) |
| `border.default` | `#2C2558` | Borda padrão indigo (decorativa) |
| `border.strong` | `#453C7A` | Borda de destaque (decorativa: 2.1:1 no canvas, F36) |
| `border.control` | `#6E62A3` | Limite de inputs e controles (≥ 3:1 em toda superfície; F36, era o `border.strong`) |
| `focus.ring` | `#FF6AC1` | Indicador de foco, o rosa oficial desde o F35 (≥ 3:1 em toda superfície) |
| `intent.official.main` | `#FF6AC1` | Rosa oficial das keywords do Midnight Indigo |
| `intent.brand.main` | `#5E48D6` | Indigo de seleção, item ativo e navegação (F35); hover fixado em `#664FDE` |
| `intent.default.main` | `#9290A8` (provisório) | Cinza neutro |
| `intent.success.main` | `#36C995` (provisório) | Sucesso |
| `intent.warning.main` | `#F2B84B` (provisório) | Atenção |
| `intent.error.main` | `#F2545B` (provisório) | Erro — trocado de `#F06A83`, próximo demais do rosa oficial |
| `intent.info.main` | `#65BDEB` (provisório) | Informação |

**Camadas (F07, #8):** `layer.base` 0, `layer.sticky` 1100, `layer.drawer` 1200, `layer.dialog` 1300, `layer.popover` 1400, `layer.toast` 1500 e `layer.tooltip` 1600 (`z-index`, também aplicados ao `theme.zIndex` do MUI), e `backdrop.scrim` (`rgb(5 4 14 / 0.72)` desde o F36, o canvas a 72%, com `backdrop.blur` de 4 px) atrás de dialogs e drawers. Uso em [`feedback.md`](https://github.com/DigUu-RL/midnight-indigo-ui/blob/main/packages/ui/docs/feedback.md#layers-and-portal).

**Escalas de cor (F34, #55, padrão v2):** o grupo `color` publica três escalas fixas, ordenadas do tom mais claro ao mais escuro, em `tokens.color` e como `--mi-color-<escala>-<tom>`. **Fonte da verdade:** [`packages/ui/docs/palette.md`](https://github.com/DigUu-RL/midnight-indigo-ui/blob/main/packages/ui/docs/palette.md) ([pt-BR](https://github.com/DigUu-RL/midnight-indigo-ui/blob/main/packages/ui/docs/palette.pt-BR.md)) e a tabela gerada em [`tokens.md`](https://github.com/DigUu-RL/midnight-indigo-ui/blob/main/packages/ui/docs/tokens.md#color).

| Escala | Tons | Cores de identidade |
|---|---|---|
| `pink` | `50`–`950` | `400` = rosa oficial `#FF6AC1` (o próprio `officialMainColor`), `300` = hover `#FF93D0` |
| `indigo` | `50`–`950` | `500` = sólido `#5E48D6`, `400` = hover e borda ativa `#7560F0`, `300` = texto e ícone `#8F7AFB` |
| `midnight` | `50`–`850`, de 50 em 50 | Neutro com matiz indigo, os 17 valores do padrão v2, de `#F2EFFC` a `#05040E` |

- Os demais tons de `pink` e `indigo` são misturas sRGB do tom de identidade com branco (claros) ou com `midnight.850` (escuros), gravadas como literais.
- As escalas não são configuráveis: `createUiTheme` muda só as intenções; com outro `palette.official.main`, `color.pink.400` continua `#FF6AC1`.
- Desde o F36 (#57), os grupos `surface`, `border` e `state` saem da escala Midnight (ver abaixo).

**Superfícies, bordas e elevação (F36, #57, padrão v2).** **Fonte da verdade:** [`palette.md`](https://github.com/DigUu-RL/midnight-indigo-ui/blob/main/packages/ui/docs/palette.md#surfaces-borders-and-elevation) ([pt-BR](https://github.com/DigUu-RL/midnight-indigo-ui/blob/main/packages/ui/docs/palette.pt-BR.md#superfícies-bordas-e-elevação)), com a migração dos tokens removidos, e a tabela de luminância em [`tokens.md`](https://github.com/DigUu-RL/midnight-indigo-ui/blob/main/packages/ui/docs/tokens.md#surface-layers).

- Camadas, da mais escura à mais clara: `canvas`, `field`, `sidebar`, `tableHeader`, `raised`, `dialog`, `overlay` (`surfaceLayers`). `measureSurfaceLayers(tokens)` mede luminância e razão com a camada de baixo; um teste exige que cada uma seja mais clara que a anterior. Os passos são pequenos (1.01:1 a 1.04:1) por design, então camadas vizinhas que precisam se distinguir também levam borda ou elevação.
- `sunken` e `base` foram removidos (mudança incompatível): `sunken` → `field`; `base` → `sidebar` (Sidebar, top bar do `DashboardLayout`) ou `raised` (`Table`, `FilterBar`). O cabeçalho de `Table` usa `tableHeader`; `Dialog` e `Drawer` usam `dialog`.
- `state.hover` `#1B1540`, `state.pressed` `#1E1940` (entre hover e selected) e `state.selected` `#251C5C`.
- `border.strong` virou `#453C7A`, abaixo de 3:1; o contorno de controles (campos, checkbox/radio/switch, trilho do slider, polegar da scrollbar, pontos do carrossel) passou ao novo `border.control` (`#6E62A3`), que mantém 3:1. `stroke.dashed` (`1px dashed` `border.strong`) para estados vazios e a zona de upload, que é decorativa.
- `elevation.low/medium/high` → `card`, `overlay` e `dialog`; `elevation.official` e `elevation.brand` são sombras coloridas derivadas do `main` do tema (seguem um `palette.official.main` personalizado).
- `backdrop.scrim` sai do canvas novo; `backdrop.blur` = `4px` (aplicado aos overlays no F48).
- `brand.main` (`#5E48D6`) fica abaixo de 3:1 em `raised` (2.96:1), `dialog` (2.88:1) e `overlay` (2.76:1). Em vez de exceção, todo controle sólido passou a ser contornado por `intent.<intent>.border`, que é igual a `main` quando `main` já passa (então só o brand muda, para um indigo mais claro); a barra da aba ativa e o ponto atual do carrossel também usam `brand.border`. A auditoria trocou o par "`main` sobre superfície" por "`border` sobre superfície" (contorno de controle contornado ou sólido e indicadores).

`#FF6AC1` é o valor de `keyword` registrado em `tools/theme/theme-palette.ts` no repositório Midnight Indigo. Esse token foi escolhido explicitamente. Não assumir que cor da keyword é automaticamente apropriada para todo texto sobre toda superfície.

## 3. Modelo semântico

Cada intenção terá pelo menos valores de `main`, `light`, `dark`, `contrastText`, `container`, `onContainer` e `border`, além de tokens de estados quando necessários. Os valores derivados devem ser produzidos por uma função determinística ou fornecidos pelo consumidor. A validação deve apontar quando a paleta falha no contraste mínimo exigido.

Intenções públicas:

- `official`: ação principal e foco (no máximo um botão sólido rosa por tela);
- `brand`: indigo de seleção, item ativo e navegação (F35);
- `default`: neutro cinza;
- `success`: confirmação;
- `warning`: atenção;
- `error`: falha;
- `info`: informação.

A intenção deve ser independente da aparência: `intent="official"` com `variant="outline"` ainda significa marca, mas não usa um preenchimento sólido.

**Regra rosa × indigo (F35, #56).** **Fonte da verdade:** [`palette.md`](https://github.com/DigUu-RL/midnight-indigo-ui/blob/main/packages/ui/docs/palette.md#pink--indigo) ([pt-BR](https://github.com/DigUu-RL/midnight-indigo-ui/blob/main/packages/ui/docs/palette.pt-BR.md#rosa--indigo)).

- `official` (rosa) fica com a ação principal e o foco: `focus.ring` = `#FF6AC1`, 2 px, offset 2 px, em `:focus-visible`.
- `brand` (indigo `#5E48D6` = `color.indigo.500`) marca checkbox/radio/switch marcados, `accent-color` nativo, chip selecionado (qualquer que seja o `intent` dele), página atual da paginação, aba ativa, item ativo da sidebar (barra em `brand.text` sobre `state.selected`), indicador do carrossel e o check do combobox. Desde o F36, a barra da aba ativa, o ponto do carrossel e o contorno dos controles brand sólidos usam `brand.border`. `accent.selection` deriva de `brand.containerPressed`.
- O hover derivado do `brand` sólido daria 4.13:1 ao rótulo claro, então o tema oficial fixa `brand.hover` em `#664FDE` (4.96:1). `createUiTheme` mantém os campos fixados enquanto o `main` configurado é o padrão e os deriva de novo quando ele muda.
- Links continuam em `official.text`.

## 4. API de configuração

Implementada no F03 (#4) em `@midnight-indigo/ui/theme`, também reexportada pela raiz. **Fonte da verdade:** [`packages/ui/docs/theme.md`](https://github.com/DigUu-RL/midnight-indigo-ui/blob/main/packages/ui/docs/theme.md), que traz a tabela de fallbacks, as mensagens de erro e warning, as CSS variables, o mapeamento para o MUI e o setup do App Router.

O que mudou em relação à proposta abaixo:

- Os tipos públicos são `UiThemeConfig` → `PaletteConfig` → `IntentConfig`. Cada intenção aceita `main` e os 11 campos derivados documentados em [`tokens.md`](https://github.com/DigUu-RL/midnight-indigo-ui/blob/main/packages/ui/docs/tokens.md); todos são opcionais.
- `createUiTheme(config?, { onWarning? })` retorna `UiTheme` (`tokens` + `warnings`), que é dado puro e serializável.
- Acessores: `UiProvider`, `useUiTheme()`, `themeVariables` (referências tipadas `var(--mi-*)`), `createThemeStylesheet()` e `toMuiTheme()` (escape hatch explícito para o MUI).

Proposta original, mantida como histórico:

```ts
export type SemanticIntent =
  | 'official'
  | 'default'
  | 'success'
  | 'warning'
  | 'error'
  | 'info';

export interface IntentPalette {
  main: string;
  light?: string;
  dark?: string;
  contrastText?: string;
  container?: string;
  onContainer?: string;
  border?: string;
}

export interface UiPalette {
  official: IntentPalette;
  default: IntentPalette;
  success: IntentPalette;
  warning: IntentPalette;
  error: IntentPalette;
  info: IntentPalette;
}
```

API final pode variar depois do protótipo, mas deve aceitar configuração tipada e possuir uma forma serializável em JSON para configurações que não dependam de funções.

```ts
const theme = createUiTheme({
  palette: {
    official: { main: '#FF6AC1' },
    default: { main: '#9290A8' },
    success: { main: '#36C995' },
    warning: { main: '#F2B84B' },
    error: { main: '#F2545B' },
    info: { main: '#65BDEB' },
  },
});
```

Os valores deste exemplo, exceto `official.main`, são apenas propostas de partida. Antes da API estável, preencher ou gerar tokens derivados de forma consistente e executar contraste.

## 5. Configuração por JSON

É permitido ao aplicativo registrar paletas em JSON e carregá-las no provider. A biblioteca deve validar formato, cor inválida, token faltante e fallback. Uma paleta externa não deve precisar modificar o código-fonte da biblioteca.

Implementado no F03:

- `parseUiThemeConfig(json)` aceita o objeto ou o texto JSON. Ele lança `UiThemeConfigError` listando **todos** os problemas, cada um com o caminho (`palette.official.main: invalid color "pink" ...`): cor inválida, intenção ou campo desconhecido, tipo errado ou JSON malformado.
- Intenções ou campos omitidos usam os defaults. Uma intenção sem `main` usa o `main` padrão dela.
- Contraste insuficiente gera warning, não erro. O starter carrega `src/theme.json` como exemplo, e sua página **Aparência** (`/en-us/settings/appearance`, F13) edita a cor principal de cada intenção, mostra a prévia dos componentes (o tema de `createThemeStylesheet(theme, '.palette-preview')` só naquele painel), audita o contraste com `auditContrast` (textos traduzidos, não os avisos em inglês de `theme.warnings`) e exporta o `theme.json` para colar em `src/theme.json`. A paleta da aplicação continua decidida no build, renderizada no servidor e sem flash.

## 6. Estados

Definir tokens consistentes para hover, pressed, selected, disabled, focus-visible e danger. O foco é mostrado por um indicador perceptível e não somente por alteração de cor. Disabled não deve ser usado para indicar loading; operações em andamento têm estado próprio.

Implementado no F05 (#6): `intent` e `variant` (`solid`, `soft`, `outline`, `ghost`) são props independentes, resolvidas por uma única função para todos os componentes; cada par de cores que ela produz está na auditoria de contraste. Hover e pressed usam os tokens da intenção, foco usa `focus.ring` só em `:focus-visible`, disabled usa os tokens `state.disabled*` qualquer que seja a intenção, e loading (`aria-busy`) mantém a aparência e o foco. Tabela completa de estados em [`components.md`](https://github.com/DigUu-RL/midnight-indigo-ui/blob/main/packages/ui/docs/components.md#states).

## 7. Tipografia, espaço e forma

Tipografia, ícones e movimento implementados no F04 (#5); escala v2 (Geist / Geist Mono) no F38 (#59). **Fonte da verdade:** [`packages/ui/docs/en-us/foundations.md`](https://github.com/DigUu-RL/midnight-indigo-ui/blob/main/packages/ui/docs/en-us/foundations.md) (uso, fontes e licença, números, quebra de linha, zoom/truncamento, regra de ícones, reduced motion) e a tabela gerada em [`tokens.md`](https://github.com/DigUu-RL/midnight-indigo-ui/blob/main/packages/ui/docs/en-us/tokens.md#typography).

| Papel | Tamanho (px) / altura de linha / peso | Uso |
|---|---|---|
| `display` | 2.5rem (40) / 1.2 / 700, -0.02em | Números-chave e títulos de destaque |
| `headingLarge` | 2rem (32) / 1.25 / 700 | Título da página (`h1`) |
| `headingMedium` | 1.5rem (24) / 1.3 / 700 | Título de seção (`h2`) |
| `headingSmall` | 1.125rem (18) / 1.4 / 600 | Título de card, painel e dialog (`h3`) |
| `body` | 0.9375rem (15) / 1.6 / 400 | Texto padrão (aplicado ao `body` pelo provider) |
| `bodySmall` | 0.8125rem (13) / 1.5 / 400 | Células de tabela, texto auxiliar |
| `label` | 0.8125rem (13) / 1.4 / 500 | Botões, labels, tabs, menus |
| `caption` | 0.75rem (12) / 1.4 / 400 | Datas, notas, anotações |
| `overline` | 0.6875rem (11) / 1.4 / 600, caixa alta, 0.09em | Sobretítulo e rótulo de grupo da navegação |
| `code` | 0.8125rem (13) / 1.5 / 500 (Geist Mono) | Código e identificadores |

- Tamanhos em `rem` e alturas de linha sem unidade: acompanham zoom e o tamanho de texto do navegador.
- Todo papel tem `textTransform` (só o `overline` é `uppercase`), além de família, tamanho, peso, altura de linha e letter spacing.
- Números, IDs e valores monetários sempre em Geist Mono com algarismos tabulares (`numericTextStyles` interno: valor e variação do `StatCard`, valor do `Slider`, tamanho de arquivo do `FileUpload`; a baseline faz o mesmo em `code`/`kbd`/`pre`/`samp`).
- `text-wrap: pretty` em títulos e parágrafos: baseline (`h1`–`h6`, `p`), variantes de título e corpo do MUI e títulos/descrições dos componentes.
- Ícones: `Icon` exige `label` (funcional) ou `decorative`; tamanhos `iconSize` `small`/`medium`/`large` ou `1em`; cor `currentColor`. Desde o F19, `IconifyIcon` (`@midnight-indigo/ui/icons`) segue a mesma regra para os ícones do Iconify, com a altura do `size` e a proporção do ícone; os glifos internos são do Tabler.
- Movimento: durações viram `0ms` em CSS sob reduced motion; o `UiProvider` zera as transições do MUI e desliga o ripple; `usePrefersReducedMotion()` para animações em JavaScript.

Forma, espaço e dimensões v2 no F39 (#60). **Fonte da verdade:** [`components.md`](https://github.com/DigUu-RL/midnight-indigo-ui/blob/main/packages/ui/docs/en-us/components.md#shape-and-scale) e as tabelas geradas em [`tokens.md`](https://github.com/DigUu-RL/midnight-indigo-ui/blob/main/packages/ui/docs/en-us/tokens.md).

| Token | Valores |
|---|---|
| `radius` (por papel) | `checkbox` 5, `controlSmall` 7, `control` 8, `overlay` 10 (menus, popovers, listboxes, toasts), `card` 12 (cards, painéis, tabelas, alertas), `dialog` 14, `pill` 9999 px |
| `controlHeight` | `small` / `medium` / `large` = 32 / 40 / 48 px (`ControlSize`); `field` = 42 px, campo de texto médio |
| `card` | `paddingBlock` 20, `paddingInline` 22 (único valor fora da grade de 4 px), `gap` 16, `gridGap` 20 px (gap padrão do `KpiGrid`) |
| `tonalIcon` | `kpi` 42, `list` 36, `alert` 28 px (consumidos pelos componentes v2 do F50) |

- Controles pequenos usam `controlSmall`, médios e grandes `control` (`controlHeights`/`controlRadii` internos em `shared/appearance.ts`).
- Teste em `test/design-tokens-rules.test.ts`: nenhum componente escreve raio literal, espaçamento em rem/px (fora traços de 1–2 px e valores em em) ou altura/largura igual a uma altura de controle.

Requisitos originais:

- Tokens de fonte, tamanho, peso, altura de linha e letter spacing.
- Escala de espaçamento única.
- Raios organizados em escala, incluindo pill para chips, sem obrigar todos os componentes ao mesmo radius.
- Elevações e sombras calibradas para o fundo escuro; bordas não devem ser substituídas por sombras quando forem necessárias para perceber o limite do controle.
- Motion tokens com alternativa de movimento reduzido.

## 8. Estilos nativos do navegador

Implementado no F20 (#37); reset global dos controles no F41 (#62). **Fonte da verdade:** [`packages/ui/docs/en-us/native-styles.md`](https://github.com/DigUu-RL/midnight-indigo-ui/blob/main/packages/ui/docs/en-us/native-styles.md) ([pt-BR](https://github.com/DigUu-RL/midnight-indigo-ui/blob/main/packages/ui/docs/pt-br/native-styles.md)).

- **Prioridade:** os tokens do tema vêm antes de qualquer padrão do navegador; nenhum elemento mostra estilo padrão do navegador. O consumidor muda a aparência dos elementos nativos só pela API do tema (paleta de `createUiTheme`/`UiProvider`), já que a baseline lê toda cor como `var(--mi-*)`.
- Com `baseline` (padrão), o `UiProvider` estiliza com os tokens o que o navegador desenha sozinho: esquema de cor, barras de rolagem (finas, polegar `border.default` sobre `surface.canvas` desde o F41, `border.control` com o cursor em cima), seleção (`accent.selection`, derivado de `brand`), cursor de texto e foco em rosa (`focus.ring`), `accent-color` (`intent.brand.main` desde o F35), autofill (`surface.field`/`text.primary` nos campos nativos desde o F41), placeholder (`text.placeholder` desde o F41), links e elementos de texto.
- Reset (F41): `button`, `input`, `select` e `textarea` com `appearance: none`, `font: inherit`, `color: inherit`, sem fundo e sem borda; `checkbox`, `radio`, `range` e `color` ficam fora até o F42 desenhá-los. Desde o F43, os controles desabilitados recuperam um aspecto próprio (`text.disabled`, cursor `not-allowed`), o botão de sugestões de um `datalist` mostra o chevron do tema e o botão de limpar de um `search` o glyph `close`.
- Regressão (F43): o projeto `native-*` do Playwright varre todos os controles do cenário nativo e falha se algum mantiver `appearance` diferente de `none` (veja [Testes e integração contínua](Testes-e-integração-contínua)).
- Regras de elemento em `:where()`: qualquer classe vence; nada redefine margens ou tipografia do conteúdo. `baseline={false}` não aplica nenhum estilo global.
- `scrollbarStyles` dá as mesmas barras a contêineres internos (Table, Sidebar, Combobox, Dialog, Drawer, Menu, ContextMenu e Popover); `hiddenScrollbarStyles` esconde a barra das fileiras de Tabs e TabNavigation; `autofillStyles(fundo, texto)` mantém as cores de um campo próprio.
- Alto contraste (`forced-colors`): cores de sistema para barras, seleção, foco e `mark`; os controles resetados voltam à aparência do sistema (`revert`), e a fileira de abas volta a mostrar a barra.

## 9. Verificações obrigatórias

- Contraste WCAG aplicável medido nas cores compostas realmente renderizadas.
- Texto sobre botões, chips e alerts em cada intenção/variante.
- Estado foco sobre superfícies de cada tipo.
- Estados de erro e warning não dependem somente de matiz.
- Temas customizados geram aviso/erro descritivo quando não atingem limites exigidos pelo design system.
