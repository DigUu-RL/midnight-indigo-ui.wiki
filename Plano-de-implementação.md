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
