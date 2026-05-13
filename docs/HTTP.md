# HTTP

> **Baseline** — gerado a partir do código em 2026-05-13.
> Reviewed-by: TBD. Refine antes de tratar como autoritativo.

## Propósito

Envoltório fino sobre `Net::HTTP` + gem `oauth`. Concentra: composição de URL,
assinatura OAuth 1.0a, retries de status 5xx, espera por rate limit (429), trace
de log e parsing/erros do retorno.

## Superfície pública

- `TwitterAds::Request.new(client, method, resource, opts = {})` — instancia.
  (`lib/twitter-ads/http/request.rb:39`)
- `Request#perform` — executa e devolve `Response` ou levanta `TwitterAds::Error`
  (via `handle_error`). (`lib/twitter-ads/http/request.rb:56,150`)
- `TwitterAds::Response.new(code, headers, body)` — parse JSON, fallback para
  body cru se `MultiJson::ParseError`. (`lib/twitter-ads/http/response.rb:26`)
- `Response#error?` — true para códigos 400–599. (`lib/twitter-ads/http/response.rb:56`)

## Constantes internas

- `HTTP_METHOD` — mapa `:get`/`:post`/`:put`/`:delete` →
  `Net::HTTP::{Get,Post,Put,Delete}`. (`lib/twitter-ads/http/request.rb:11`)
- `DEFAULT_DOMAIN = 'https://ads-api.twitter.com'`,
  `SANDBOX_DOMAIN = 'https://ads-api-sandbox.twitter.com'` — todas três marcadas
  `private_constant`. (`lib/twitter-ads/http/request.rb:18-21`)

## Invariantes visíveis

- Domínio resolvido: `opts[:domain]` > `:sandbox` ? `SANDBOX_DOMAIN` :
  `DEFAULT_DOMAIN`. `:domain` em opts **sobrepõe** sandbox.
  (`lib/twitter-ads/http/request.rb:62-66`)
- Retry de rate limit: ativo apenas se `client.options[:handle_rate_limit]`;
  dorme `(reset_at - now) + 5` segundos antes de retentar.
  (`lib/twitter-ads/http/request.rb:87-95`)
- Retry genérico: apenas para status em `retry_on_status` (default `[500, 503]`).
  (`lib/twitter-ads/http/request.rb:98-103`)
- Body é logado apenas quando o domínio é `DEFAULT_DOMAIN` ou `SANDBOX_DOMAIN`;
  para outros (ex.: `upload.twitter.com`) escreve `Body: **OMITTED**`.
  (`lib/twitter-ads/http/request.rb:141-147`)
- Erros: `code >= 400` levanta a subclasse correspondente via
  `TwitterAds::Error.from_response`. (`lib/twitter-ads/http/request.rb:150`,
  `lib/twitter-ads/error.rb:51`)

## User-Agent

`twitter-ads version: <VERSION> platform: <ENGINE> <VERSION> (<PLATFORM>)`
(`lib/twitter-ads/http/request.rb:126`).

## Dependências

- gem `oauth` — `OAuth::Consumer`/`OAuth::AccessToken` em
  `lib/twitter-ads/http/request.rb:70-72`.
- gem `multi_json` — `MultiJson.load` em `lib/twitter-ads/http/response.rb:33`.
- `lib/twitter-ads/utils.rb` — `symbolize!` em
  `lib/twitter-ads/http/response.rb:33`.

## Lacunas conhecidas

- TBD: `retry_count += 1` em `request.rb:103` só executa se o status estiver na
  lista de retry; quando `retry_max > 0` e o status **não** é elegível, o loop
  já fez `break`. Mas se `retry_max == 0`, `retry_count` nunca incrementa — o
  loop está correto, mas o fluxo é difícil de auditar. Vale uma revisão.
- TBD: o `sleep(retry_delay / 1000)` (`request.rb:100`) usa divisão inteira;
  delays < 1000ms ficam em 0 (sem espera). Bug ou esperado?
- TBD: `Response#initialize` sobrescreve `@body` com `raw_body` em parse error,
  mas então `[:errors]` em `Error#initialize` falha — testar com payload não-JSON
  de 4xx.

## Testes

- `spec/twitter-ads/retry_count_spec.rb`
- `spec/twitter-ads/rate_limit_spec.rb`
