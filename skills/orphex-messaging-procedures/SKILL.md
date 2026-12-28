---
name: orphex-messaging-procedures
description: >-
  Route a change the person asked for on an email, push, SMS or customer-engagement
  platform — ActiveCampaign, Braze, Brevo, Dengage, Emarsys, Firebase, Insider, Mailchimp
  or Netmera — to the Orphex procedure that walks it step by step: sending or scheduling a
  message, a campaign, template or automation, a contact, list or segment, that platform's
  own store, CRM or catalog records, or its account settings. Use it together
  with orphex-actions, which carries the approval-first write flow; this file only names
  which procedure to open. Each procedure states its preconditions, its steps, the limits
  that refuse a change and how to recover. On a connection without writes these procedures
  are not listed, and nothing here makes a change.
---

# Orphex messaging procedures

## When this applies

The person has asked for a change on a platform that messages their own customers:
scheduling a Braze send, building a Brevo automation, adding people to a Mailchimp
audience, deleting an Emarsys segment. The `orphex-actions` skill carries the write flow
around every such change — finding the write, proposing it, showing the preview, waiting for
the person's decision, confirming, and reporting the outcome — and none of it is repeated
here. This file answers one question: **which procedure walks this change.**

## Read the procedure before the change

> skill_catalog lists methods, procedures and doctrine; skill_read one before building an analysis or change by hand

The routing map below lets you pick a procedure without a round-trip. It is not the
authority: which changes a connection may make is decided per workspace and plan, and the
procedures are updated server-side without this package moving, so `skill_catalog` is what
exists and `skill_read` is what it says. **Always `skill_read` the live procedure before
proposing its change.** A plan without writes lists none of these procedures; that is the
connection's answer, not an error to work around.

A procedure names the reads its steps start from. A procedure for any other platform is
routed by `orphex-action-procedures`, a platform whose changes are documented as a guide by
`orphex-platform-actions`, and what a platform says right now is `orphex-platform-reads`.

## Every change keeps the write discipline

> Write: action_propose per write_protocol.

> Decide with the user, never for them: show the preview or approval request; action_decide records their approve, reject or cancel.

The rest of that discipline — the preview, the one-time confirmation, the outcome read from
the request's own status, and undoing through a new proposal — is `orphex-actions`.

## Routing map

<!-- generated: routing -->

Each line is one `skill` entry: its id, then a sample of the Turkish and English phrases that indicate it.

- `activecampaign_account_setup_write_v1` — activecampaign marka kiti oluştur; move an activecampaign user to a group
- `activecampaign_audience_write_v1` — activecampaign listesi oluştur; block email domains on an activecampaign form
- `activecampaign_automation_write_v1` — activecampaign otomasyonunu aç; end a contact's run in an activecampaign automation
- `activecampaign_campaign_write_v1` — activecampaign kampanyası oluştur; split test an activecampaign campaign
- `activecampaign_crm_settings_write_v1` — activecampaign satış hattı oluştur; activecampaign crm calendar feed
- `activecampaign_crm_write_v1` — activecampaign fırsat oluştur; add a note to an activecampaign deal
- `activecampaign_custom_object_write_v1` — activecampaign özel nesne oluştur; update an activecampaign custom object record
- `activecampaign_field_write_v1` — activecampaign özel alan oluştur; change an activecampaign sender address
- `activecampaign_message_write_v1` — activecampaign sms gönder; assign an activecampaign whatsapp conversation
- `activecampaign_people_write_v1` — activecampaign kişi ekle; remove a tag from an activecampaign contact
- `activecampaign_send_v1` — activecampaign kampanyasını gönder; resume an activecampaign campaign
- `activecampaign_sms_registration_write_v1` — activecampaign sms kaydı yap; submit activecampaign sms registration
- `activecampaign_store_write_v1` — activecampaign mağaza bağla; test activecampaign browse abandonment
- `activecampaign_tracking_write_v1` — activecampaign site takibini aç; set an activecampaign goal target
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
- `netmera_app_objects_v1` — netmera segment oluştur; save a netmera notification definition
- `netmera_person_data_v1` — netmera kullanıcı profili oku; mark a netmera inbox message read
- `netmera_send_v1` — netmera push gönder; how many users will a netmera push reach

`skill_catalog` — not this list — is the authority on what exists here, and it returns each entry's summary and the capabilities its flow uses. Always `skill_read` the live entry before executing its flow.

<!-- /generated: routing -->

## What this file deliberately does not carry

- **No steps.** Each procedure's body lives in `skill_read` and updates server-side.
- **No write discipline of its own.** Proposing, deciding and confirming a change are
  `orphex-actions`.
- **No reads.** What a platform says right now is `orphex-platform-reads`.
- **No eligibility.** Which platforms a workspace has connected, and whether its plan and
  settings allow changes, is decided per connection, never here.
