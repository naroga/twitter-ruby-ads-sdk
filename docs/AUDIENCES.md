# Audiences

> **Baseline** — gerado a partir do código em 2026-05-13.
> Reviewed-by: TBD. Refine antes de tratar como autoritativo.

## Propósito

Audiências customizadas (Tailored Audiences) e permissões de compartilhamento
entre contas.

## Superfície pública

- `TwitterAds::TailoredAudience` — DSL + Resource (sem Persistence).
  (`lib/twitter-ads/audiences/tailored_audience.rb:5-8`)
- `TailoredAudience.create(account, name)` — POST em
  `/<v>/accounts/<id>/tailored_audiences`. (`lib/twitter-ads/audiences/tailored_audience.rb:68`)
- `TailoredAudience#delete!` — DELETE; sobrescreve o do mixin.
  (`lib/twitter-ads/audiences/tailored_audience.rb:88`)
- `TailoredAudience#users(params)` — POST em `.../tailored_audiences/<id>/users`
  com body JSON e `Content-Type: application/json`. Retorna
  `[success_count, total_count]`.
  (`lib/twitter-ads/audiences/tailored_audience.rb:126`)
- `TwitterAds::TailoredAudiencePermission` — classe irmã para permissões.
  (`lib/twitter-ads/audiences/tailored_audience.rb:142`)
- `TailoredAudiencePermission.all(account, tailored_audience_id, opts)` — GET
  paginado. (`lib/twitter-ads/audiences/tailored_audience.rb:185`)
- `TailoredAudiencePermission#save` — POST.
  (`lib/twitter-ads/audiences/tailored_audience.rb:206`)
- `TailoredAudiencePermission#delete!` — DELETE.
  (`lib/twitter-ads/audiences/tailored_audience.rb:226`)

## Constantes públicas

- `LIST_TYPES = %w(EMAIL DEVICE_ID TWITTER_ID HANDLE PHONE_NUMBER)`.
  (`lib/twitter-ads/audiences/tailored_audience.rb:36`)
- `OPERATIONS = %w(ADD REMOVE REPLACE)`.
  (`lib/twitter-ads/audiences/tailored_audience.rb:44`)

Espelham `TAListTypes` e `TAOperations` em `lib/twitter-ads/enum.rb:201,209`.

## Invariantes visíveis

- `users` espera um array de operações já no formato JSON da Ads API; o SDK
  apenas serializa via `to_json`. (`lib/twitter-ads/audiences/tailored_audience.rb:133`)
- `TailoredAudiencePermission#save` é POST puro (sem fork PUT/POST como em
  `Persistence#save`) — não inclui o mixin.
  (`lib/twitter-ads/audiences/tailored_audience.rb:206-214`)

## Dependências

- `lib/twitter-ads/http/request.rb` — todos os métodos chamam `Request.new`.
- `lib/twitter-ads/cursor.rb` — `TailoredAudiencePermission.all`.

## Lacunas conhecidas

- TBD: `TailoredAudience` declara constantes públicas `LIST_TYPES`/`OPERATIONS`
  redundantes com `Enum::TAListTypes`/`TAOperations`. Há intenção de remover
  uma das duas?
- TBD: a docstring de `users` (`tailored_audience.rb:94`) diz "private API and
  requires whitelisting". Esse status ainda vale na API v7?

## Testes

- `spec/twitter-ads/audiences/tailored_audience_spec.rb`
