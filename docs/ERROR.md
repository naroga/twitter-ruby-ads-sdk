# Error

> **Baseline** — gerado a partir do código em 2026-05-13.
> Reviewed-by: TBD. Refine antes de tratar como autoritativo.

## Propósito

Hierarquia de exceções tipadas a partir do status HTTP da resposta.

## Superfície pública

- `TwitterAds::Error < StandardError` — base; `attr_reader :code, :headers,
  :response, :details`. (`lib/twitter-ads/error.rb:6,8`)
- `Error.from_response(object)` — instancia a subclasse correspondente ao
  `object.code`, ou `Error` para códigos desconhecidos.
  (`lib/twitter-ads/error.rb:51`)
- Subclasses concretas:

| Status | Classe                                | Linha |
|--------|---------------------------------------|-------|
| 400    | `TwitterAds::BadRequest`              | 69    |
| 401    | `TwitterAds::NotAuthorized`           | 66    |
| 403    | `TwitterAds::Forbidden`               | 67    |
| 404    | `TwitterAds::NotFound`                | 68    |
| 429    | `TwitterAds::RateLimit`               | 71    |
| 500    | `TwitterAds::ServerError`             | 61    |
| 503    | `TwitterAds::ServiceUnavailable`      | 62    |

Hierarquia: `ServerError < Error`, `ServiceUnavailable < ServerError`,
`ClientError < Error`, e `NotAuthorized`/`Forbidden`/`NotFound`/`BadRequest`/
`RateLimit < ClientError`. (`lib/twitter-ads/error.rb:60-69,71`)

## Invariantes visíveis

- Dois construtores reconhecidos:
  - `Error.new(response)` — extrai `@code`, `@response`, e
    `@details = body[:errors]` se body é Hash com chave `:errors`.
    (`lib/twitter-ads/error.rb:11-14`)
  - `Error.new(response, details, code)` — assinatura usada por
    `PromotedTweet#validate` (vide `lib/twitter-ads/creative/promoted_tweet.rb:79`).
    (`lib/twitter-ads/error.rb:15-19`)
- `RateLimit#reset_at` — extrai `x-account-rate-limit-reset` ou
  `x-rate-limit-reset`, em segundos epoch (Integer).
  (`lib/twitter-ads/error.rb:74-79`)

## Dependências

- Consumido por `lib/twitter-ads/http/request.rb:151` (`handle_error`).

## Lacunas conhecidas

- TBD: `from_response` resolve a subclasse via string com `class_eval`
  (`lib/twitter-ads/error.rb:52`) — substituir por `Object.const_get` é mais
  rápido e explícito. Avaliar migração.
- TBD: `RateLimit#initialize` chama `header.first.to_i` (`error.rb:78`); falha
  se o header já vier como string (não array). Verificar contratos do Net::HTTP.

## Testes

- Cobertura indireta via `spec/twitter-ads/rate_limit_spec.rb`,
  `spec/twitter-ads/retry_count_spec.rb`.
