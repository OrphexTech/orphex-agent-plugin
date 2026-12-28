---
name: orphex-action-procedures
description: >-
  Route a change the person asked for to the Orphex procedure that walks it step by step —
  a Merchant Center account or conversion source, a GA4 property or iOS conversion schema,
  a Tag Manager tag, a Meta catalog feed, an audience or segment, a store's catalog, a push
  or email send through Braze, Netmera or Dengage, and the other platform changes that
  have a procedure of their own. Use it together
  with orphex-actions, which carries the approval-first write flow; this file only names
  which procedure to open. Each procedure states its preconditions, its steps, the limits
  that refuse a change and how to recover. On a connection without writes these procedures
  are not listed, and nothing here makes a change.
---

# Orphex action procedures

## When this applies

The person has asked for a change that a prepared procedure covers: adding a user to a
Merchant Center account, registering a GA4 iOS conversion schema, installing a tag through
Tag Manager, scheduling a Braze send. The `orphex-actions` skill
carries the write flow around every such change — finding the write, proposing it, showing
the preview, waiting for the person's decision, confirming, and reporting the outcome — and
none of it is repeated here. This file answers one question: **which procedure walks this
change.**

## Read the procedure before the change

> skill_catalog lists methods, procedures and doctrine; skill_read one before building an analysis or change by hand

The routing map below lets you pick a procedure without a round-trip. It is not the
authority: which changes a connection may make is decided per workspace and plan, and the
procedures are updated server-side without this package moving, so `skill_catalog` is what
exists and `skill_read` is what it says. **Always `skill_read` the live procedure before
proposing its change.** A plan without writes lists none of these procedures; that is the
connection's answer, not an error to work around.

A procedure names the reads its steps start from. A platform whose changes are documented
as a guide rather than a procedure is routed by `orphex-platform-actions`, and what a
platform says right now is `orphex-platform-reads`.

## Every change keeps the write discipline

> Write: action_propose per write_protocol.

> Decide with the user, never for them: show the preview or approval request; action_decide records their approve, reject or cancel.

The rest of that discipline — the preview, the one-time confirmation, the outcome read from
the request's own status, and undoing through a new proposal — is `orphex-actions`.

## Routing map

<!-- generated: routing -->

Each line is one `skill` entry: its id, then a sample of the Turkish and English phrases that indicate it.

- `action_recovery_v1` — değişikliği geri al; list requests awaiting approval
- `activecampaign_account_setup_write_v1` — activecampaign marka kiti oluştur; move an activecampaign user to a group
- `activecampaign_audience_write_v1` — activecampaign listesi oluştur; block email domains on an activecampaign form
- `activecampaign_automation_write_v1` — activecampaign otomasyonunu aç; add a contact to an activecampaign automation
- `activecampaign_campaign_write_v1` — activecampaign kampanyası oluştur; split test an activecampaign campaign
- `activecampaign_crm_settings_write_v1` — activecampaign satış hattı oluştur; activecampaign crm calendar feed
- `activecampaign_crm_write_v1` — activecampaign fırsat oluştur; add a note to an activecampaign deal
- `activecampaign_custom_object_write_v1` — activecampaign özel nesne oluştur; update an activecampaign custom object record
- `activecampaign_field_write_v1` — activecampaign özel alan oluştur; change an activecampaign sender address
- `activecampaign_message_write_v1` — activecampaign sms gönder; assign an activecampaign whatsapp conversation
- `activecampaign_people_write_v1` — activecampaign kişi ekle; add a note to an activecampaign contact
- `activecampaign_send_v1` — activecampaign kampanyasını gönder; resume an activecampaign campaign
- `activecampaign_sms_registration_write_v1` — activecampaign sms kaydı yap; submit activecampaign sms registration
- `activecampaign_store_write_v1` — activecampaign mağaza bağla; test activecampaign browse abandonment
- `activecampaign_tracking_write_v1` — activecampaign site takibini aç; set an activecampaign goal target
- `akinon_campaign_write_v1` — Akinon kampanyası oluştur; generate akinon voucher codes
- `akinon_catalog_write_v1` — Akinon fiyat güncelle; set akinon stock
- `braze_catalog_write_v1` — braze katalog oluştur; replace a braze catalog item
- `braze_content_write_v1` — braze content block oluştur; update a braze translation
- `braze_data_objects_v1` — braze veri nesnesi tiplerini listele; bulk upsert or delete braze data objects
- `braze_delete_v1` — braze kullanıcısını sil; delete braze catalog items
- `braze_person_data_v1` — braze kullanıcı profilini oku; export the braze global control group
- `braze_person_write_v1` — braze kullanıcı özelliklerini güncelle; start a braze cdi sync
- `braze_send_schedule_v1` — braze mesajını zamanla; schedule a braze canvas send
- `braze_send_v1` — braze mesajı gönder; update a braze live activity
- `brevo_account_access_v1` — brevo kullanıcı davet et; invite a brevo user
- `brevo_account_setup_v1` — brevo gönderici ekle; add a brevo sender
- `brevo_automation_build_v1` — brevo otomasyonu oluştur; brevo welcome flow
- `brevo_campaign_send_v1` — brevo kampanyasını gönder; delete a brevo campaign
- `brevo_contact_structure_write_v1` — brevo listesi oluştur; create a brevo list
- `brevo_content_write_v1` — brevo kampanya taslağı oluştur; preview a brevo template
- `brevo_crm_write_v1` — brevo şirket ekle; brevo deal attribute
- `brevo_loyalty_member_v1` — brevo sadakat üyesi ekle; give loyalty points to a brevo member
- `brevo_loyalty_setup_v1` — brevo sadakat programı oluştur; set up a brevo loyalty program
- `brevo_master_account_v1` — brevo ana hesap; create a brevo sub account
- `brevo_message_send_v1` — brevo ile tek kişiye e-posta gönder; reply in brevo conversations
- `brevo_people_write_v1` — brevo kişi ekle; add a contact to brevo
- `brevo_shop_write_v1` — brevo e-ticareti aç; add products to brevo
- `brevo_shopper_write_v1` — brevo istek listesi; delete a brevo payment request
- `brevo_suppression_cleanup_v1` — brevo engelli kişiyi aç; unblock a contact in brevo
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
- `google_business_profile_access_write_v1` — google işletme profiline yönetici ekle; delete a google business location
- `google_business_profile_content_write_v1` — google işletme profilinde gönderi paylaş; delete a google business profile post
- `google_business_profile_location_write_v1` — google işletme bilgilerimi güncelle; update the menu on my google business profile
- `google_business_profile_review_reply_v1` — google yorumuna yanıt ver; delete my reply to a google review
- `ikas_campaign_write_v1` — ikas kampanyası oluştur; generate ikas coupon codes
- `ikas_catalog_write_v1` — ikas kategori ekle; set ikas stock
- `insider_catalog_write_v1` — Insider kataloğuna ürün yükle; add a locale to the insider catalog
- `mailchimp_account_setup_write_v1` — mailchimp webhook ekle; cancel a mailchimp batch
- `mailchimp_audience_write_v1` — mailchimp kitle oluştur; create a mailchimp advanced segment
- `mailchimp_automation_write_v1` — mailchimp otomasyonunu başlat; trigger a mailchimp customer journey
- `mailchimp_campaign_write_v1` — mailchimp kampanya oluştur; comment on a mailchimp campaign
- `mailchimp_content_write_v1` — mailchimp şablon oluştur; publish a mailchimp survey
- `mailchimp_delete_v1` — mailchimp kampanyasını sil; remove someone from a mailchimp tag
- `mailchimp_people_write_v1` — mailchimp kişi ekle; add people to a mailchimp segment
- `mailchimp_send_v1` — mailchimp kampanyasını gönder; pause a mailchimp rss campaign
- `mailchimp_store_write_v1` — mailchimp mağaza ekle; update a mailchimp order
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
- `merchant_center_review_write_v1` — merchant center ürün yorumlarını listele; delete a merchant center review
- `merchant_center_ucp_write_v1` — merchant center ucp ayarları; delete the ucp checkout credential
- `merchant_center_youtube_affiliate_write_v1` — youtube affiliate komisyon oranını değiştir; delete a youtube affiliate commission group
- `meta_business_finance_write_v1` — Meta Business kredi hattı ve faturalarını oku; rename or delete a meta invoice group
- `meta_business_people_access_v1` — Meta Business'a kişi davet et; meta business people and access
- `meta_business_portfolio_assets_v1` — Meta Business portföyünü oku; read a Meta Business portfolio
- `meta_catalog_feed_write_v1` — Meta katalog oluştur; manage a meta catalog and its feeds
- `meta_pixel_signals_sharing_write_v1` — Meta pikselini oluştur veya paylaş; read meta business signals and sharing requests
- `meta_whatsapp_templates_v1` — WhatsApp şablonlarını listele; read whatsapp messaging cost
- `nebim_write_v1` — nebim müşteri ekle; create a nebim sales invoice
- `netmera_app_objects_v1` — netmera segment oluştur; save a netmera notification definition
- `netmera_person_data_v1` — netmera kullanıcı profili oku; mark a netmera inbox message read
- `netmera_send_v1` — netmera push gönder; how many users will a netmera push reach
- `search_console_sitemap_write_v1` — search console sitemap gönder; site haritasını search console'dan kaldır
- `shopify_storefront_tags_v1` — Shopify mağazama GTM kur; set the Shopify storefront tags
- `singular_fraud_rule_change_v1` — Singular fraud kuralı ekle; edit a singular fraud rule
- `singular_publisher_blacklist_change_v1` — Singular publisher blacklist'e ekle; block a publisher's installs in singular
- `singular_tracking_link_create_v1` — Singular tracking link oluştur; make a custom singular link
- `stripe_access_write_v1` — stripe webhook ekle; refresh a linked bank account in stripe
- `stripe_catalog_write_v1` — stripe ürün ekle; archive a stripe product
- `stripe_checkout_write_v1` — stripe ödeme linki oluştur; register a domain for apple pay in stripe
- `stripe_connect_write_v1` — stripe bağlı hesap aç; stripe account risk evaluation
- `stripe_customer_write_v1` — stripe müşteri ekle; stripe billing credits
- `stripe_dispute_fraud_write_v1` — stripe itiraza cevap ver; check fraud risk with stripe radar
- `stripe_invoice_write_v1` — stripe fatura oluştur; add a line to a stripe invoice
- `stripe_issuing_write_v1` — stripe kart çıkar; stripe card design
- `stripe_money_write_v1` — stripe bakiyesini çek; order stripe climate
- `stripe_payment_write_v1` — stripe iade yap; record an offline payment in stripe
- `stripe_quote_tax_write_v1` — stripe teklif oluştur; add a stripe tax id
- `stripe_report_write_v1` — stripe rapor çalıştır; change stripe sigma sql
- `stripe_subscription_write_v1` — stripe abonelik başlat; stripe usage alert
- `stripe_terminal_write_v1` — stripe terminal okuyucu ekle; tap to pay on iphone terms
- `stripe_treasury_write_v1` — stripe treasury ödeme yap; stripe treasury transfer
- `tag_manager_change_v1` — Tag Manager'da değişiklik yayınla; publish a Tag Manager container version
- `tag_manager_platform_tag_install_v1` — GTM'e platform etiketi kur; install a pixel from the Tag Manager community template gallery
- `tiktok_smart_plus_value_rule_set_v1` — TikTok value rule set oluştur; create a tiktok value rule set
- `unity_ads_campaign_v1` — Unity Ads kampanyası oluştur; upload a unity ads creative pack

`skill_catalog` — not this list — is the authority on what exists here, and it returns each entry's summary and the capabilities its flow uses. Always `skill_read` the live entry before executing its flow.

<!-- /generated: routing -->

## What this file deliberately does not carry

- **No steps.** Each procedure's body lives in `skill_read` and updates server-side.
- **No write discipline of its own.** Proposing, deciding and confirming a change are
  `orphex-actions`.
- **No reads.** What a platform says right now is `orphex-platform-reads`.
- **No eligibility.** Which platforms a workspace has connected, and whether its plan and
  settings allow changes, is decided per connection, never here.
