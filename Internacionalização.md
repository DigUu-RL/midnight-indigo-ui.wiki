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
- `useI18n(namespace?)` devolve `t`, `changeLocale`, a instância e os formatadores; `useFormatters()` só os formatadores; `createI18n` e `createFormatters` servem fora do React (Server Components, scripts, testes).
- **Chaves sempre em camelCase.** Plurais e contextos são objetos aninhados (`resultCount: { zero, one, many, other }`, `sorted: { ascending, descending }`): o provider define `pluralSeparator` e `contextSeparator` como `.`, então nenhum `_one`/`_other` aparece nos JSON.
- **Textos dos componentes:** cada componente lê, nesta ordem, a prop `labels`, o provider e o default em inglês, por um contexto interno sem dependência. O provider monta esses textos do namespace `midnight-indigo`, publicado em pt-BR e en-US com cobertura completa (um teste confere chaves e categorias de plural de cada idioma). Para sobrescrever, basta repetir a chave nos `resources` da aplicação; para um locale novo, enviar suas mensagens (o que faltar vem do `fallbackLocale`).
- **Formatação:** `Intl` com locale, fuso e moeda informados explicitamente. Formatar data sem `timeZone` ou moeda sem `currency` lança `FormattersConfigurationError` em vez de usar o fuso da máquina. `{{value, datetime}}` e `{{value, currency}}` nas mensagens usam a mesma configuração.
- **Chave ausente:** reportada uma vez por chave (`console.warn` por padrão) e renderizada como a própria chave; texto da biblioteca ausente volta ao default em inglês.
- **SSR:** locale, mensagens do primeiro render, fuso e moeda chegam como props do servidor. Teste renderiza no servidor em UTC, hidrata em outro fuso e confirma ausência de mismatch; o starter já envolve a aplicação com o provider (`en-US`; a troca pt-BR/en-US pela rota é do F13).
- **Dashboard (F12):** os textos do próprio shell (`dashboardLayout.skipToContent`, `filterBar.clear`) estão no namespace `midnight-indigo`; os do `Sidebar` podem vir também de `navigation.labels`. Todos os textos da demonstração `/dashboard` do starter estão em `src/messages/en-us.json` e `pt-br.json`, com as mesmas chaves e as categorias de plural de cada idioma (teste no starter).

## Critérios de aceitação

- Starter troca de `pt-BR` para `en-US` sem strings de template esquecidas.
- O consumidor adiciona um locale novo sem editar a biblioteca.
- A tradução de um componente padrão pode ser sobrescrita.
- Pluralização, interpolation e fallback têm testes.
- Conteúdo server-rendered e client-rendered usa configuração de locale compatível.
