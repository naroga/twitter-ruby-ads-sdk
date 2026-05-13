# Settings

> **Baseline** — gerado a partir do código em 2026-05-13.
> Reviewed-by: TBD. Refine antes de tratar como autoritativo.

## Propósito

Configurações por conta: preferências do usuário (`UserSettings`) e dados
fiscais (`TaxSettings`).

## Entidades

### `UserSettings` (`lib/twitter-ads/settings/user.rb`)

- DSL + Resource + Persistence. (`user.rb:5-9`)
- `RESOURCE = "/<v>/accounts/%{account_id}/user_settings/%{id}"`. (`user.rb:22`)
- Propriedades: `notification_email`, `contact_phone`,
  `contact_phone_extension`, `subscribed_email_types`, `user_id`, e
  `to_delete` (`:bool`, "sdk only"). (`user.rb:13-20`)

### `TaxSettings` (`lib/twitter-ads/settings/tax.rb`)

- DSL + Resource + Persistence. (`tax.rb:5-9`)
- `RESOURCE = "/<v>/accounts/%{account_id}/tax_settings"`. (`tax.rb:43`)
- Sobrescreve `self.load(account)` e `#save` para usar a forma singular do
  endpoint (sem ID). (`tax.rb:51,57`)
- Propriedades extensas de endereço de cobrança próprio e do cliente
  (`bill_to`, `address_*`, `client_address_*`, `tax_id`, `tax_exemption_id`,
  `tax_category`, `invoice_jurisdiction`, `business_relationship`).
  (`tax.rb:13-38`)

## Invariantes visíveis

- `UserSettings` declara `RESOURCE` (item) **mas não** `RESOURCE_COLLECTION` —
  ou seja, `UserSettings.all` (do mixin Resource) vai falhar com `NameError`.
  Acesso direto via `Resource.load(account, id)` é o caminho previsto.
- `TaxSettings` é um singleton por conta (sem coleção): apenas GET/PUT no
  endpoint sem ID. (`tax.rb:51-62`)

## Dependências

- `lib/twitter-ads/http/request.rb` — para load/save.

## Lacunas conhecidas

- TBD: nem `UserSettings` nem `TaxSettings` aparecem em `Account` como
  método de coleção (diferente de `web_event_tags`, `campaigns`, etc.) — fluxo
  de uso esperado documentar.
- TBD: `TaxSettings#save` não chama `validate_loaded`-equivalente; é seguro
  fazer `TaxSettings.new(account).save` sem load prévio?

## Testes

- Nenhum spec dedicado encontrado em `spec/twitter-ads/settings/`.
