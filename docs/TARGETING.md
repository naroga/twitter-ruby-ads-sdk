# Targeting

> **Baseline** — gerado a partir do código em 2026-05-13.
> Reviewed-by: TBD. Refine antes de tratar como autoritativo.

## Propósito

Dois subpacotes complementares ao módulo `campaign/`:

1. `lib/twitter-ads/targeting/` — `AudienceSummary` (estimativa de tamanho).
2. `lib/twitter-ads/targeting_criteria/` — catálogos somente-leitura usados
   como valores de `targeting_value` em `TargetingCriteria`.

## `AudienceSummary` (`lib/twitter-ads/targeting/audience_summary.rb`)

- Módulo (não classe) com `include TwitterAds::DSL` e
  `include TwitterAds::Resource`. (`audience_summary.rb:6-8`)
- `RESOURCE = "/<v>/accounts/%{account_id}/audience_summary"`
  (`audience_summary.rb:10`).
- `self.fetch(account, params)` — POST com `Content-Type: application/json`
  e body JSON; retorna `response.body[:data]`.
  (`audience_summary.rb:32-42`)

## Catálogos de critérios (`lib/twitter-ads/targeting_criteria/`)

Cada classe é DSL + Resource somente leitura (apenas `RESOURCE_COLLECTION`,
sem `RESOURCE` de item) e expõe `name`, `targeting_type`, `targeting_value` e
metadados específicos:

| Classe              | Arquivo                                                   | Endpoint                                          |
|---------------------|-----------------------------------------------------------|---------------------------------------------------|
| `AppStoreCategory`  | `targeting_criteria/app_store_category.rb`                | `targeting_criteria/app_store_categories`         |
| `Conversation`      | `targeting_criteria/conversation.rb`                      | `targeting_criteria/conversations`                |
| `Device`            | `targeting_criteria/device.rb`                            | `targeting_criteria/devices`                      |
| `Event`             | `targeting_criteria/event.rb`                             | `targeting_criteria/events`                       |
| `Interest`          | `targeting_criteria/interest.rb`                          | `targeting_criteria/interests`                    |
| `Language`          | `targeting_criteria/language.rb`                          | `targeting_criteria/languages`                    |
| `Location`          | `targeting_criteria/location.rb`                          | `targeting_criteria/locations`                    |
| `NetworkOperator`   | `targeting_criteria/network_operator.rb`                  | `targeting_criteria/network_operators`            |
| `Platform`          | `targeting_criteria/platform.rb`                          | `targeting_criteria/platforms`                    |
| `PlatformVersion`   | `targeting_criteria/platform_version.rb`                  | `targeting_criteria/platform_versions`            |
| `TVMarket`          | `targeting_criteria/tv_market.rb`                         | `targeting_criteria/tv_markets`                   |
| `TVShow`            | `targeting_criteria/tv_show.rb`                           | `targeting_criteria/tv_shows`                     |

Todos os endpoints começam em `/<v>/targeting_criteria/...` (top-level, sem
`account_id`). Ver `lib/twitter-ads/targeting_criteria/location.rb:15` como
exemplo.

## Invariantes visíveis

- `Event` (`targeting_criteria/event.rb:5`) é o único catálogo com superfície
  rica (`reach`, `top_users`, `top_tweets`, `country_breakdown_percentage`,
  etc.) — todos `read_only: true`. Cuidado ao mapear como criativo simples.
- Nenhuma classe deste pacote tem `Persistence`; são lookups.

## Dependências

- `lib/twitter-ads/campaign/targeting_criteria.rb` consome os valores como
  `targeting_value` no save de uma `TargetingCriteria`.

## Lacunas conhecidas

- TBD: `Location#initialize(account)` (`location.rb:18`) recebe `account` mas o
  endpoint é top-level (não usa `account_id`). É usado apenas para passar
  adiante o `client`? Documentar.
- TBD: vários catálogos parecem clones (`AppStoreCategory`, `NetworkOperator`,
  `TVMarket`, etc. compartilham mesmo formato com apenas o endpoint mudando) —
  candidato a refactor com metaclass/builder.

## Testes

- `spec/twitter-ads/targeting/audience_summary_spec.rb`
