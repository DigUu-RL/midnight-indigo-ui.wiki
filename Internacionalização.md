## Objetivo

Todos os textos fornecidos pela UI, charts e dashboard devem ser traduzíveis pelo consumidor. O formato público preferencial é JSON. `pt-BR` e `en-US` serão os primeiros locales mantidos pela biblioteca/template, mas o sistema não deve limitar os consumidores a esses idiomas.

## Convenção recomendada

A organização por domínio é forte recomendação, não obrigação:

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

## Implementação candidata

`i18next` e `react-i18next` podem resolver fallback, interpolação, pluralização e hooks. A biblioteca deve preservar uma API própria fina onde isso melhorar ergonomia, sem esconder recursos essenciais do ecossistema nem prender a arquitetura exclusivamente a Next.js.

## Critérios de aceitação

- Starter troca de `pt-BR` para `en-US` sem strings de template esquecidas.
- O consumidor adiciona um locale novo sem editar a biblioteca.
- A tradução de um componente padrão pode ser sobrescrita.
- Pluralização, interpolation e fallback têm testes.
- Conteúdo server-rendered e client-rendered usa configuração de locale compatível.
