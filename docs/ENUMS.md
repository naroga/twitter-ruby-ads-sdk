# Enums e Utilitários

> **Baseline** — gerado a partir do código em 2026-05-13.
> Reviewed-by: TBD. Refine antes de tratar como autoritativo.

## Propósito

Constantes globais, helpers de coerção, aliases legados e ponte para a REST API
v1.1 do Twitter (não-Ads).

## Enums (`lib/twitter-ads/enum.rb`)

Todos sob `module TwitterAds::Enum`:

| Módulo                | Valores principais                                          | Linha |
|-----------------------|-------------------------------------------------------------|-------|
| `Objective`           | `APP_INSTALLS`, `FOLLOWERS`, `WEBSITE_CLICKS`, etc.         | 9     |
| `Product`             | `PROMOTED_ACCOUNT`, `PROMOTED_TWEETS`                       | 21    |
| `Placement`           | `ALL_ON_TWITTER`, `TWITTER_SEARCH`, `PUBLISHER_NETWORK`, ...| 26    |
| `BidUnit`             | `APP_CLICK`, `ENGAGEMENT`, `LINK_CLICK`, ...                | 63    |
| `BidType`             | `MAX`, `AUTO`, `TARGET`                                     | 74    |
| `ChargeBy`            | espelha `BidUnit`                                           | 80    |
| `MetricGroup`         | `ENGAGEMENT`, `WEB_CONVERSION`, `MOBILE_CONVERSION`, ...    | 91    |
| `JobStatus`           | `QUEUED`, `PROCESSING`, `UPLOADING`, `SUCCESS`, `FAILED`    | 101   |
| `Entity`              | `ACCOUNT`, `CAMPAIGN`, `LINE_ITEM`, `PROMOTED_TWEET`, ...   | 109   |
| `EntityStatus`        | `ACTIVE`, `DRAFT`, `PAUSED`                                 | 120   |
| `CreativeType`        | `BANNER`, `INTERSTITIAL`, `PREROLL`, ...                    | 126   |
| `MediaCategory`       | `AMPLIFY_VIDEO`, `TWEET_GIF`, `TWEET_IMAGE`, `TWEET_VIDEO`  | 138   |
| `MediaType`           | `GIF`, `IMAGE`, `VIDEO`                                     | 145   |
| `Optimizations`       | `APP_CLICKS`, `APP_INSTALLS`, `DEFAULT`, ...                | 151   |
| `Granularity`         | `HOUR`, `DAY`, `TOTAL`                                      | 159   |
| `AgeBucket`           | faixas `AGE_13_TO_24` ... `AGE_OVER_50`                     | 165   |
| `Events`              | `MUSIC_AND_ENTERTAINMENT`, `SPORTS`, ...                    | 188   |
| `Sentiment`           | `ALL`, `POSITIVE_ONLY`                                      | 196   |
| `TAListTypes`         | `EMAIL`, `DEVICE_ID`, `TWITTER_ID`, `HANDLE`, `PHONE_NUMBER`| 201   |
| `TAOperations`        | `ADD`, `REMOVE`, `REPLACE`                                  | 209   |
| `PermissionLevel`     | `READ_ONLY`, `READ_WRITE`                                   | 215   |
| `TrackingPartner`     | `DOUBLE_CLICK`                                              | 220   |
| `ConversationType`    | `EVENT`, `HANDLE`, `HASHTAG`                                | 224   |
| `LookalikeExpansion`  | `DEFINED`, `EXPANDED`                                       | 230   |
| `TweetType`           | `DRAFT`, `PUBLISHED`, `SCHEDULED`                           | 235   |
| `TimelineType`        | `ALL`, `NULLCAST`, `ORGANIC`                                | 241   |

## `Placement.valid_combinations` (deprecated)

`Placement` reabre o módulo para definir `valid_combinations(client,
product_type)` — emite warn de deprecação e delega para `LineItem.placements`.
(`lib/twitter-ads/enum.rb:38-61`)

## Aliases legados (`lib/twitter-ads/legacy.rb`)

Exposições top-level mantidas para retrocompatibilidade (a serem removidas em
v1.0.0 segundo o comentário do arquivo):

- `TwitterAds::Objective = TwitterAds::Enum::Objective`
- `TwitterAds::Product = TwitterAds::Enum::Product`
- `TwitterAds::Placement = TwitterAds::Enum::Placement`

(`lib/twitter-ads/legacy.rb:5-7`)

## Utils (`lib/twitter-ads/utils.rb`)

Funções de módulo em `TwitterAds::Utils`:

- `to_bool(object)` — string `"false"` (case-insensitive) → `false`; demais
  via `!!object`. (`utils.rb:17`)
- `to_time(time, granularity = nil, utc_offset = nil)` — ISO8601 com
  truncamento por `:hour`/`:day`. (`utils.rb:30`)
- `symbolize!(object)` — symbolifica recursivamente chaves Hash; muta
  `object`. (`utils.rb:49`)
- `deprecated(name, opts)` — `warn` formatado para depreciações.
  (`utils.rb:66`)
- `extract_response_headers(headers)` — extrai apenas headers `x-*`,
  converte para snake_case sem prefixo, parse numérico quando aplicável.
  (`utils.rb:73`)
- `flatten_params(args)` — junta arrays não-vazios com vírgula in-place.
  (`utils.rb:85`)

## REST API v1.1 (`lib/twitter-ads/restapi.rb`)

`TwitterRestApi::UserIdLookup` — ponte para `api.twitter.com/1.1/users/show.json`,
útil para `screen_name` → user ID. Define seu próprio `DOMAIN` que sobrescreve
o domínio Ads via `domain:` opt do `Request`.
(`lib/twitter-ads/restapi.rb:5,15-26`; ver leitura em
`lib/twitter-ads/http/request.rb:64`)

## Lacunas conhecidas

- TBD: `ChargeBy` é cópia literal de `BidUnit` (`enum.rb:80-89` vs. `63-72`) —
  consolidar?
- TBD: `legacy.rb` promete remoção em v1.0.0, mas a gem está em 7.0.0
  (`lib/twitter-ads/version.rb:5`). O alvo de remoção foi adiado? Atualizar o
  comentário ou remover de fato.
- TBD: `Utils.symbolize!` muta o argumento — todos os callers (ex.:
  `Response#initialize`) tratam corretamente?

## Testes

- `spec/twitter-ads/utils_spec.rb`
- `spec/twitter-ads/placements_spec.rb`
