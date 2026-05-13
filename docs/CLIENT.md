# Cliente

> **Baseline** — gerado a partir do código em 2026-05-13.
> Reviewed-by: TBD. Refine antes de tratar como autoritativo.

## Propósito

Entrada de credenciais OAuth e fábrica de `Account`. Concentra opções globais de
runtime (sandbox, trace, retries, rate limit) que `Request` consulta em
`@client.options`.

## Superfície pública

- `TwitterAds::Client.new(consumer_key, consumer_secret, access_token, access_token_secret, opts = {})`
  — valida que as 4 credenciais estão presentes. (`lib/twitter-ads/client.rb:32`)
- `Client#accounts(id = nil, opts = {})` — retorna `Account.load` quando `id`
  presente, senão `Account.all` (Cursor). (`lib/twitter-ads/client.rb:80`)
- `Client#logger` — devolve um `Logger` em STDOUT com progname `twitter-ads`.
  (`lib/twitter-ads/client.rb:47`)
- `TwitterAds::API_VERSION` — constante `'7'` usada por todas as URLs.
  (`lib/twitter-ads/client.rb:6`)

## Opções consumidas em outros pontos

| Opção                 | Default        | Local de leitura                                 |
|-----------------------|----------------|--------------------------------------------------|
| `:sandbox`            | `false`        | `lib/twitter-ads/http/request.rb:64`             |
| `:trace`              | `false`        | `lib/twitter-ads/http/request.rb:81,105`         |
| `:handle_rate_limit`  | `false`        | `lib/twitter-ads/http/request.rb:74`             |
| `:retry_max`          | `0`            | `lib/twitter-ads/http/request.rb:75`             |
| `:retry_delay`        | `1500` (ms)    | `lib/twitter-ads/http/request.rb:76`             |
| `:retry_on_status`    | `[500, 503]`   | `lib/twitter-ads/http/request.rb:77`             |

## Invariantes visíveis

- `validate` levanta `ArgumentError` se qualquer das 4 credenciais estiver `nil`.
  (`lib/twitter-ads/client.rb:86`)
- `accounts(nil)` devolve um `Cursor`; passando `id` devolve uma instância única.
  (`lib/twitter-ads/client.rb:80-82`)

## Dependências

- `lib/twitter-ads/account.rb` — para `Account.load` e `Account.all`.

## Lacunas conhecidas

- TBD: `:options` é dobrado dentro de `opts` em `initialize` (`opts.fetch(:options, {})`,
  `client.rb:37`) — é intencional o nesting `{ options: { sandbox: true } }` ou
  resquício histórico?
- TBD: por que `retry_delay / 1000` (`request.rb:100`) não usa `retry_delay.to_f`?
  Em `Integer / Integer` o resultado é truncado.

## Testes

- `spec/twitter-ads/client_spec.rb`
- `spec/twitter-ads/retry_count_spec.rb`
- `spec/twitter-ads/rate_limit_spec.rb`
