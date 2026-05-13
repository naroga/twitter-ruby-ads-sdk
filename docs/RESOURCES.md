# Resources (mixins centrais)

> **Baseline** — gerado a partir do código em 2026-05-13.
> Reviewed-by: TBD. Refine antes de tratar como autoritativo.

## Propósito

Coleção de mixins (e uma classe pai) que implementam o comportamento comum
das entidades REST: declaração de propriedades, hidratação a partir de JSON,
serialização para params, CRUD baseado em constantes `RESOURCE`/`RESOURCE_COLLECTION`,
batch e analytics.

## Componentes

### `TwitterAds::DSL` (`lib/twitter-ads/resources/dsl.rb`)

- `property(name, opts = {})` — declara accessor; `read_only: true` gera apenas
  `attr_reader`. (`lib/twitter-ads/resources/dsl.rb:96`)
- `from_response(object, headers = nil)` — coerções: `:time` via `Time.parse`,
  `:bool` via `Utils.to_bool`. Headers `x-*` viram accessors na singleton class.
  (`lib/twitter-ads/resources/dsl.rb:23`)
- `to_params` — serializa de volta; arrays viram `value.join(',')`; strings vazias
  preservadas (unset com `""`). (`lib/twitter-ads/resources/dsl.rb:49`)

### `TwitterAds::Resource` (`lib/twitter-ads/resources/resource.rb`)

- `self.all(account, opts)` — `Cursor` sobre `RESOURCE_COLLECTION`.
  (`lib/twitter-ads/resources/resource.rb:65`)
- `self.load(account, id, opts)` — GET `RESOURCE`. Mescla `with_deleted: true`
  por default em `load`. (`lib/twitter-ads/resources/resource.rb:82`)
- `reload!(opts)` — re-busca o recurso atual; também força `with_deleted: true`.
  (`lib/twitter-ads/resources/resource.rb:26`)

### `TwitterAds::Persistence` (`lib/twitter-ads/resources/persistence.rb`)

- `save` — PUT se `@id` presente; POST caso contrário; usa `to_params`.
  (`lib/twitter-ads/resources/persistence.rb:15`)
- `delete!` — DELETE; retorna a instância repopulada com o payload (deleted=true).
  (`lib/twitter-ads/resources/persistence.rb:36`)

### `TwitterAds::Batch` (`lib/twitter-ads/resources/batch.rb`)

- Suporta apenas `LineItem`, `Campaign`, `TargetingCriteria`
  (`lib/twitter-ads/resources/batch.rb:7-11`).
- `self.batch_save(account, objs)` — POST único para `RESOURCE_BATCH`. O
  `operation_type` é derivado de `obj.id.nil?` (Create), `obj.to_delete == true`
  (Delete) ou ambos falsos (Update). (`lib/twitter-ads/resources/batch.rb:25`)
- Após resposta, faz `objs.zip(response.body[:data])` e hidrata cada objeto
  pelo respectivo retorno. (`lib/twitter-ads/resources/batch.rb:57`)

### `TwitterAds::Analytics` (classe pai — não mixin)
(`lib/twitter-ads/resources/analytics.rb`)

- `ANALYTICS_MAP` — mapeia nome de classe para `Entity` (Campaign, LineItem,
  OrganicTweet, PromotedAccount, PromotedTweet, MediaCreative).
  (`lib/twitter-ads/resources/analytics.rb:32-39`)
- `stats(account, ids, metric_groups, opts)` — síncrono; default 7 dias,
  granularidade `:hour`, placement `ALL_ON_TWITTER`. GET em
  `/<v>/stats/accounts/<id>`. (`lib/twitter-ads/resources/analytics.rb:96`)
- `create_async_job(account, ids, metric_groups, opts)` — POST em
  `/<v>/stats/jobs/accounts/<id>`; retorna `Analytics` hidratado com `job_id`.
  (`lib/twitter-ads/resources/analytics.rb:145`)
- `check_async_job_status(account, opts)` — GET com cursor.
  (`lib/twitter-ads/resources/analytics.rb:188`)
- `fetch_async_job_data(data_url)` — abre URL gzip, parse JSON; até 5 retries
  com backoff `2**tries`. (`lib/twitter-ads/resources/analytics.rb:209`)
- `active_entities(account, start_time:, end_time:, **opts)` — proíbe
  `entity == 'OrganicTweet'`. (`lib/twitter-ads/resources/analytics.rb:256,262`)

## Invariantes visíveis

- O símbolo `:time` exige que `object[name]` responda a `empty?` e seja parseável
  por `Time.parse`. (`lib/twitter-ads/resources/dsl.rb:33`)
- `from_response` em DSL usa `singleton_class.class_eval` para gerar accessors
  para headers `x-*` (efeito colateral por instância).
  (`lib/twitter-ads/resources/dsl.rb:26-28`)
- Em `to_params`, arrays vazios são pulados (`next if value.empty?`); strings
  com whitespace puro são strip-adas. (`lib/twitter-ads/resources/dsl.rb:56-67`)
- `Batch#operation_type` para Update/Delete injeta `<entity>_id` no params
  (ex.: `line_item_id`, `campaign_id`, `targeting_criterion_id`).
  (`lib/twitter-ads/resources/batch.rb:39-43`)

## Lacunas conhecidas

- TBD: `Analytics.fetch_async_job_data` usa `open(data_url)` (`open-uri`) —
  potencial OpenURI-injection se `data_url` vier de fonte não confiável.
- TBD: `MediaLibrary` (em `lib/twitter-ads/creative/media_library.rb`) define
  `property :created_at, type: :bool` (linha 17), provavelmente um typo de `:time`.
  Não é deste módulo, mas afeta o contrato do DSL.
- TBD: a separação entre `Analytics` (classe pai) e os mixins pode confundir —
  por que `Campaign < Analytics` em vez de `include`? Documentar a decisão.

## Testes

- `spec/twitter-ads/cursor_spec.rb`
- `spec/twitter-ads/utils_spec.rb`
- Cobertura indireta via specs de `Campaign`, `LineItem`, `PromotedTweet`.
