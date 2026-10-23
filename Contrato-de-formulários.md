Formulários são parte central da biblioteca e não um apêndice do dashboard. Devem funcionar em qualquer aplicação React compatível, fora do starter, com componentes visuais consistentes, semântica nativa e integração opcional com gerenciadores de formulário.

## Princípios

- Labels reais e persistentes; placeholder nunca substitui label.
- Cada campo pode receber `id`, `name`, `label`, `description`/`helperText`, `error`, `required`, `disabled`, `readOnly`, `size` e `intent` quando aplicável.
- `aria-describedby` aponta para descrição e mensagem de erro; `aria-invalid` reflete o estado real.
- Estados de erro apresentam texto e/ou ícone além da cor.
- Compatibilidade com teclado, navegação por setas quando o padrão exige, IME, preenchimento automático e comportamento esperado do navegador.
- Controlado e não controlado quando fizer sentido, com API tipada que não crie comportamento ambíguo.
- Evitar encapsular todo componente nativo de modo a bloquear props essenciais sem fornecer alternativa documentada.

## Componentes planejados

### Campos básicos

- `FormField`: estrutura, label, descrição, conteúdo do campo e mensagem de erro.
- `TextField`: texto, `type` apropriado, label e adornments opcionais.
- `TextArea`: texto multilinha, resize configurável e contador opcional de caracteres.
- `NumberField`: número, `min`, `max`, `step`, mensagens e controles opcionais.
- `PasswordField`: alternância mostrar/ocultar com nome acessível e sem perder o valor/foco.
- `SearchField`: ação de limpar opcional e semântica de busca.
- `Select`: seleção de uma opção, placeholder e opção vazia claramente definida.
- `Combobox`/`Autocomplete`: busca, opções filtradas, estados loading/empty e navegação por teclado.
- `Checkbox`, `CheckboxGroup`, `RadioGroup` e `Switch`.
- `Slider`: valor atual anunciado e forma alternativa de inserir o valor quando o caso exigir precisão.
- `FileUpload`: escolher arquivos, validar limites e mostrar lista/remover itens; drag-and-drop nunca será a única forma.

### Data e opções avançadas

- `DatePicker`, `DateRangePicker`, `TimePicker` e `DateTimePicker` com locale.
- `SegmentedControl` quando semanticamente apropriado para poucas opções mutuamente exclusivas.
- `InputGroup` e adornments prefix/suffix sem quebrar o nome acessível.
- `Fieldset`/`Legend` para controles agrupados.
- `FormActions` e componentes de resumo de erros para formulários extensos.

As escolhas de picker e controles avançados devem respeitar licença MIT/OSS e não depender de recursos comerciais do MUI X. Componentes não essenciais poderão entrar após a primeira versão, mas precisam continuar no roadmap.

## Validação e estado

- O núcleo de UI não implementa um motor completo de validação de schemas.
- Aceitar mensagem `error` fornecida pelo consumidor e atributos nativos de validação.
- Oferecer integração documentada opcional com React Hook Form em subpath/adapter, sem tornar essa dependência obrigatória para o pacote base.
- Mostrar mensagens de validação no momento apropriado, inclusive após submit e quando um campo tocado for invalidado, conforme regra configurada.
- Suportar validação assíncrona sem anunciar erros repetidamente a cada keystroke.
- Estados de formulário: idle, submitting, submitted, success e submission error quando aplicáveis.
- Enviar dados e validação continua sendo responsabilidade da aplicação consumidora.

## Exemplo conceitual

```tsx
<FormField
  name="email"
  label="Email address"
  description="We will only use this to contact you."
  error={errors.email?.message}
  required
>
  <TextField autoComplete="email" type="email" />
</FormField>
```

**Decidido no F06:** os campos recebem as propriedades comuns diretamente (`<TextField label error required />`); `FormField` é público apenas para controles próprios do consumidor, por render function que entrega `id`, `aria-describedby`, `aria-invalid`, `required`, `disabled` e `readOnly`. Um único padrão.

## Critérios de aceitação gerais

- Labels e descrições são associadas corretamente ao controle.
- Erro é anunciado de forma útil pelo leitor de tela e não depende da cor.
- Navegação por teclado funciona em todos os controles compostos.
- Submit com erro move o foco de forma previsível ou fornece resumo de erros navegável, sem roubar foco inesperadamente.
- Desabilitado, somente leitura, obrigatório, loading e invalid são estados distintos.
- Campos respeitam `prefers-reduced-motion` e zoom/reflow.
- Integração com React Hook Form é coberta por exemplos e testes de consumidor.
- Traduções padrão de required/error/empty/loading são substituíveis; strings não ficam hardcoded.


## Implementação (F06)

Referência completa: [`packages/ui/docs/forms.md`](https://github.com/DigUu-RL/midnight-indigo-ui/blob/main/packages/ui/docs/forms.md).

- **`@midnight-indigo/ui/forms`**: `FormField`, `Fieldset`, `FormActions`, `TextField`, `TextArea`, `NumberField`, `PasswordField`, `SearchField`, `Select` (nativo), `Combobox` (padrão combobox da APG, teclado do `useAutocomplete` do MUI), `Checkbox`, `CheckboxGroup`, `RadioGroup`, `Switch`, `Slider` (nativo, com slot para valor preciso), `FileUpload` (input nativo; drag-and-drop é complemento), `Form`, `ErrorSummary` e `SubmitButton`.
- **Checkbox e Switch**: `label` (em negrito, o que o controle ativa) e `description` (o que acontece quando ativo) são opcionais; sem `label`, o nome vem de `aria-label`/`aria-labelledby` e um controle sem nome nenhum lança erro.
- **Validação**: `Form` (`noValidate`) converte as restrições nativas em mensagens traduzíveis e soma `validate` síncrono ou assíncrono; após um submit com erro, o resumo recebe foco uma vez e os campos são revalidados no blur, sem mover foco nem usar live regions. Estados: `idle`, `validating`, `invalid`, `submitting`, `success`, `error`; sucesso em `role=status`, falha de envio em `role=alert`.
- **`@midnight-indigo/ui/forms/date-pickers`**: `DatePickersProvider` (locale date-fns), `DatePicker`, `DateRangePicker`, `TimePicker`, `DateTimePicker`. Campos da biblioteca (mesmo quadro, rótulo, descrição e erro dos outros campos) com painel próprio: a data é digitada na ordem do idioma (separadores automáticos) ou escolhida no painel, que abre num clique no campo sem tirar o foco dele. O painel tem períodos predefinidos à esquerda, que rolam dentro da altura dos calendários; calendário com setas e listas de mês e ano (anos virtualizados, crescendo com a rolagem); dois meses lado a lado no intervalo, com prévia sob o ponteiro e `maxDays`; e rodapé com Limpar, Cancelar (`outline`, `brand`) e Aplicar (`solid`, `official`). A escolha só chega ao campo com Aplicar. A troca de mês desliza os dias suavemente na direção da navegação. Textos são component labels (`datePicker`), traduzidos pelo `I18nProvider`.
- **`@midnight-indigo/ui/forms/react-hook-form`**: `useFieldController`, `useCheckedController`, `toErrorSummaryItems`.
- **Textos**: todo texto padrão tem `labels` com defaults exportados (`defaultFormLabels`, `defaultComboboxLabels`, ...); textos com números são funções.
- **Fora desta entrega**: `SegmentedControl`, `InputGroup` separado (prefixo/sufixo já cobrem o caso comum) e Combobox de seleção múltipla continuam no roadmap.
