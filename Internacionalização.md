## Objetivo

Todos os textos fornecidos pela UI, charts e dashboard devem ser traduzíveis pelo consumidor. O formato público preferencial é JSON. `pt-BR` e `en-US` serão os primeiros locales mantidos pela biblioteca/template, mas o sistema não deve limitar os consumidores a esses idiomas.

## Convenção recomendada

A organização por domínio é forte recomendação, não obrigação. Chaves sempre em camelCase; plurais e contextos como objetos aninhados:

```json
{
  "text": {
    "name": "Nome",
    "search": "Pesquisar"
  },
  "user": {
    "name": "Nome do usuário",
    "email": "Endereço de e-mail"
  },
  "form": {
    "required": "Este campo é obrigatório",
    "invalid": "Revise este campo"
  },
  "navigation": {
    "openMenu": "Abrir menu"
  }
}
```

A estrutura final das mensagens internas deve evitar conflito entre namespace global e namespaces da biblioteca. Os consumidores podem usar a organização de chaves que já possuem.

## Requisitos

- Registrar locale padrão e fallback explícito.
- Carregar resources de forma estática ou dinâmica sem exigir uma rede/CDN.
- Suportar interpolação e pluralização.
- Não concatenar fragmentos traduzíveis de frases em código.
- Formatadores de data, número e moeda devem respeitar locale/time zone fornecidos.
- Textos do dashboard, paginação, vazio, loading, validações e descrições acessíveis incluídos.
- Componentes permitem override de label/mensagem pelo consumidor.
- Keys inexistentes têm comportamento previsível em dev e não tornam a UI inutilizável em produção.
- Com Next.js, documentar a configuração para evitar mismatch de locale/hidratação.
- Não inferir que locale equivale a timezone ou moeda.

## Implementação (F11)

Subpath `@midnight-indigo/ui/i18n`, sobre `i18next` e `react-i18next` (peers opcionais; nenhum outro subpath os carrega). Referência completa da API em [`packages/ui/docs/i18n.md`](https://github.com/DigUu-RL/midnight-indigo-ui/blob/main/packages/ui/docs/i18n.md).

- `I18nProvider` (Client Component) recebe `locale`, `fallbackLocale`, `resources`, `loadMessages`, `timeZone`, `currency` e `onMissingKey`; cria uma instância própria do i18next (nunca a global) e a compartilha com o `react-i18next` (`useTranslation` e `Trans` funcionam dentro dele).
- `useI18n(namespace?)` devolve `t`, `rich`, `plain`, `changeLocale`, a instância e os formatadores; `useFormatters()` só os formatadores; `createI18n` e `createFormatters` servem fora do React (Server Components, scripts, testes).
- **Chaves sempre em camelCase.** Plurais e contextos são objetos aninhados (`resultCount: { zero, one, many, other }`, `sorted: { ascending, descending }`): o provider define `pluralSeparator` e `contextSeparator` como `.`, então nenhum `_one`/`_other` aparece nos JSON.
- **Textos dos componentes:** cada componente lê, nesta ordem, a prop `labels`, o provider e o default em inglês, por um contexto interno sem dependência. O provider monta esses textos do namespace `midnight-indigo`, publicado em pt-BR e en-US com cobertura completa (um teste confere chaves e categorias de plural de cada idioma). Para sobrescrever, basta repetir a chave nos `resources` da aplicação; para um locale novo, enviar suas mensagens (o que faltar vem do `fallbackLocale`).
- **Formatação:** `Intl` com locale, fuso e moeda informados explicitamente. Formatar data sem `timeZone` ou moeda sem `currency` lança `FormattersConfigurationError` em vez de usar o fuso da máquina. `{{value, datetime}}` e `{{value, currency}}` nas mensagens usam a mesma configuração.
- **Chave ausente:** reportada uma vez por chave (`console.warn` por padrão) e renderizada como a própria chave; texto da biblioteca ausente volta ao default em inglês.
- **SSR:** locale, mensagens do primeiro render, fuso e moeda chegam como props do servidor. Teste renderiza no servidor em UTC, hidrata em outro fuso e confirma ausência de mismatch; o starter passa o locale da rota ao provider (ver **Starter (F13)**).
- **Dashboard (F12):** os textos do próprio shell (`dashboardLayout.skipToContent`, `filterBar.clear`) estão no namespace `midnight-indigo`; os do `Sidebar` podem vir também de `navigation.labels`. Todos os textos do starter estão em `src/messages/en-us.json` e `pt-br.json`, com as mesmas chaves e as categorias de plural de cada idioma (teste no starter).

- **Starter (F13):** o locale é o primeiro segmento da URL (`/en-us`, `/pt-br`) e cada página é gerada por locale. Um `proxy.ts` manda caminhos sem locale para o idioma escolhido nos links de idioma (cookie `locale`, gravado só no clique) ou o preferido pelo navegador (`Accept-Language`, com o mesmo idioma em outra região valendo: `pt-PT` → `pt-br`), senão inglês. Server Components traduzem com `createI18n` (uma instância por requisição e locale, via React `cache`); o navegador recebe só as mensagens do locale renderizado. Fuso (`America/Sao_Paulo`) e moeda (`BRL`) são do negócio, iguais nos dois idiomas. A 404 também é traduzida (`app/global-not-found.tsx`, com o locale passado pelo proxy). Testes renderizam cada página nos dois idiomas e reprovam qualquer chave de mensagem no HTML; no navegador, a troca de idioma mantém a página e os textos dos componentes seguem o idioma. A galeria de componentes (`/gallery`) é referência para desenvolvedores e fica só em inglês.

- **Mensagens ricas (F21):** negrito, ênfase, código ou link em parte de uma frase ficam na própria tradução como tags (`"Gostou? <link>Exporte o tema</link>"`), para que cada idioma mantenha a frase inteira, na sua ordem. `rich(key, values, tags)` (de `useI18n`, de `RichMessage`, ou de `createRichTranslator(t)` no servidor) devolve elementos React; `plain(key, values)` devolve o texto sem tags para `aria-label`, `title`, toasts e metadados. Valores interpolados são sempre texto. Mensagem malformada não quebra a renderização: aparece como texto e gera aviso em desenvolvimento. O starter usa tags em textos dos dois idiomas, e um teste reprova a chave cujas tags diferem entre en-us e pt-br. Referência em [`packages/ui/docs/rich-messages.pt-BR.md`](https://github.com/DigUu-RL/midnight-indigo-ui/blob/main/packages/ui/docs/rich-messages.pt-BR.md).

## Critérios de aceitação

- Starter troca de `pt-BR` para `en-US` sem strings de template esquecidas.
- O consumidor adiciona um locale novo sem editar a biblioteca.
- A tradução de um componente padrão pode ser sobrescrita.
- Pluralização, interpolation e fallback têm testes.
- Conteúdo server-rendered e client-rendered usa configuração de locale compatível.
