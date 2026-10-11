Este documento diferencia decisões já confirmadas de propostas ainda abertas. Não converter uma recomendação em contrato público sem registrar sua aprovação.

## Decisões confirmadas

| Tema | Decisão | Motivo |
|---|---|---|
| Produto | Biblioteca de componentes + template de dashboard separado | Permite adoção gradual e dependências opcionais |
| Base visual/comportamental | Material UI como base onde for útil; API e identidade próprias | Reaproveita semântica madura sem expor diretamente a API MUI como produto |
| Framework de demonstração | Next.js starter | Demonstrar App Router e SSR em um caso real |
| Framework principal | React + TypeScript | Escopo do produto |
| Aparência | Somente tema escuro; sem tema claro oficial | Mantém foco e reduz custo de manutenção |
| Cor official | `#FF6AC1`, rosa das keywords do Midnight Indigo | Continuidade visual com projeto existente |
| Fundo base | `#020108` como ponto de partida | Continuidade com Midnight Indigo |
| Intenções semânticas | `official`, `default`, `success`, `warning`, `error`, `info` | Linguagem visual consistente entre componentes |
| Gráficos | Avançados, interativos, com factories e motor isolado | API de alto nível sem prender toda UI ao motor |
| Internacionalização | JSON e provider extensível; convenção de chaves recomendada, não obrigatória | Fácil de manter e adaptar |
| Código aberto | MIT para o código próprio | Uso, forks e contribuições simples |
| Convenção de publicação | Um único pacote npm `@midnight-indigo/ui` com subpaths `@midnight-indigo/ui/...` | Mantém a hierarquia de marca e permite imports modulares sem fragmentar a publicação |

## Propostas de implementação

- Monorepo `pnpm`, com `packages/ui` como único pacote npm publicável, exports explícitos por subpath e apps/templates não publicados como pacotes da biblioteca.
- Next.js App Router para o starter e a documentação.
- Apache ECharts como candidato do motor de gráficos.
- `i18next` + `react-i18next` como base de tradução.
- React Hook Form como integração opcional, não requisito do pacote base.
- Vitest, Testing Library, Playwright e axe-core para a estratégia de testes.

## Decisões que permanecem abertas

### D01. Disponibilidade do namespace npm

**Decisão provisória confirmada:** marca `Midnight Indigo: UI`; pacote npm principal `@midnight-indigo/ui`; subpaths públicos no formato `@midnight-indigo/ui/charts`, `@midnight-indigo/ui/dashboard`, `@midnight-indigo/ui/forms` e equivalentes.

**Pendente antes do release:** confirmar que a conta/organização controla o scope `@midnight-indigo`, verificar disponibilidade e ajustar o repositório GitHub para `midnight-indigo-ui`. Se o scope não estiver disponível, registrar a alternativa antes de mudar os contratos/documentos.

### D02. Tipografia oficial

**Candidata inicial:** Inter. Precisamos decidir se a fonte será incluída via pacote de fontes com licença compatível, hospedada no starter por `next/font/local`, ou apenas declarada como prioridade com fallback. O template precisa funcionar sem chamadas externas para baixar fontes em runtime.

### D03. Estratégia final de styling e Next.js

Prototipar o motor de estilos recomendado pela versão selecionada do MUI e sua integração de cache no App Router. Revalidar Emotion/integração oficial, renderização em streaming, CSS no servidor, hidratação e compatibilidade com a versão de React adotada.

### D04. Motor de gráficos

ECharts é a recomendação inicial. Antes da decisão final, validar tamanho do bundle, licenças, acessibilidade, modularização de imports, gráficos exigidos, interações e manutenção de datasets grandes.

### D05. Exposição pública dos tokens

Decisão: tokens serão exportados por `@midnight-indigo/ui/tokens` e consumidos internamente pelos demais subpaths. Não haverá pacote npm independente de tokens na estratégia inicial. Reavaliar apenas se houver evidência real de que esse domínio precisa de ciclo de versão ou dependências próprias.

### D06. Estratégia de build

Escolher ferramenta de build após uma prova de conceito que publique ESM e declarations, preserve CSS e assets, suporte exports por subpath e valide tree-shaking no consumidor. Evitar escolher a ferramenta somente por popularidade. O artefato publicável inicial será um único pacote com vários pontos de entrada.

**Escolha provisória (F01, 11/10/2026):** tsdown 0.23 (rolldown), `unbundle`, ESM-only, declarations por entrada. Já validado: ESM + `.d.ts` por subpath, CSS copiado, publint `--strict`, attw e consumo via `NodeNext`/`Bundler`. Ainda falta validar: tree-shaking no bundle de um consumidor real e CSS/assets gerados a partir de tokens (F02/F16). Até lá, a decisão continua aberta.

### D07. Fonte de ícones

Comparar `@mui/icons-material` com uma alternativa modular. Verificar bundle gerado, semântica dos ícones, APIs de import e compatibilidade de licença.

### D08. Limites de suporte

Definir versões mínimas de Node.js, React, navegadores e assistive technologies antes do release beta. A baseline de pesquisa não equivale a uma política de suporte.

## Baseline de versões consultada

Em 8 de outubro de 2026, as fontes oficiais apontam React 19.3, Next.js 16.4 e Material UI 9 como versões atuais relevantes. Essa informação deve ser novamente verificada no início da implementação e na preparação de cada release; patch versions e a compatibilidade entre todas as dependências devem ser confirmadas por build e testes.
