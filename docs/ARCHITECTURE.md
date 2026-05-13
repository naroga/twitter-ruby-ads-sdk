# Arquitetura

> **Baseline** — gerado a partir do código em 2026-05-13.
> Reviewed-by: TBD. Refine antes de tratar como autoritativo.

## Resumo

Gem Ruby que encapsula a Twitter Ads API. O ponto de entrada é `lib/twitter-ads.rb`,
que carrega todos os módulos em ordem (versão, utils, error, enum, DSL, cliente,
cursor, account, recursos, HTTP, REST API legado e cada subdomínio). A versão da
API alvo é definida em `lib/twitter-ads/client.rb:6` (`API_VERSION = '7'`) e a versão
da gem em `lib/twitter-ads/version.rb:5` (`VERSION = '7.0.0'`).

## Fluxo de uma chamada típica

1. O consumidor instancia `TwitterAds::Client` com 4 credenciais OAuth.
   (`lib/twitter-ads/client.rb:32`)
2. `client.accounts(id)` retorna uma `Account` (`lib/twitter-ads/client.rb:80`).
3. Recursos (campanhas, line items, criativos, etc.) são pedidos via a `Account`
   carregada (ex.: `account.campaigns(id)` em `lib/twitter-ads/account.rb:203`).
4. Cada método de coleção delega para `Resource.load`/`Resource.all`
   (`lib/twitter-ads/resources/resource.rb:65,82`), que monta um `Request`.
5. `Request#perform` (`lib/twitter-ads/http/request.rb:56`) faz a chamada OAuth via
   `oauth_request` e retorna uma `Response` ou levanta uma subclasse de
   `TwitterAds::Error`.
6. Listagens são paginadas por `TwitterAds::Cursor`
   (`lib/twitter-ads/cursor.rb:21`), que faz `fetch_next` enquanto houver
   `next_cursor` no body da resposta.

## Layout (dois níveis)

```
lib/
  twitter-ads.rb
  twitter-ads/
    account.rb              # raiz das operações por conta
    client.rb               # configuração + ponto de entrada OAuth
    cursor.rb               # paginação enumerável
    enum.rb                 # constantes (Objective, Placement, etc.)
    error.rb                # hierarquia de exceções
    legacy.rb               # aliases antigos (TwitterAds::Objective ...)
    restapi.rb              # ponte para api.twitter.com (REST v1.1)
    utils.rb                # helpers de coerção
    version.rb              # constante VERSION
    audiences/              # TailoredAudience + Permission
    campaign/               # Campaign, LineItem, FundingInstrument, Tweet ...
    creative/               # PromotedTweet, MediaLibrary, cards ...
    http/                   # Request, Response
    measurement/            # Web/AppEventTag
    resources/              # mixins DSL/Resource/Persistence/Batch/Analytics
    settings/               # UserSettings, TaxSettings
    targeting/              # AudienceSummary
    targeting_criteria/     # Location, Platform, Interest, ...
bin/
  twitter-ads               # REPL com cliente pré-carregado de ~/.twurlrc
spec/                       # testes RSpec
features/                   # arquivos de suporte do Cucumber (sem cenários)
```

## Mixins centrais

A maioria das classes de recurso inclui a mesma combinação de mixins
(definida em `lib/twitter-ads/resources/`):

- `TwitterAds::DSL` declara `property` e dois helpers
  (`from_response`, `to_params`) — `lib/twitter-ads/resources/dsl.rb:96,23,49`.
- `TwitterAds::Resource` adiciona `load`/`all` de classe e `reload!`
  (`lib/twitter-ads/resources/resource.rb:65,82,26`).
- `TwitterAds::Persistence` adiciona `save` e `delete!`
  (`lib/twitter-ads/resources/persistence.rb:15,36`).
- `TwitterAds::Batch` adiciona `batch_save` para entidades suportadas
  (`lib/twitter-ads/resources/batch.rb:25`).
- `TwitterAds::Analytics` é classe pai (não mixin) que provê `stats`,
  `create_async_job`, `check_async_job_status`, `fetch_async_job_data`,
  `active_entities` (`lib/twitter-ads/resources/analytics.rb:96,145,188,209,256`).

## Domínio externo

- OAuth 1.0a via gem `oauth ~> 0.4` (`twitter-ads.gemspec:31`).
- Serialização JSON via `multi_json ~> 1.11` (`twitter-ads.gemspec:30`).
- Domínio padrão: `https://ads-api.twitter.com`; sandbox:
  `https://ads-api-sandbox.twitter.com`
  (`lib/twitter-ads/http/request.rb:18-19`).

## Lacunas conhecidas

- TBD: existe documentação canônica das versões da Ads API suportadas além da
  constante `API_VERSION` hardcoded em `client.rb:6`?
- TBD: as features Cucumber em `features/` não têm cenários `.feature` versionados —
  qual o status do `rake features`?
