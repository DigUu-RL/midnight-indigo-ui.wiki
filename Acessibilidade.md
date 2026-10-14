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

## Testes

- Testes de componentes com axe-core. Em uso desde o F05: cada teste de componente roda o axe-core no markup renderizado (contraste fica com a auditoria de tokens, porque o jsdom não pinta) e usa Testing Library + user-event para teclado.
- Overlays e feedback (desde o F07): testes de foco inicial e final, contenção de Tab, Escape, clique fora (inclusive arrasto que termina fora), overlays aninhados, navegação de menu, tooltip que não captura foco e descreve sem nomear, anúncio único de alertas e toasts e toasts audíveis com um dialog aberto. Contratos em [`feedback.md`](https://github.com/DigUu-RL/midnight-indigo-ui/blob/main/packages/ui/docs/feedback.md).
- Navegação e layout (desde o F08): semântica real de link (`<a href>`), ação (botão) e tab (`tablist`, um único tab stop com setas, Home/End, ativação manual e direção RTL); landmarks `nav` nomeados e `aria-current="page"`; sidebar recolhida em rail mantém nome e ordem de tabulação (tooltip só repete o nome) e, em viewport estreita, vira drawer modal com foco contido e restaurado. Os breakpoints críticos são testados com `test/viewport.ts`, que emula `matchMedia` e as regras `@media (min-width)` no jsdom. Contratos em [`navigation.md`](https://github.com/DigUu-RL/midnight-indigo-ui/blob/main/packages/ui/docs/navigation.md).
- Exibição de dados (desde o F09): tabelas com `<caption>` obrigatória, `scope` em todos os cabeçalhos e colunas identificadoras como `<th scope="row">`; ordenação por botões no cabeçalho com `aria-sort` só na coluna ordenada; com paginação, `aria-rowcount`/`aria-rowindex` dão a posição no conjunto inteiro; ordenação, página e resultado do filtro são anunciados por `role="status"`. A tabela que transborda vira região nomeada e focável para rolar pelo teclado. Loading (`aria-busy` + texto), vazio (estático) e erro (`role="alert"`) diferem por ícone, texto e papel, nunca só por cor; a tendência do `StatCard` tem seta e texto. Contratos em [`data-display.md`](https://github.com/DigUu-RL/midnight-indigo-ui/blob/main/packages/ui/docs/data-display.md).
- Gráficos (desde o F10): figura nomeada pelo título; o desenho (canvas) fica oculto para tecnologia assistiva, que lê um resumo gerado (extensão do eixo, menor e maior valor de cada série, participação de cada fatia); a área do gráfico é focável e as setas, Home e End percorrem os pontos, mostrando o tooltip e anunciando todos os valores em `role="status"`; + e − fazem zoom, Enter seleciona (drill-down) e Escape fecha o tooltip. Legenda (`aria-pressed`), zoom e tabela de dados são botões, utilizáveis por teclado e toque. Séries diferem por cor, marcador, traço e padrão de preenchimento, repetidos na legenda; série oculta fica riscada. Verificado no Chromium com o motor real (teclado, toque, redimensionamento e axe com contraste). Contratos em [`charts.md`](https://github.com/DigUu-RL/midnight-indigo-ui/blob/main/packages/ui/docs/charts.md).
- Verificação manual de tab/shift-tab, enter/space, setas, Escape e foco/restauração nos controles compostos.
- Pelo menos uma rodada manual com leitor de tela para formulários, overlays, navegação e exemplos de charts antes de uma release estável.
- Revisão de contraste para pares de tokens e variantes em CI.
- Auditoria de reflow/zoom e reduced motion nos fluxos críticos.

Automação ajuda a encontrar falhas, mas não comprova conformidade total. Resultados precisam ser avaliados em contexto.
