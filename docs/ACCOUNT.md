# Account

> **Baseline** — gerado a partir do código em 2026-05-13.
> Reviewed-by: TBD. Refine antes de tratar como autoritativo.

## Propósito

Aggregate root para todas as operações sob `/<version>/accounts/<id>/...`.
Carrega a partir do `Client` e expõe os colaboradores de cada subdomínio
(campanhas, criativos, audiências, etc.) como métodos de instância.

## Superfície pública

- `Account.load(client, id)` — GET `/<v>/accounts/<id>`.
  (`lib/twitter-ads/account.rb:47`)
- `Account.all(client, opts = {})` — GET `/<v>/accounts`, retorna `Cursor`.
  (`lib/twitter-ads/account.rb:67`)
- `Account#features` — GET `/<v>/accounts/<id>/features`.
  (`lib/twitter-ads/account.rb:88`)
- `Account#authenticated_user_access` — GET
  `/<v>/accounts/<id>/authenticated_user_access`.
  (`lib/twitter-ads/account.rb:249`)

### Coleções expostas (todas via `load_resource`)

| Método                    | Classe destino                       | Linha |
|---------------------------|--------------------------------------|-------|
| `media_creatives`         | `Creative::MediaCreative`            | 105   |
| `account_media`           | `Creative::AccountMedia`             | 118   |
| `media_library`           | `Creative::MediaLibrary`             | 131   |
| `promotable_users`        | `PromotableUser`                     | 145   |
| `promotable_tweets`       | `Creative::PromotedTweet`            | 160   |
| `promotable_accounts`     | `Creative::PromotedAccount`          | 175   |
| `funding_instruments`     | `FundingInstrument`                  | 189   |
| `campaigns`               | `Campaign`                           | 203   |
| `line_items`              | `LineItem`                           | 217   |
| `app_lists`               | `AppList`                            | 231   |
| `tailored_audiences`      | `TailoredAudience`                   | 245   |
| `web_event_tags`          | `WebEventTag`                        | 257   |
| `app_event_tags`          | `AppEventTag`                        | 261   |

Todos os arquivos acima estão em `lib/twitter-ads/account.rb`.

## Recursos REST estáticos

- `RESOURCE_COLLECTION = "/<v>/accounts"` (`lib/twitter-ads/account.rb:20`)
- `RESOURCE = "/<v>/accounts/%{id}"` (`lib/twitter-ads/account.rb:22`)
- `FEATURES = "/<v>/accounts/%{id}/features"` (`lib/twitter-ads/account.rb:24`)
- `AUTHENTICATED_USER_ACCESS = "/<v>/accounts/%{id}/authenticated_user_access"`
  (`lib/twitter-ads/account.rb:26`)

## Invariantes visíveis

- `load_resource` chama `validate_loaded` antes de delegar; instâncias sem `@id`
  levantam `ArgumentError` com mensagem "object not yet initialized, call
  `<class>`.load first". (`lib/twitter-ads/account.rb:267,272`)
- A maioria das `property` é `read_only: true` (a Account é hidratada pela
  API, não escrita). (`lib/twitter-ads/account.rb:11-18`)

## Dependências

- `lib/twitter-ads/cursor.rb` — para `Account.all`.
- `lib/twitter-ads/http/request.rb` — para `Account.load`, `#features`,
  `#authenticated_user_access`.
- `lib/twitter-ads/resources/dsl.rb` — via `include TwitterAds::DSL`.

## Lacunas conhecidas

- TBD: `Account` **não** inclui `TwitterAds::Resource` nem `Persistence` (apenas
  `DSL`) — a conta é considerada não editável via SDK? Documentar essa decisão.
- TBD: `Account.load` ignora `opts` (assinatura em 47 não tem opts; o exemplo
  na doc string mostra `with_deleted: true`).

## Testes

- `spec/twitter-ads/account_spec.rb`
- `spec/twitter-ads/placements_spec.rb`
