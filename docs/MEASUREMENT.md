# Measurement

> **Baseline** — gerado a partir do código em 2026-05-13.
> Reviewed-by: TBD. Refine antes de tratar como autoritativo.

## Propósito

Tags de conversão para mensurar eventos web e app, expostas em
`Account#web_event_tags` e `Account#app_event_tags`.

## Entidades

### `WebEventTag` (`lib/twitter-ads/measurement/web_event_tag.rb`)

- DSL + Resource + Persistence. (`web_event_tag.rb:5-9`)
- `RESOURCE_COLLECTION = "/<v>/accounts/%{account_id}/web_event_tags"`.
  (`web_event_tag.rb:21`)
- Propriedades:
  - Read-only: `id`, `status`, `deleted`, `embed_code`.
  - Editáveis: `name`, `retargeting_enabled` (`:bool`), `type`,
    `view_through_window`, `click_window`.
  (`web_event_tag.rb:11-19`)

### `AppEventTag` (`lib/twitter-ads/measurement/app_event_tag.rb`)

- DSL + Resource + Persistence. (`app_event_tag.rb:5-9`)
- `RESOURCE_COLLECTION = "/<v>/accounts/%{account_id}/app_event_tags"`.
  (`app_event_tag.rb:22`)
- Propriedades editáveis incluem `account_id`, `app_store_identifier`,
  `os_type`, `conversion_type`, `provider_app_event_id`,
  `provider_app_event_name`, `post_view_attribution_window`,
  `post_engagement_attribution_window`. (`app_event_tag.rb:11-20`)

## Invariantes visíveis

- Nenhuma das duas declara constante `RESOURCE` (item) — apenas
  `RESOURCE_COLLECTION`. Isso significa que `Resource.load`
  (`lib/twitter-ads/resources/resource.rb:82`) **vai falhar** com
  `NameError` se chamada nessas classes. Acesso esperado é via cursor
  (`Resource.all`) ou via os métodos de Account.

## Dependências

- `lib/twitter-ads/account.rb:257,261` — expõe ambos via
  `Account#web_event_tags` e `Account#app_event_tags`.

## Lacunas conhecidas

- TBD: ausência de `RESOURCE` de item — pode quebrar `load(id)` no fluxo
  exposto por `Account#web_event_tags(id)`. Adicionar constante ou documentar.
- TBD: `WebEventTag#deleted` está marcado `read_only: true` mas **sem**
  `type: :bool` (diferente do padrão das outras entidades).
  (`web_event_tag.rb:17`) — provavelmente bug latente.

## Testes

- Nenhum spec dedicado encontrado em `spec/twitter-ads/measurement/`.
