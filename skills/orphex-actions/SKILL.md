---
name: orphex-actions
description: >-
  Make a change the person asks for over an Orphex MCP connection — pause or enable a
  campaign, change a budget or a bid, create a campaign, ad set or ad, add or remove
  negative keywords, upload media, change Tag Manager, GA4, Merchant Center or Singular
  settings, change a price, stock or promotion in a store or marketplace, send a push,
  email or in-app message through Braze, Netmera, Firebase or Dengage, update a CRM or ERP
  record, undo an earlier change, or approve, reject or cancel a change that is waiting —
  and only when the person asked for that change. It carries the approval-first write
  flow: propose the write, show the person the preview, execute only after they approve,
  report the outcome, and undo through a new proposal. Nothing runs without the person's
  approval. Do not use it to answer what the numbers are or to build a report; those are
  orphex-analyst and orphex-reporting. Where the plan or workspace has no writes switched
  on, it says what the server says and changes nothing.
---

# Orphex actions

## When this applies

The person has asked, in this conversation, for something to change: a campaign's status,
a budget, a bid, a new entity, an upload, a tracking or analytics setting, an undo, or a
decision on a change that is already waiting — anything that runs through
`action_propose`. Reading and reporting are `orphex-analyst` and `orphex-reporting`;
nothing here applies to a question that only asks what the numbers are, and a finding from
an analysis is a recommendation to put to the person, never a change to make on their
behalf.

## When this connection cannot write

The write tools are listed on every plan. On a plan without writes they reach only
connecting an ad account and filing a feature request, and every other change is refused
naming the plan. So there are two shapes of "no", and neither is a problem to solve
around.

**`action_propose` is not among this connection's tools.** This connection cannot make
changes. Say so, and do not look for another tool to make the change with. A missing tool
alone does not say whether the cause is a role, a workspace setting or the provider, so
read the plan before naming one.

> For plan or missing-write questions, run plan.read first.

**The tool is listed but the call is refused.** A workspace that has switched writes off,
or a plan without them, refuses the call with a sentence written to be passed on: it says
nothing was changed, and whether the fix is the plan or a workspace setting a workspace
admin can switch back on. Pass that on as it reads.

> relay actions_disabled and guardrail rejections instead of retrying them.

## The flow

Every step below is the person's to decide and yours to carry out. The procedure for a
given change — which door, which ids, which limits refuse it — is not in this file; it is
the live entry you read in step 1.

### 1. Find the write, describe it, read its procedure

> capability_search, first with no arguments for an overview.

The change has its own capability: each platform and each action has its own propose door,
and a new entity has its own create door. Describe the one you found for the workspace the
person means, and read `write_protocol` off that answer before anything else.

> Run: contract_ref and workspace at the top level, the target's own arguments inside inputs.

> skill_catalog lists methods, procedures and doctrine; skill_read one before building an analysis or change by hand

The routing map below lists the change procedures. `skill_read` the one that fits before
proposing; `safe_actions_usage_v1` and `action_handshake_v1` are the guides for the steps
every write shares, and a change on one named platform has its own guide, routed by
`orphex-platform-actions`. The id of the thing to change comes from a read made on this connection
or from the person, never from a guess.

### 2. Propose — `write_protocol` decides what that does

> Write: action_propose per write_protocol.

> two_step returns a preview and confirm_token, and only action_confirm executes it.

> preview_default previews until you propose again with its own apply argument set.

> single_call executes on propose, so check what it spends first.

A `two_step` or `preview_default` propose changes nothing on the platform; the second step
is the change. A `single_call` propose is the change itself and returns no preview, so tell
the person what the call will do before you make it, and make it only once they say yes.

### 3. Show the preview; the person decides

> Decide with the user, never for them: show the preview or approval request; action_decide records their approve, reject or cancel.

Show what will change — the entity, its current value and the proposed one — and the
safety check the preview reports, in one or two lines the person can say yes or no to.

> Say it in product words: no ids, tool or field names or status codes unless asked; quote the person's own names as given.

Some workspaces require a recorded approval before a change can run. Record it with
`action_decide` only when the person has given it; an approval does not execute anything,
and the confirm in step 4 still follows. When a second person is required, the one who
proposed cannot approve it: name the role the request is waiting on, never a person.

### 4. Execute only what the person approved

Call `action_confirm` with the `request_id` and `confirm_token` exactly as the propose
returned them, and with the same workspace. It takes no other payload, so what runs is the
proposal the person saw. The token expires about 15 minutes after the propose and is bound
to that one proposal; a different value is a new proposal and a new yes. If it expired,
`skill_read` `action_handshake_v1` for whether to reissue it or propose again — never send
a dead token twice.

### 5. Report the outcome from the request's status

The confirm starts the change; it does not report whether the platform took it. Describe
`platform_actions.status_read`, run it with `run_read` on the `request_id`, and tell the
person what that answer says. Part of a change can land while part does not; report which.

### 6. Undo is a new proposal

`platform_actions.revert`, opened through `action_propose` with the `request_id` of a
change that succeeded, previews the undo. It is a change like any other: steps 3 to 5 apply
to it unchanged, it faces the same safety checks, and nothing is undone until the person
approves it and it is confirmed. Not every change can be undone; the revert's own answer
says when one cannot.

## Changes already waiting

> pending_actions lists the requests awaiting a decision.

Call it when the person asks what is waiting, or before acting on a request they name. It
lists the requests waiting on an approval or on a confirm, with what each would change.
Put them to the person; approve, reject or cancel one only on their word.

## When a step is refused

> follow error.details.next_call exactly;

A safety check that refuses a change is reported to the person with what stopped it — for
example, a budget step larger than one change may take. A smaller change is a new proposal
they approve, not a way around the check.

## Routing map

<!-- generated: routing -->

Each line is one `skill` entry: its id, then a sample of the Turkish and English phrases that indicate it.

- `action_recovery_v1` — değişikliği geri al; list requests awaiting approval
- `agent_authoring_v1` — özel ajan yaz; archive a custom agent
- `akinon_campaign_write_v1` — Akinon kampanyası oluştur; generate akinon voucher codes
- `akinon_catalog_write_v1` — Akinon fiyat güncelle; set akinon stock
- `alerts_config_write_v1` — alert kur; pause an alert
- `braze_catalog_write_v1` — braze katalog oluştur; replace a braze catalog item
- `braze_content_write_v1` — braze content block oluştur; update a braze translation
- `braze_data_objects_v1` — braze veri nesnesi tiplerini listele; link a user to a braze data object
- `braze_delete_v1` — braze kullanıcısını sil; delete braze catalog items
- `braze_person_data_v1` — braze kullanıcı profilini oku; export the braze global control group
- `braze_person_write_v1` — braze kullanıcı özelliklerini güncelle; start a braze cdi sync
- `braze_send_schedule_v1` — braze mesajını zamanla; schedule a braze canvas send
- `braze_send_v1` — braze mesajı gönder; update a braze live activity
- `budget_change_v1` — günlük bütçeyi güncelle; set a new daily budget
- `creative_to_ad_account_v1` — üretilen kreatif; generated ad
- `creative_video_edit_v1` — videonun arka planını değiştir; edit the video in an ad
- `dengage_audience_send_v1` — dengage push kampanyası gönder; trigger a dengage automated flow
- `dengage_commerce_record_write_v1` — dengage ürün kayıtlarını güncelle; delete a dengage order
- `dengage_contact_write_v1` — dengage kişileri toplu güncelle; write iys permissions to dengage contacts
- `dengage_content_write_v1` — dengage e-posta içeriği oluştur; edit a dengage onsite content
- `dengage_dataspace_delete_v1` — dengage tablodan satır sil; delete dengage dataspace rows from a csv file
- `dengage_dataspace_write_v1` — dengage veri tablosu oluştur; bulk load a csv file into dengage
- `dengage_erasure_request_v1` — dengage GDPR silme talebi aç; dengage opendsr erasure
- `dengage_folder_coupon_write_v1` — dengage klasör oluştur; import coupon codes into a dengage coupon list
- `dengage_transactional_send_v1` — dengage işlemsel e-posta gönder; send a dengage message with fallback
- `emarsys_campaign_draft_write_v1` — Emarsys e-posta kampanyası oluştur; stop an emarsys campaign
- `emarsys_contact_list_rename_v1` — Emarsys kişi listesinin adını değiştir; change an emarsys list name
- `emarsys_product_catalog_write_v1` — Emarsys ürün kataloğuna ürün yükle; update emarsys product prices or availability
- `emarsys_segment_create_v1` — Emarsys segmenti oluştur; build an emarsys segment from contact criteria
- `emarsys_segment_criteria_update_v1` — Emarsys segment kriterlerini değiştir; update the rules of an emarsys segment
- `emarsys_segment_delete_v1` — Emarsys segmentini sil; remove an emarsys segment
- `entity_create_v1` — yeni kampanya aç; tiktok smart plus
- `firebase_push_send_v1` — firebase push bildirimi gönder; firebase cloud messaging send
- `firebase_remote_config_change_v1` — firebase remote config parametresi ekle; roll back firebase remote config
- `ga4_audience_activation_v1` — GA4 kitlemi Google Ads'e aktar; use a GA4 audience on TikTok
- `google_analytics_360_hierarchy_write_v1` — GA4 rollup property oluştur; remove a GA4 rollup source link
- `google_analytics_admin_access_write_v1` — bu GA4 property'sine kimler erişebiliyor; accept Google Analytics terms
- `google_analytics_channel_groups_write_v1` — GA4 channel group oluştur; GA4 channel classification
- `google_analytics_dv360_write_v1` — GA4 property'sini bir DV360 reklamvereniyle bağla; unlink a DV360 advertiser from GA4
- `google_analytics_event_rules_write_v1` — GA4 event create rule ekle; delete a GA4 event rule
- `google_analytics_product_links_write_v1` — link GA4 to Firebase; Search Ads 360 bağlantısını güncelle
- `google_analytics_property_lifecycle_write_v1` — GA4 hesap adını güncelle; prepare a Google Analytics account provisioning ticket
- `google_analytics_property_settings_write_v1` — GA4 attribution ayarlarını değiştir; change GA4 reporting identity
- `google_analytics_property_write_v1` — GA4 custom dimension oluştur; create a GA4 custom dimension
- `google_analytics_skan_schema_write_v1` — GA4 iOS dönüşüm değerlerini yapılandır; remove an iOS conversion schema from a GA4 stream
- `ikas_campaign_write_v1` — ikas kampanyası oluştur; generate ikas coupon codes
- `ikas_catalog_write_v1` — ikas kategori ekle; set ikas stock
- `impact_analysis_run_v1` — impact analizi çalıştır; is this campaign really lifting results
- `insider_catalog_write_v1` — Insider kataloğuna ürün yükle; add a locale to the insider catalog
- `media_upload_v1` — video yükle; bulk image upload
- `merchant_center_account_admin_write_v1` — merchant center kullanıcı ekle; which google cloud projects are registered with my merchant center account
- `merchant_center_account_settings_write_v1` — merchant center programını aç; link merchant center to my google business profile
- `merchant_center_conversion_source_write_v1` — merchant center dönüşüm kaynağı oluştur; restore a merchant center conversion source
- `merchant_center_data_source_write_v1` — merchant center feed'i şimdi çek; change a merchant center feed's fetch schedule
- `merchant_center_inventory_write_v1` — merchant center bölgesel fiyat ayarla; delete a merchant center local inventory
- `merchant_center_issue_action_write_v1` — merchant center sorun için inceleme iste; answer a merchant center issue form
- `merchant_center_lfp_write_v1` — merchant center lfp mağaza gönder; report an lfp store sale
- `merchant_center_notification_write_v1` — merchant center bildirim aboneliği; delete a merchant center notification subscription
- `merchant_center_order_tracking_write_v1` — merchant center sipariş takip sinyali; send delivery times for an order
- `merchant_center_product_input_write_v1` — merchant center ürün ekle; upload a product to a merchant center data source
- `merchant_center_promotion_write_v1` — merchant center promosyon oluştur; merchant center promosyonunu güncelle
- `merchant_center_region_write_v1` — merchant center bölgesi oluştur; create merchant center regions in bulk
- `meta_business_finance_write_v1` — Meta Business kredi hattı ve faturalarını oku; rename or delete a meta invoice group
- `meta_business_people_access_v1` — Meta Business'a kişi davet et; meta business people and access
- `meta_business_portfolio_assets_v1` — Meta Business portföyünü oku; read a Meta Business portfolio
- `meta_catalog_feed_write_v1` — Meta katalog oluştur; manage a meta catalog and its feeds
- `meta_pixel_signals_sharing_write_v1` — Meta pikselini oluştur veya paylaş; read meta business signals and sharing requests
- `nebim_write_v1` — nebim müşteri ekle; create a nebim sales invoice
- `negative_keyword_apply_v1` — negatif kelime ekle; remove a negative keyword
- `netmera_app_objects_v1` — netmera segment oluştur; save a netmera notification definition
- `netmera_person_data_v1` — netmera kullanıcı profili oku; mark a netmera inbox message read
- `netmera_send_v1` — netmera push gönder; how many users will a netmera push reach
- `quarterly_executive_deck_v1` — çeyreklik yönetici sunumu; quarterly performance slides
- `routine_authoring_v1` — rutin kur; set up a recurring check
- `scorecard_authoring_v1` — scorecard oluştur; build a KPI tracking board
- `search_console_sitemap_write_v1` — search console sitemap gönder; site haritasını search console'dan kaldır
- `sheets_export_catalog_v1` — ürün kataloğunu sheet'e aktar; export the whole product feed to a sheet
- `sheets_export_data_v1` — bu tabloyu sheet'e yaz; write this table to a google sheet
- `sheets_export_v1` — sheets'e aktar; send this data to a google sheet
- `shopify_storefront_tags_v1` — Shopify mağazama GTM kur; set the Shopify storefront tags
- `singular_fraud_rule_change_v1` — Singular fraud kuralı ekle; edit a singular fraud rule
- `singular_publisher_blacklist_change_v1` — Singular publisher blacklist'e ekle; block a publisher's installs in singular
- `singular_tracking_link_create_v1` — Singular tracking link oluştur; make a custom singular link
- `tag_manager_change_v1` — Tag Manager'da değişiklik yayınla; publish a Tag Manager container version
- `tag_manager_platform_tag_install_v1` — GTM'e platform etiketi kur; install a pixel from the Tag Manager community template gallery
- `tiktok_smart_plus_value_rule_set_v1` — TikTok value rule set oluştur; create a tiktok value rule set
- `unity_ads_campaign_v1` — Unity Ads kampanyası oluştur; upload a unity ads creative pack

`skill_catalog` — not this list — is the authority on what exists here, and it returns each entry's summary and the capabilities its flow uses. Always `skill_read` the live entry before executing its flow.

<!-- /generated: routing -->

## What this file deliberately does not carry

- **No procedures.** Each change's steps, ids and limits are `skill_read` entries and
  update server-side.
- **No schemas.** `capability_describe` is the only source for a write's arguments and its
  `write_protocol`.
- **No eligibility.** Which changes this connection may make is decided per connection and
  per workspace, never here.
- **No approval on anyone's behalf.** Every yes in this flow is the person's.
