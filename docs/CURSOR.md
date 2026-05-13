# Cursor

> **Baseline** — gerado a partir do código em 2026-05-13.
> Reviewed-by: TBD. Refine antes de tratar como autoritativo.

## Propósito

Iterador preguiçoso (`Enumerable`) para listagens paginadas da Ads API. Cada
chamada de `each` pode disparar `fetch_next` enquanto `next_cursor` estiver
presente no body.

## Superfície pública

- `Cursor.new(klass, request, opts = {})` — executa o primeiro request no
  construtor. (`lib/twitter-ads/cursor.rb:21`)
- `#each(offset = 0)` — yielda elementos; recursivo até esgotar.
  (`lib/twitter-ads/cursor.rb:59`)
- `#next` — fetch da próxima página apenas. (`lib/twitter-ads/cursor.rb:47`)
- `#last` — esgota o cursor e retorna o último elemento.
  (`lib/twitter-ads/cursor.rb:37`)
- `#exhausted?` — true quando `@next_cursor` é falsy.
  (`lib/twitter-ads/cursor.rb:75`)
- `#count` / `#size` — preferem `@total_count` (header), fallback para tamanho
  acumulado. (`lib/twitter-ads/cursor.rb:84`)
- Delegações para `@collection`: `:first`, `:[]`. (`lib/twitter-ads/cursor.rb:10`)

## Invariantes visíveis

- Construtor exige um `Request` (lê `client`, `method`, `resource`, `options`
  dele). (`lib/twitter-ads/cursor.rb:22-26`)
- Hidratação: se `@klass.method_defined?(:from_response)` (ou seja, inclui DSL),
  cada item é instanciado com `*@options[:init_with]`; senão é empilhado cru.
  (`lib/twitter-ads/cursor.rb:122-127`)
- Headers `x-*` são expostos como accessors na singleton class do cursor.
  (`lib/twitter-ads/cursor.rb:116-119`)
- `total_count` só é atribuído se o body trouxer a chave `:total_count`.
  (`lib/twitter-ads/cursor.rb:114`)

## Dependências

- `lib/twitter-ads/utils.rb` — `extract_response_headers`.
- `lib/twitter-ads/http/request.rb` — para `fetch_next`.

## Lacunas conhecidas

- TBD: `each(offset)` chama `each(offset, &Proc.new)` (linha 65) — `Proc.new`
  sem bloco está deprecated em Ruby 3+. Documentar limite de versão.
- TBD: `next` em cursor exausto retorna `@collection` inteiro
  (`cursor.rb:48`) — comportamento consistente com clientes que iteram chamando
  `next` repetidamente?

## Testes

- `spec/twitter-ads/cursor_spec.rb`
