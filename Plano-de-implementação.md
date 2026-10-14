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
