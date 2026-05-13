# Documentação

> **Baseline** — gerado a partir do código em 2026-05-13.
> Cada documento é um primeiro corte automático, marcado como `Baseline` no
> cabeçalho. Refine antes de tratar como autoritativo.

## Visão geral

- [`ARCHITECTURE.md`](ARCHITECTURE.md) — entrypoint, fluxo de chamada, layout
  e mixins centrais.
- [`ADR/README.md`](ADR/README.md) — template e diretrizes para Architecture
  Decision Records.

## Núcleo

- [`CLIENT.md`](CLIENT.md) — credenciais OAuth e opções globais.
- [`ACCOUNT.md`](ACCOUNT.md) — root das operações por conta.
- [`HTTP.md`](HTTP.md) — `Request`/`Response`, OAuth, retries, rate limit.
- [`CURSOR.md`](CURSOR.md) — paginação enumerável.
- [`ERROR.md`](ERROR.md) — hierarquia de exceções por status HTTP.
- [`RESOURCES.md`](RESOURCES.md) — mixins DSL/Resource/Persistence/Batch e a
  classe `Analytics`.
- [`ENUMS.md`](ENUMS.md) — constantes, utils, REST API v1.1, aliases legados.

## Domínios

- [`CAMPAIGN.md`](CAMPAIGN.md) — Campaign, LineItem, FundingInstrument,
  TargetingCriteria, AppList, PromotableUser, Tweet, taxonomias.
- [`CREATIVE.md`](CREATIVE.md) — PromotedTweet/Account, MediaCreative,
  MediaLibrary, cards, scheduled/draft tweets, previews.
- [`AUDIENCES.md`](AUDIENCES.md) — TailoredAudience e Permission.
- [`TARGETING.md`](TARGETING.md) — AudienceSummary e catálogos de critérios.
- [`MEASUREMENT.md`](MEASUREMENT.md) — WebEventTag e AppEventTag.
- [`SETTINGS.md`](SETTINGS.md) — UserSettings e TaxSettings.

## Operações

- [`COMMANDS.md`](COMMANDS.md) — tarefas Rake, executável, build.
- [`TESTING.md`](TESTING.md) — RSpec, simplecov, layout dos specs, lacunas.
