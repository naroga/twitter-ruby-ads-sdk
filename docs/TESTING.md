# Testes

> **Baseline** — gerado a partir do código em 2026-05-13.
> Reviewed-by: TBD. Refine antes de tratar como autoritativo.

## Runner

- **RSpec** é o runner principal. Configuração em `spec/spec_helper.rb`:
  - `config.fail_fast = true` em ambiente local; `false` em `CI`.
  - `config.order = :random` (sementeada).
  - `simplecov` em modo HTML com `minimum_coverage(80.00)`.
    (`spec/spec_helper.rb:7-17,33-56`)
- **Webmock** ativado para isolar chamadas externas
  (`require 'webmock/rspec'` em `spec/spec_helper.rb:22`).
- Tarefa Rake: `rake spec` ou simplesmente `rake` (a default carrega `spec`;
  ver `Rakefile:30-34`).

## Layout

```
spec/
  spec_helper.rb
  quality_spec.rb
  shared/properties.rb
  support/helpers.rb
  twitter-ads/
    account_spec.rb
    client_spec.rb
    cursor_spec.rb
    placements_spec.rb
    rate_limit_spec.rb
    retry_count_spec.rb
    utils_spec.rb
    audiences/tailored_audience_spec.rb
    campaign/app_list_spec.rb
    campaign/line_item_spec.rb
    campaign/targeting_criteria_spec.rb
    campaign/tweet_spec.rb
    creative/media_creative_spec.rb
    creative/promoted_account_spec.rb
    creative/promoted_tweet_spec.rb
    creative/tweet_previews_spec.rb
    targeting/audience_summary_spec.rb
```

Total: 21 arquivos `*_spec.rb`.

## Cobertura observável vs. lacunas

- **Sem testes dedicados**:
  - `lib/twitter-ads/measurement/` (Web/AppEventTag).
  - `lib/twitter-ads/settings/` (UserSettings, TaxSettings).
  - `lib/twitter-ads/targeting_criteria/` (todos os 12 catálogos).
  - A maioria das classes em `lib/twitter-ads/creative/` (cards, tweets,
    media_library, scheduled/draft tweet, cards_fetch).
  - `lib/twitter-ads/restapi.rb`.
- **Bem cobertos**: cursor, request retries, rate limit, account,
  utils, placements.

## Constantes de fixture

`spec/spec_helper.rb` define:

- `ADS_API = "https://ads-api.twitter.com/<API_VERSION>"`
- `UPLOAD_API = 'https://upload.twitter.com/1.1'`
(`spec/spec_helper.rb:30-31`)

## Cucumber

Existe um `Cucumber::Rake::Task` em `Rakefile:41-45` apontando para `features`,
mas o diretório contém apenas `features/support/env.rb` e
`features/step_definitions/.gitkeep` — sem cenários `.feature` versionados.

`rake default` chama somente `spec` (a linha `features` está comentada em
`Rakefile:30-34`).

## Comandos rápidos

| Tarefa                                | Comando                       |
|---------------------------------------|-------------------------------|
| Roda toda a suíte                     | `bundle exec rake spec`       |
| Roda um arquivo                       | `bundle exec rspec <file>`    |
| Cobertura (HTML)                      | abrir `coverage/index.html`   |
| Linter                                | `bundle exec rubocop`         |
| Docs YARD                             | `bundle exec rake docs`       |

## Lacunas conhecidas

- TBD: `Cucumber` está configurado mas sem cenários — remover ou popular.
- TBD: `minimum_coverage(80.00)` (`spec/spec_helper.rb:15`) é o gate de fato?
  CI passa com cobertura abaixo disso?
