# Campaign

> **Baseline** — gerado a partir do código em 2026-05-13.
> Reviewed-by: TBD. Refine antes de tratar como autoritativo.

## Propósito

Entidades de campanha: Campaign, LineItem, FundingInstrument, PromotableUser,
AppList, TargetingCriteria, Tweet (promoted-only), OrganicTweet, e taxonomias
(IABCategory, ContentCategories, AdvertiserBusinessCategories).

## Entidades principais

| Classe                          | Arquivo                                                    | Endpoint base                                |
|---------------------------------|------------------------------------------------------------|----------------------------------------------|
| `Campaign`                      | `lib/twitter-ads/campaign/campaign.rb`                     | `accounts/<id>/campaigns`                    |
| `LineItem`                      | `lib/twitter-ads/campaign/line_item.rb`                    | `accounts/<id>/line_items`                   |
| `FundingInstrument`             | `lib/twitter-ads/campaign/funding_instrument.rb`           | `accounts/<id>/funding_instruments`          |
| `TargetingCriteria`             | `lib/twitter-ads/campaign/targeting_criteria.rb`           | `accounts/<id>/targeting_criteria`           |
| `AppList`                       | `lib/twitter-ads/campaign/app_list.rb`                     | `accounts/<id>/app_lists`                    |
| `PromotableUser`                | `lib/twitter-ads/campaign/promotable_user.rb`              | `accounts/<id>/promotable_users`             |
| `Tweet` (Promoted-Only)         | `lib/twitter-ads/campaign/tweet.rb`                        | `accounts/<id>/tweet` (POST-only)            |
| `OrganicTweet`                  | `lib/twitter-ads/campaign/organic_tweet.rb`                | — (apenas marker para Analytics)             |
| `IABCategory`                   | `lib/twitter-ads/campaign/iab_category.rb`                 | `iab_categories` (top-level)                 |
| `ContentCategories`             | `lib/twitter-ads/campaign/content_categories.rb`           | `content_categories` (top-level)             |
| `AdvertiserBusinessCategories`  | `lib/twitter-ads/campaign/advertiser_business_categories.rb` | `advertiser_business_categories` (top-level) |

## Composição de mixins por classe

- `Campaign < Analytics` + DSL + Resource + Persistence + Batch.
  (`lib/twitter-ads/campaign/campaign.rb:5-10`)
- `LineItem < Analytics` + DSL + Resource + Persistence + Batch.
  (`lib/twitter-ads/campaign/line_item.rb:5-10`)
- `FundingInstrument < Analytics` + DSL + Resource (read-only — sem Persistence).
  (`lib/twitter-ads/campaign/funding_instrument.rb:5-8`)
- `TargetingCriteria` — DSL + Persistence + `Resource::InstanceMethods` (não a
  classe inteira) + Batch. Implementa `all`/`load` próprias (não vêm de
  `Resource::ClassMethods`). (`lib/twitter-ads/campaign/targeting_criteria.rb:5-10,42-82`)
- `AppList` — DSL + Resource; sobrescreve `create(name, *ids)` para POST com
  `app_store_identifiers`. (`lib/twitter-ads/campaign/app_list.rb:32`)
- `PromotableUser`, `IABCategory`, `ContentCategories`,
  `AdvertiserBusinessCategories` — DSL + Resource somente leitura.

## Métodos de instância e classe específicos

- `LineItem.placements(client, product_type = nil)` — GET
  `/<v>/line_items/placements`. (`lib/twitter-ads/campaign/line_item.rb:73`)
- `LineItem#targeting_criteria(id = nil, opts = {})` — delega para
  `TargetingCriteria.{load,all}` filtrando por `line_item_id`.
  (`lib/twitter-ads/campaign/line_item.rb:92`)
- `Tweet.create(account, opts)` — POST em `/<v>/accounts/<id>/tweet`. Devolve
  Hash (não instancia `Tweet`). (`lib/twitter-ads/campaign/tweet.rb:30`)
- `AppList#create(name, *ids)` — POST. (`lib/twitter-ads/campaign/app_list.rb:32`)
- `AppList#apps` — lazy `reload!` se `@id` setado e `@apps` ainda nil.
  (`lib/twitter-ads/campaign/app_list.rb:39`)

## Invariantes visíveis

- `Campaign`, `LineItem` e `TargetingCriteria` declaram `property :to_delete,
  type: :bool` "sdk only" — sinaliza intenção de remoção em `batch_save`.
  (`lib/twitter-ads/campaign/campaign.rb:32`,
  `lib/twitter-ads/campaign/line_item.rb:44`,
  `lib/twitter-ads/campaign/targeting_criteria.rb:28`)
- `TargetingCriteria.all` exige `line_item_ids` (String ou Array); junta com
  vírgula. (`lib/twitter-ads/campaign/targeting_criteria.rb:57-58`)
- `IABCategory` / `ContentCategories` / `AdvertiserBusinessCategories` são
  endpoints sem `account_id` — note a ausência de `%{account_id}` em
  `RESOURCE_COLLECTION`.
  (`lib/twitter-ads/campaign/iab_category.rb:16`,
  `lib/twitter-ads/campaign/content_categories.rb:16`,
  `lib/twitter-ads/campaign/advertiser_business_categories.rb:17`)

## Lacunas conhecidas

- TBD: `Tweet.create` (`lib/twitter-ads/campaign/tweet.rb:30`) devolve um
  `Hash`, não uma instância — diferente do padrão da SDK. Decisão consciente?
- TBD: `OrganicTweet` é uma classe vazia (`lib/twitter-ads/campaign/organic_tweet.rb`)
  cujo único papel é ser key no `ANALYTICS_MAP`. Faz sentido mantê-la sob
  `campaign/`?
- TBD: `Campaign` e `LineItem` herdam de `Analytics` mas também incluem `DSL`
  novamente — `Analytics` já incluiu `DSL` (`resources/analytics.rb:10`). Vale
  remover a duplicação.

## Testes

- `spec/twitter-ads/campaign/app_list_spec.rb`
- `spec/twitter-ads/campaign/line_item_spec.rb`
- `spec/twitter-ads/campaign/targeting_criteria_spec.rb`
- `spec/twitter-ads/campaign/tweet_spec.rb`
- `spec/twitter-ads/placements_spec.rb`
