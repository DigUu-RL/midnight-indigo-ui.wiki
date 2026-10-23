> **Nome do produto:** Midnight Indigo: UI. O nome npm pretendido é `@midnight-indigo/ui`, sujeito à verificação final do namespace.

Uma biblioteca de componentes para React e TypeScript, publicada como `@midnight-indigo/ui` com entradas públicas por subpath, acompanhada de um template administrativo para Next.js. A identidade visual parte do Midnight Indigo: fundos indigo quase pretos, superfícies em camadas, cantos arredondados e rosa vibrante como cor oficial. O projeto será gratuito, aberto à comunidade e distribuído sob a licença MIT.

## Roadmap e progresso

O roadmap vive no **[GitHub Project](https://github.com/users/DigUu-RL/projects/1)**, e cada feature (F01–F59) é uma [issue com a label `feature`](https://github.com/DigUu-RL/midnight-indigo-ui/issues?q=label%3Afeature). A especificação completa, os critérios de aceite e as dependências de cada feature ficam no corpo da issue.

| Status | Significado |
|---|---|
| **Planejada** | Especificada, ainda não iniciada |
| **Em desenvolvimento** | Implementação em andamento (PR aberto) |
| **Concluída** | Critérios de aceite atendidos, PR mergeado e CI verde |

### Como atualizar o progresso

- **Nova feature:** criar uma issue com a label `feature`, prioridade (`P0`/`P1`) e fase (`fase 1`–`fase 5`), seguindo o formato das existentes, e adicioná-la ao Project (campo *Projects* da issue). Ao entrar no Project, o item fica como *Planejada*; preencher os campos *Prioridade* e *Fase*. Requisitos adicionais entram no roadmap antes de serem considerados parte da API estável.
- **Início da implementação:** abrir um PR com `Closes #N` na descrição; ao vincular o PR à issue, o item passa automaticamente para *Em desenvolvimento*.
- **Conclusão:** o merge do PR fecha a issue e move o item automaticamente para *Concluída*. Só fazer o merge quando todos os critérios obrigatórios estiverem satisfeitos, os testes passarem e a documentação estiver atualizada.
- Bugs e refinamentos pendentes impedem a conclusão quando afetam critérios de aceitação.
- Features bloqueadas por uma decisão ainda aberta continuam *Planejada*, não são declaradas concluídas por conveniência.

## Documentos de referência

- [[Especificação do produto|Especificação-do-produto]]
- [[Arquitetura proposta|Arquitetura]]
- [[Decisões técnicas e pendências|Decisões-técnicas]]
- [[Sistema de temas e paleta|Temas-e-paleta]]
- [[Contrato de formulários|Contrato-de-formulários]]
- [[Contrato de gráficos|Contrato-de-gráficos]]
- [[Internacionalização]]
- [[Acessibilidade]]
- [[Plano de implementação|Plano-de-implementação]]
- [[Referências técnicas|Referências-técnicas]]

## Princípios que não devem ser negociados

1. **Dark-only:** o tema oficial é exclusivamente escuro; não haverá tema claro oficial nem lógica de alternância claro/escuro.
2. **Marca:** a cor `official.main` usa `#FF6AC1`, a cor de keyword do Midnight Indigo. A paleta pode ser personalizada por projetos consumidores.
3. **Intenções semânticas:** `official`, `brand`, `default`, `success`, `warning`, `error` e `info` são intenções consistentes, não cores isoladas escolhidas por componente.
4. **API própria:** MUI é a base comportamental para componentes complexos, mas a API pública e a identidade visual pertencem ao projeto.
5. **React + TypeScript:** o uso pretendido é React com TypeScript; tipos são parte da experiência pública.
6. **Acessibilidade por padrão:** foco, teclado, nomes acessíveis, contraste e redução de movimento são requisitos de qualidade, não extras.
7. **Performance como requisito:** dependências pesadas, especialmente o motor de gráficos, não devem ser carregadas por quem não as usa.
8. **Gratuito e aberto:** licença MIT para o código próprio e auditoria das licenças de dependências e assets.
9. **Internacionalização:** todo texto fornecido pelo template deve ser traduzível; nenhuma frase da interface pode depender de um idioma embutido no componente.
10. **Sem escopo escondido:** requisitos adicionais entram no roadmap antes de serem considerados parte da API estável.

## Convenção pública de imports

O nome do produto é **Midnight Indigo: UI**. A estratégia é publicar um único pacote npm (`@midnight-indigo/ui`) e expor cada domínio por subpath, mantendo `charts`, `dashboard`, `i18n`, `forms`, `theme` e demais áreas sob a hierarquia `@midnight-indigo/ui/...`. Esses caminhos são entradas do mesmo pacote, não pacotes npm independentes; portanto, compartilham versão e release. A disponibilidade do scope npm deve ser confirmada antes da primeira publicação.

```tsx
import { Button, Card } from '@midnight-indigo/ui';
import { TextField, Select } from '@midnight-indigo/ui/forms';
import { Chart, createLineChart } from '@midnight-indigo/ui/charts';
import { DashboardLayout } from '@midnight-indigo/ui/dashboard';
import { I18nProvider } from '@midnight-indigo/ui/i18n';
import { createUiTheme } from '@midnight-indigo/ui/theme';
```

O starter completo Next.js continua em `templates/nextjs-starter`: ele é um template de aplicação, não um subpath importável. Os componentes/layouts administrativos reutilizáveis são exportados por `@midnight-indigo/ui/dashboard`.

## Baseline de compatibilidade

Baseline técnica de pesquisa em **8 de outubro de 2026**: React 19.3, Next.js 16.4 e Material UI 9.0. Essa baseline orienta o protótipo; as versões exatas e as matrizes compatíveis devem ser revalidadas na criação do monorepo e antes de cada release. Não fixar versões sem executar o protótipo de App Router, renderização no servidor e testes de hidratação.

## Estado da marca e namespace

O nome de produto **Midnight Indigo: UI** e a convenção de imports `@midnight-indigo/ui/...` estão escolhidos. A disponibilidade e a titularidade do namespace npm ainda precisam ser verificadas antes de publicar; não alterar silenciosamente a convenção caso o namespace não esteja disponível.
