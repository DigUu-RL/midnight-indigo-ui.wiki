## Meta

WCAG 2.2 nível AA é o objetivo de conformidade do projeto. Isso é meta verificável, não promessa automática: cada versão precisa ser testada e problemas conhecidos devem ser documentados.

## Regras transversais

- Todo controle interativo tem nome acessível e semântica apropriada.
- A ordem de tabulação acompanha a ordem visual/lógica; não usar `tabIndex` positivo.
- Foco visível, não encoberto por elementos sticky e distinguível em todas as superfícies escuras.
- Contraste de texto e componentes medido após composição de transparências.
- Cor nunca é o único sinal de status, erro, seleção ou estado de gráfico.
- Formulários associam labels, descrições e erro ao controle correto.
- Dialogs/traps de foco restauram foco ao fechar e têm comportamento coerente de Escape.
- Respeitar `prefers-reduced-motion` e oferecer alternativa sem animação significativa.
- Layout suporta zoom e reflow sem corte do conteúdo funcional.
- Hit targets seguem WCAG 2.2 e diretrizes de usabilidade adequadas ao controle.
- Mudanças dinâmicas importantes são anunciadas sem bombardear leitores de tela.

## Cores

Targets mínimos: texto normal em 4.5:1; texto grande em 3:1; componentes e indicadores visuais necessários em 3:1, conforme aplicável. A marca rosa `#FF6AC1` deve ser verificada no contexto real de cada uso. Texto escuro sobre rosa será a hipótese inicial para ações preenchidas; não assumir que branco é legível o suficiente em todo tom oficial.

A paleta de estado inclui success, warning, error, info e default. Além de contraste, deve manter diferenças identificáveis para pessoas com deficiências de visão cromática, usando ícones, rótulos e padrões quando necessário.

### Auditoria de contraste e exceções aceitas (F40)

`auditContrast` (`@midnight-indigo/ui/tokens`) mede, em `pnpm test` e no CI, a matriz de pares gerada a partir da estrutura dos tokens: texto (`primary`, `secondary`, `muted`), links, foco e contorno de controles em todas as superfícies; cada intent (incluindo `brand`) em preenchido, soft (`container`) e texto/borda em todas as superfícies; cada cor de apoio com texto e ícone sobre o fundo tonal (`soft`, composto sobre cada superfície) e como marca na superfície; séries e rótulos de gráfico. Nova superfície, intent, cor de apoio ou série entra na matriz sozinha. Todo token de cor precisa estar em algum par ou numa isenção justificada (`contrastExemptTokens`: escalas brutas, estados desabilitados, decorações como `border.subtle`, grade e eixo de gráfico, `scrim`), senão o teste reprova; ao falhar, o relatório (`formatContrastReport`) lista cada par reprovado com tokens, razão medida, mínimo e uso.

Exceções aceitas pelo design v2 (`contrastExceptions`), cada uma com a menor razão que pode atingir — uma mudança de token que a reduza ainda mais reprova, e uma exceção que deixe de ser necessária (razão acima do mínimo WCAG) também reprova, para ser removida:

| Par | Razão | Uso | Justificativa |
| --- | --- | --- | --- |
| `border.default` (`#2C2558`) sobre `surface.field` | 1.4:1 (aceita ≥ 1.40) | Contorno dos campos de texto v2 (F45) | O rótulo visível e o fundo do campo identificam o campo; o campo focado ganha a borda rosa do foco, com 3:1 |
| `border.strong` (`#453C7A`) sobre `surface.field` | 2.1:1 (aceita ≥ 2.00) | Contorno do campo sob o cursor | Hover é retorno extra, nunca o único jeito de encontrar o campo |
| `text.placeholder` (`#6E62A3`) sobre `surface.field` | 3.8:1 (aceita ≥ 3.70) | Placeholder (F41/F45) | Exemplo do valor esperado, nunca a única instrução: todo campo tem rótulo visível |
| `border.default` (`#2C2558`) sobre `surface.canvas` | 1.5:1 (aceita ≥ 1.40) | Polegar da barra de rolagem da página (F41) | Revê a decisão do F20 (3:1): a rolagem não depende do polegar, e os modos de alto contraste devolvem a barra do sistema |

Fora dessas quatro, os mínimos continuam valendo: o contorno de controles que não são campos de texto (`border.control`), o anel de foco e os contornos de intents mantêm 3:1 em toda superfície. A tabela completa está em [`tokens.md`](https://github.com/DigUu-RL/midnight-indigo-ui/blob/main/packages/ui/docs/en-us/tokens.md#contrast-pairs).

## Testes

- Testes de componentes com axe-core. Em uso desde o F05: cada teste de componente roda o axe-core no markup renderizado (contraste fica com a auditoria de tokens, porque o jsdom não pinta) e usa Testing Library + user-event para teclado.
- Overlays e feedback (desde o F07): testes de foco inicial e final, contenção de Tab, Escape, clique fora (inclusive arrasto que termina fora), overlays aninhados, navegação de menu, tooltip que não captura foco e descreve sem nomear, anúncio único de alertas e toasts e toasts audíveis com um dialog aberto. Contratos em [`feedback.md`](https://github.com/DigUu-RL/midnight-indigo-ui/blob/main/packages/ui/docs/feedback.md).
- Navegação e layout (desde o F08): semântica real de link (`<a href>`), ação (botão) e tab (`tablist`, um único tab stop com setas, Home/End, ativação manual e direção RTL); landmarks `nav` nomeados e `aria-current="page"`; sidebar recolhida em rail mantém nome e ordem de tabulação (tooltip só repete o nome) e, em viewport estreita, vira drawer modal com foco contido e restaurado. Os breakpoints críticos são testados com `test/viewport.ts`, que emula `matchMedia` e as regras `@media (min-width)` no jsdom. Contratos em [`navigation.md`](https://github.com/DigUu-RL/midnight-indigo-ui/blob/main/packages/ui/docs/navigation.md).
- Exibição de dados (desde o F09): tabelas com `<caption>` obrigatória, `scope` em todos os cabeçalhos e colunas identificadoras como `<th scope="row">`; ordenação por botões no cabeçalho com `aria-sort` só na coluna ordenada; com paginação, `aria-rowcount`/`aria-rowindex` dão a posição no conjunto inteiro; ordenação, página e resultado do filtro são anunciados por `role="status"`. A tabela que transborda vira região nomeada e focável para rolar pelo teclado. Loading (`aria-busy` + texto), vazio (estático) e erro (`role="alert"`) diferem por ícone, texto e papel, nunca só por cor; a tendência do `StatCard` tem seta e texto. Contratos em [`data-display.md`](https://github.com/DigUu-RL/midnight-indigo-ui/blob/main/packages/ui/docs/data-display.md).
- Gráficos (desde o F10): figura nomeada pelo título; o desenho (canvas) fica oculto para tecnologia assistiva, que lê um resumo gerado (extensão do eixo, menor e maior valor de cada série, participação de cada fatia); a área do gráfico é focável e as setas, Home e End percorrem os pontos, mostrando o tooltip e anunciando todos os valores em `role="status"`; + e − fazem zoom, Enter seleciona (drill-down) e Escape fecha o tooltip. Legenda (`aria-pressed`), zoom e tabela de dados são botões, utilizáveis por teclado e toque. Séries diferem por cor, marcador, traço e padrão de preenchimento, repetidos na legenda; série oculta fica riscada. Verificado no Chromium com o motor real (teclado, toque, redimensionamento e axe com contraste). Contratos em [`charts.md`](https://github.com/DigUu-RL/midnight-indigo-ui/blob/main/packages/ui/docs/charts.md).
- Verificação manual de tab/shift-tab, enter/space, setas, Escape e foco/restauração nos controles compostos.
- Pelo menos uma rodada manual com leitor de tela para formulários, overlays, navegação e exemplos de charts antes de uma release estável.
- Revisão de contraste para pares de tokens e variantes em CI (desde o F02; matriz completa dos tokens v2, cobertura de todo token de cor e exceções explícitas desde o F40).
- Auditoria de reflow/zoom e reduced motion nos fluxos críticos.

Automação ajuda a encontrar falhas, mas não comprova conformidade total. Resultados precisam ser avaliados em contexto.
