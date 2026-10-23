## 1. Visão

Construir uma biblioteca visual para React + TypeScript com identidade inspirada no Midnight Indigo e um template administrativo separado. A biblioteca combina componentes reutilizáveis, um sistema de temas dark-only, gráficos interativos construídos por factories, internacionalização e padrões de UX acessíveis.

## 2. Público-alvo

- Desenvolvedores React/TypeScript que precisam de componentes consistentes sem desenhar um design system do zero.
- Equipes que constroem dashboards administrativos, analytics e ferramentas internas.
- Contribuidores que querem estudar, corrigir, ampliar ou fazer fork de um design system de código aberto.

## 3. Problema que resolve

Acelerar a construção de interfaces administrativas sem sacrificar identidade visual, acessibilidade, tipagem, personalização e performance. Componentes e padrões do dashboard devem compartilhar a mesma linguagem visual, mas o consumidor precisa poder importar somente os subpaths de que precisa dentro de `@midnight-indigo/ui`.

## 4. Entregáveis

1. Um único pacote npm, `@midnight-indigo/ui`, com exports públicos modulares por subpath.
2. Subpaths para tokens, tema dark-only, componentes React, formulários, gráficos com factories, internacionalização e padrões de dashboard.
3. Motor de gráficos isolado e opcional para consumidores que não utilizam charts.
4. Starter Next.js separado, consumindo os subpaths públicos como uma aplicação externa.
5. Documentação, playground, testes e processo de publicação do pacote único.

## 5. Fora do escopo inicial

- Tema claro oficial ou alternância automática entre claro e escuro.
- Framework CSS genérico ou substituto de CSS.
- Backend, autenticação, permissões ou banco de dados incluídos no template.
- Um sistema próprio completo de gerenciamento de formulários ou validação de schemas.
- Um motor de gráficos desenvolvido do zero.
- Dependência obrigatória de recursos MUI X comerciais ou de licença paga.
- Garantia de acessibilidade baseada somente em verificações automatizadas.
- Promessa de suporte a todas as bibliotecas de roteamento e frameworks de aplicação no starter; o pacote de componentes deve continuar independente de Next.js.

## 6. Identidade visual

- Fundo principal inicial: `#020108`, referência de Midnight Indigo.
- Rosa oficial inicial: `#FF6AC1`, exatamente o valor do papel `keyword` no Midnight Indigo.
- Superfícies em camadas, bordas indigo sutis e contraste intencional entre níveis.
- Cantos arredondados por escala; não forçar o mesmo raio em todo controle.
- Tipografia centralizada em tokens; escolha final da família tipográfica consta em decisões pendentes.
- Estados e significados não podem depender somente de cor.

## 7. Intenções de cor

A API comum de intenções usará os nomes `official`, `default`, `success`, `warning`, `error` e `info`.

- `official`: identidade de marca, ações principais e ênfase selecionada.
- `default`: cinza neutro para ações secundárias e elementos sem status semântico.
- `success`: confirmação de êxito, estado saudável e conclusão.
- `warning`: risco, limite próximo ou atenção necessária.
- `error`: falha, validação inválida e ação destrutiva.
- `info`: informação neutra, dica ou contexto adicional.

Cada intenção deve ter tokens de fundo, texto, borda, hover, pressed e foco conforme o componente. Valores além de `official.main` serão calibrados por testes de contraste; as sugestões atuais são sementes de design, não um contrato cromático congelado.

## 8. Requisitos de produto

- Componentes com APIs próprias, tipadas e documentadas.
- Personalização de tokens via objeto TypeScript e configuração serializável em JSON quando aplicável.
- Tema escuro fixo como padrão e única aparência oficial.
- Formulários com labels, descrições, estados inválidos, feedback e teclado consistentes.
- Gráficos com factories simples, tooltips, legendas, zoom/filtros onde aplicável e alternativa acessível.
- JSON de idioma com convenção recomendada `{ "text": {}, "user": {} }`, sem impor essa convenção ao consumidor.
- Integração Next.js App Router demonstrada em starter separado.
- Componentes que não usam charts não devem depender do motor de gráficos.
- Código próprio sob MIT e inventário de dependências/licenças.

## 9. Requisitos não funcionais

- TypeScript strict; declarações de tipo publicadas e testadas como consumidor real.
- Exportações explícitas por subpath e tree-shaking; todos os subpaths compartilham o mesmo ciclo de versão.
- Sem erro de hidratação ou duplicação/flash de estilos no starter Next.js.
- Acessibilidade com objetivo WCAG 2.2 AA e testes manuais dos fluxos críticos.
- Testes unitários, integração, acessibilidade e regressão visual conforme risco.
- Bundle budgets definidos após a primeira medição de baseline, não escolhidos por intuição.
- Dependências com licenças e atividade verificadas antes de entrar na API estável.

## 10. Definição geral de pronto

Uma feature só é concluída quando a implementação satisfaz seus critérios, os tipos públicos compilam, os testes relevantes passam, os exemplos/documentação são atualizados e não há regressões conhecidas de acessibilidade ou SSR relacionadas à mudança.
