## Estratégia

Entregar em incrementos verticais, sempre testáveis pelo consumidor. A primeira release não precisa conter cada componente imaginável, mas os contratos do núcleo (tokens, theme, componente base e formulários) precisam ser estáveis antes de ampliar o catálogo.

## Fase 0 — decisões e prova de conceito

- Confirmar nome, tipografia e escopo de publicação.
- Criar protótipo com React 19.3 + Next.js 16.4 + MUI 9.
- Validar renderização App Router/SSR, integração de estilos e hidratação.
- Validar exportação ESM, declarations, CSS e cada subpath público de `@midnight-indigo/ui` em uma aplicação consumidora limpa.
- Experimentar ECharts e medir bundle inicial.

## Fase 1 — núcleo visual

- [F01](https://github.com/DigUu-RL/midnight-indigo-ui/issues/2), [F02](https://github.com/DigUu-RL/midnight-indigo-ui/issues/3), [F03](https://github.com/DigUu-RL/midnight-indigo-ui/issues/4) e [F04](https://github.com/DigUu-RL/midnight-indigo-ui/issues/5).
- Tokens, paleta dark, provider, tipografia, reduced motion e quality checks.
- Não ampliar catálogo antes de a estrutura de tema ser funcional.

## Fase 2 — componentes e formulários

- [F05](https://github.com/DigUu-RL/midnight-indigo-ui/issues/6), [F06](https://github.com/DigUu-RL/midnight-indigo-ui/issues/7) e [F07](https://github.com/DigUu-RL/midnight-indigo-ui/issues/8).
- Construir primeiro Button, IconButton, TextField, Select, Checkbox, RadioGroup, Switch, Alert, Dialog e Tooltip.
- Verificar composição de API, semântica e fluxo de teclado antes de adicionar variantes menos comuns.

## Fase 3 — dashboard e dados

- [F08](https://github.com/DigUu-RL/midnight-indigo-ui/issues/9), [F09](https://github.com/DigUu-RL/midnight-indigo-ui/issues/10) e [F12](https://github.com/DigUu-RL/midnight-indigo-ui/issues/13).
- Definir layouts e data display reutilizáveis; evitar misturar dados fake de demonstração com código do pacote.

## Fase 4 — gráficos e idiomas

- [F10](https://github.com/DigUu-RL/midnight-indigo-ui/issues/11) e [F11](https://github.com/DigUu-RL/midnight-indigo-ui/issues/12).
- Isolar o engine, garantir lazy loading, API de factories, resumo acessível e testes de locale.

## Fase 5 — starter, docs e hardening

- [F13](https://github.com/DigUu-RL/midnight-indigo-ui/issues/14), [F14](https://github.com/DigUu-RL/midnight-indigo-ui/issues/15), [F15](https://github.com/DigUu-RL/midnight-indigo-ui/issues/16), [F16](https://github.com/DigUu-RL/midnight-indigo-ui/issues/17), [F17](https://github.com/DigUu-RL/midnight-indigo-ui/issues/18) e [F18](https://github.com/DigUu-RL/midnight-indigo-ui/issues/19).
- O trabalho de acessibilidade, performance e testes começa desde [F01](https://github.com/DigUu-RL/midnight-indigo-ui/issues/2); esta fase fecha critérios transversais, não os inicia.
- Preparar release alpha/beta e validar a instalação como usuário externo.

## Expansão do catálogo (F19–F33)

Segunda leva de features, definida depois do starter ([F13](https://github.com/DigUu-RL/midnight-indigo-ui/issues/14)) com o [Sneat](https://demos.themeselection.com/sneat-bootstrap-html-admin-template/html/vertical-menu-template/index.html) como referência. Cada feature fica na fase do Project que corresponde ao seu domínio.

| Feature | Fase | Prioridade |
|---|---|---|
| [F19 — Biblioteca de ícones (Iconify)](https://github.com/DigUu-RL/midnight-indigo-ui/issues/36) | 1 | P0 |
| [F20 — Estilos nativos do navegador no tema](https://github.com/DigUu-RL/midnight-indigo-ui/issues/37) | 1 | P0 |
| [F21 — Formatação rica nas traduções](https://github.com/DigUu-RL/midnight-indigo-ui/issues/38) | 4 | P0 |
| [F22 — Select customizado e seleção múltipla](https://github.com/DigUu-RL/midnight-indigo-ui/issues/39) | 2 | P0 |
| [F23 — Botões e grupos de ações](https://github.com/DigUu-RL/midnight-indigo-ui/issues/40) | 2 | P0 |
| [F24 — Componentes de conteúdo](https://github.com/DigUu-RL/midnight-indigo-ui/issues/41) | 2 | P0 |
| [F25 — Campos de formulário avançados](https://github.com/DigUu-RL/midnight-indigo-ui/issues/42) | 2 | P0 |
| [F26 — Wizard e Stepper de formulários](https://github.com/DigUu-RL/midnight-indigo-ui/issues/43) | 2 | P0 |
| [F27 — Toasts, alertas e overlays de feedback](https://github.com/DigUu-RL/midnight-indigo-ui/issues/44) | 2 | P0 |
| [F28 — Navegação horizontal e navbar flutuante](https://github.com/DigUu-RL/midnight-indigo-ui/issues/45) | 3 | P0 |
| [F29 — Navegação complementar](https://github.com/DigUu-RL/midnight-indigo-ui/issues/46) | 3 | P1 |
| [F30 — Utilitários de layout](https://github.com/DigUu-RL/midnight-indigo-ui/issues/47) | 3 | P1 |
| [F31 — Editor de texto rico](https://github.com/DigUu-RL/midnight-indigo-ui/issues/48) | 2 | P1 |
| [F32 — Aplicações de exemplo](https://github.com/DigUu-RL/midnight-indigo-ui/issues/49) | 5 | P1 |
| [F33 — Páginas modelo do starter](https://github.com/DigUu-RL/midnight-indigo-ui/issues/50) | 5 | P1 |

Ordem de execução: F19, F20 e F21 primeiro; em seguida [F14 — Explorador de componentes e documentação bilíngue](https://github.com/DigUu-RL/midnight-indigo-ui/issues/15), que entrega o explorador e a sua infraestrutura (`CodeBlock`, `CopyButton`, `TableOfContents`); depois as features de componentes (F22 em diante), que dependem da F14.

### Regras para as features de componentes

- Toda feature que publica ou altera componente entrega a sua página no explorador (variações, playground e código do próprio arquivo de exemplo).
- Toda documentação de consumidor existe em en-us e pt-br com o mesmo conteúdo; a paridade é verificada em CI.
- Todo slot de ícone aceita ícones Iconify, renderizados offline.

## Padrão visual v2 (F34–F57)

Terceira leva, saída dos protótipos de redesign feitos no Claude Design: paleta em escalas (Rosa, Indigo e Midnight), intent `brand` para separar o rosa da ação principal do indigo de seleção e navegação, baseline que elimina todo estilo padrão do navegador, restyle dos componentes e layouts do starter. Os requisitos v2 dos componentes que já tinham issue aberta (F22–F33, F14 e F15) ficaram na seção "Atualização — padrão v2" de cada uma; as páginas de fundamentos v2 entraram na F14.

| Feature | Fase | Prioridade |
|---|---|---|
| [F34 — Paleta v2: escalas Rosa, Indigo e Midnight](https://github.com/DigUu-RL/midnight-indigo-ui/issues/55) | 1 | P0 |
| [F35 — Intent `brand` e regra de uso rosa × indigo](https://github.com/DigUu-RL/midnight-indigo-ui/issues/56) | 1 | P0 |
| [F36 — Superfícies, bordas e elevação v2](https://github.com/DigUu-RL/midnight-indigo-ui/issues/57) | 1 | P0 |
| [F37 — Cores de apoio, status e série de gráficos](https://github.com/DigUu-RL/midnight-indigo-ui/issues/58) | 1 | P1 |
| [F38 — Tipografia v2](https://github.com/DigUu-RL/midnight-indigo-ui/issues/59) | 1 | P0 |
| [F39 — Forma, espaço e dimensões v2](https://github.com/DigUu-RL/midnight-indigo-ui/issues/60) | 1 | P0 |
| [F40 — Teste automatizado de contraste da paleta](https://github.com/DigUu-RL/midnight-indigo-ui/issues/61) | 1 | P0 |
| [F41 — Baseline nativo: reset global do tema](https://github.com/DigUu-RL/midnight-indigo-ui/issues/62) | 2 | P0 |
| [F42 — Baseline nativo: elementos estruturais](https://github.com/DigUu-RL/midnight-indigo-ui/issues/63) | 2 | P0 |
| [F43 — Teste de regressão "zero estilo do navegador"](https://github.com/DigUu-RL/midnight-indigo-ui/issues/64) | 2 | P0 |
| [F44 — Etiquetas, chips e avatares v2](https://github.com/DigUu-RL/midnight-indigo-ui/issues/65) | 2 | P0 |
| [F45 — Campos de texto v2](https://github.com/DigUu-RL/midnight-indigo-ui/issues/66) | 2 | P0 |
| [F46 — Checkbox, radio e switch v2](https://github.com/DigUu-RL/midnight-indigo-ui/issues/67) | 2 | P0 |
| [F47 — Progresso, skeleton e spinner v2](https://github.com/DigUu-RL/midnight-indigo-ui/issues/68) | 2 | P1 |
| [F48 — Sobreposições v2: diálogo, menu, dica e popover](https://github.com/DigUu-RL/midnight-indigo-ui/issues/69) | 2 | P0 |
| [F49 — Navegação v2: abas, trilha e paginação](https://github.com/DigUu-RL/midnight-indigo-ui/issues/70) | 2 | P0 |
| [F50 — Exibição de dados v2: KPI, tabela, lista e estado vazio](https://github.com/DigUu-RL/midnight-indigo-ui/issues/71) | 2 | P0 |
| [F51 — Shell v2: sidebar e DashboardLayout](https://github.com/DigUu-RL/midnight-indigo-ui/issues/72) | 3 | P0 |
| [F52 — Galeria de componentes v2 do starter](https://github.com/DigUu-RL/midnight-indigo-ui/issues/73) | 3 | P1 |
| [F53 — Layout v2: Visão geral de vendas](https://github.com/DigUu-RL/midnight-indigo-ui/issues/74) | 3 | P1 |
| [F54 — Layout v2: Pedidos](https://github.com/DigUu-RL/midnight-indigo-ui/issues/75) | 3 | P1 |
| [F55 — Layout v2: Relatórios](https://github.com/DigUu-RL/midnight-indigo-ui/issues/76) | 3 | P1 |
| [F56 — Layout v2: Novo cliente](https://github.com/DigUu-RL/midnight-indigo-ui/issues/77) | 3 | P1 |
| [F57 — Guia de padronização de layout](https://github.com/DigUu-RL/midnight-indigo-ui/issues/78) | 5 | P2 |

## Personalização do template (F58–F59)

Inspiradas no customizer do Sneat: a cor principal como subvariação do tema e o seletor de idioma da navbar. As duas entram no customizer da F28.

| Feature | Fase | Prioridade |
|---|---|---|
| [F58 — Cor principal selecionável: Rosa ou Indigo](https://github.com/DigUu-RL/midnight-indigo-ui/issues/82) | 1 | P0 |
| [F59 — Seletor de idioma com bandeiras](https://github.com/DigUu-RL/midnight-indigo-ui/issues/83) | 4 | P1 |

Ordem de execução: fundamentos (F34–F40) primeiro, depois a baseline (F41–F43), os componentes v2 (F44–F50, que também dependem da F14, como as demais features de componentes) e, por fim, shell, galeria e layouts (F51–F56). O design v2 aceita alguns pares abaixo dos mínimos de contraste da auditoria atual (contorno de campos, placeholder e barra de rolagem); a F40 registra essas exceções no teste, com justificativa.

## Critério para beta pública

- UI, tokens, provider, formulários essenciais e tema publicáveis.
- Starter instala dependências publicadas em vez de acessar fontes internas.
- CI de build, typecheck, testes e lint fica verde.
- README do pacote publicável, documentação dos subpaths, instruções do starter e licença presentes.
- Não há erro crítico conhecido de foco, teclado, SSR ou hidratação.
- Política de versão única do pacote e peer/optional peer dependencies documentada.

## Critério para 1.0

- API pública e changelog estáveis.
- Documentação dos componentes publicados completa.
- Traduções padrão completas para os locales iniciais.
- Critérios de WCAG 2.2 AA testados e exceções conhecidas documentadas.
- Bundle budgets medidos e checados (entregue no F16: `pnpm check:bundle`).
- Releases automatizadas com teste de artefatos publicados.
