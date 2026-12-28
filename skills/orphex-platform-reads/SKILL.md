---
name: orphex-platform-reads
description: >-
  Route a question that names one platform to the Orphex guide that documents that
  platform's own live reads — ad platforms (Google, Meta and its organic pages, TikTok,
  LinkedIn, Pinterest, Snapchat, X, Reddit, Apple Ads, Microsoft Ads, Amazon Ads and DSP,
  Criteo, Taboola, RTB House, Yandex, OpenAI Ads), analytics and app measurement (GA4, Tag
  Manager, Search Console, Merchant Center, Adjust, AppsFlyer, Singular, Firebase,
  Mixpanel, App Store Connect, Google Play), stores and marketplaces (Shopify, Amazon
  seller, Trendyol, Hepsiburada, n11, IKAS, Ticimax, T-Soft, IdeaSoft, Akinon) and CRM,
  messaging and ERP tools (Klaviyo, Dengage, Emarsys, Pipedrive, Nebim). Use it when the
  answer has to be what the platform says right now — current accounts and settings, live
  entity status, fresh performance, orders, listings and stock, recent changes — rather
  than Orphex's stored analytics, and use the analyst skill for the method that surrounds
  the call. This file names which guide to open.
---

# Orphex platform reads

## When this applies

A question that names a platform, or that only the platform can answer: what an account is
configured to do today, which campaigns exist and what state they are in, what a number
looks like before the warehouse has it, what changed recently, what the provider itself is
recommending. The `orphex-analyst` skill carries the method around every call — finding a
capability, naming the workspace, reading the vocabulary first, the window, the evidence
loop and the arithmetic — and none of it is repeated here. This file answers one question:
**which prepared guide documents this platform's reads.**

## Stored and live are two different answers

Orphex holds an ingested warehouse and it reaches the platforms directly, and the two are
not interchangeable. The stored side is wider across time and normalized across providers;
the live side is current and carries each provider's own full vocabulary, including names
the warehouse never models. Neither is a fallback for the other, and a figure taken from
one is not comparable to a figure taken from the other without saying so.

A stored amount is in the workspace's reporting currency; a live provider read is in the ad account's own.

> skill_read one before building an analysis or change by hand, or stating how a number is computed, attributed or denominated.

When a stored read comes back empty, that is a routing signal rather than a finding: read
the source-routing doctrine entry before reporting an absence as a fact about the account.

## Open the guide before the flow

> skill_catalog lists methods, procedures and doctrine; skill_read one before building an analysis or change by hand

The routing map below is pre-knowledge for choosing among them without a round-trip. It is
not the authority: eligibility is decided per workspace and the corpus moves without this
package moving, so `skill_catalog` is what exists and `skill_read` is what it says. **Always
`skill_read` the live entry before executing its flow.** A guide this workspace is not
eligible for is withheld whole, which is the connection speaking and not an error to work
around.

Two things are worth knowing before you pick a row. The **shared** entries, the
`platform_management_reads` rows, carry what is true of every provider — the refs,
coverage and paging discipline, and the account and entity walk — and a provider's own
entry carries only what is different about it, so a platform-named question is answered
from the provider's entry with the shared rules already in hand. And a busy provider is
**more than one entry**: its halves divide on the question a reader arrives with — what an
account is set to, what it did, what changed, how the numbers break down — so pick the half
that matches the question rather than the first row whose name matches the platform.

## Routing map

<!-- generated: routing -->

Each line is one `guide` entry: its id, then a sample of the Turkish and English phrases that indicate it.

- `platform_management_reads_activity_v1` — canlı performans oku; filter performance rows
- `platform_management_reads_structure_v1` — reklam hesaplarını listele; read an account currency and timezone
- `platform_management_reads_v1` — canlı platform okuması; which provider serves what
- `platform_reads_activecampaign_administration_v1` — activecampaign site takibi; draft an activecampaign automation
- `platform_reads_activecampaign_commerce_v1` — activecampaign siparişleri; activecampaign abandoned browsing
- `platform_reads_activecampaign_communication_v1` — activecampaign kampanyasını açanlar; activecampaign email history
- `platform_reads_activecampaign_crm_v1` — activecampaign fırsatları; activecampaign saved replies
- `platform_reads_activecampaign_people_v1` — activecampaign kişileri; activecampaign excluded addresses
- `platform_reads_activecampaign_performance_v1` — activecampaign kampanya performansı; activecampaign automation goals
- `platform_reads_activecampaign_v1` — activecampaign kampanyaları; activecampaign whatsapp templates
- `platform_reads_adform_v1` — adform advertisers; adform hesapları
- `platform_reads_adjust_activity_v1` — install sayısı; mmp attribution read
- `platform_reads_adjust_segments_v1` — Adjust haftalık kırılım; installs by source app
- `platform_reads_adjust_v1` — adjust; adjust partner forwarding
- `platform_reads_ahrefs_v1` — ahrefs; ahrefs sıralama takibi
- `platform_reads_akinon_v1` — akinon ürünlerim; connected akinon stores
- `platform_reads_amazon_ads_dsp_v1` — amazon dsp hedefleme; amazon dsp campaign insights
- `platform_reads_amazon_ads_v1` — amazon reklam performansı; amazon ads metrics
- `platform_reads_amazon_seller_account_actions_v1` — amazon abonelik satışları; amazon seller subscriptions
- `platform_reads_amazon_seller_external_fulfillment_v1` — amazon external fulfillment; amazon service jobs
- `platform_reads_amazon_seller_v1` — amazon listelerim; amazon seller central
- `platform_reads_amazon_seller_wallet_invoices_v1` — amazon cüzdan bakiyem; delivery by amazon invoice status
- `platform_reads_amazon_seller_warehousing_v1` — amazon awd stok; amazon warehousing and distribution
- `platform_reads_app_store_v1` — App Store Connect uygulamalarını listele; read average App Store rating without review text
- `platform_reads_apple_ads_activity_v1` — Apple Ads performans; who changed my apple ads campaign
- `platform_reads_apple_ads_v1` — apple ads; Apple Ads app screenshots and previews
- `platform_reads_appsflyer_activity_v1` — appsflyer performans; revenue by acquisition date
- `platform_reads_appsflyer_v1` — appsflyer; what changed in appsflyer
- `platform_reads_bing_v1` — microsoft ads; microsoft ads reklam onay durumu
- `platform_reads_brevo_administration_v1` — brevo senders; brevo custom roles
- `platform_reads_brevo_crm_v1` — brevo crm; brevo crm files
- `platform_reads_brevo_ecommerce_v1` — brevo products; brevo payment request
- `platform_reads_brevo_loyalty_v1` — brevo loyalty; brevo wallet pass
- `platform_reads_brevo_people_v1` — brevo kişileri; brevo custom object records
- `platform_reads_brevo_v1` — brevo kampanyaları; brevo attributed revenue
- `platform_reads_criteo_structure_v1` — Criteo reklamveren listesi; criteo entity settings
- `platform_reads_criteo_v1` — criteo performans; compare criteo with another channel
- `platform_reads_dengage_activity_v1` — dengage gönderim sayıları; dengage instant push report
- `platform_reads_dengage_changes_v1` — dengage kişi bilgisi; dengage erasure request status
- `platform_reads_dengage_v1` — dengage gönderimleri; dengage import job status
- `platform_reads_emarsys_v1` — emarsys campaigns; emarsys segmentleri
- `platform_reads_firebase_v1` — firebase projesi; firebase audiences
- `platform_reads_google_activity_v1` — Google performans oku; which keyword match type performed
- `platform_reads_google_ad_manager_forecast_v1` — gam availability forecast; gam trafik tahmini
- `platform_reads_google_ad_manager_programmatic_v1` — gam proposals waiting for us; which advertiser ran this ad on my site
- `platform_reads_google_ad_manager_targeting_v1` — gam key values; ad manager content taxonomy categories
- `platform_reads_google_ad_manager_v1` — google ad manager siparişleri; mcm child publisher invitation
- `platform_reads_google_ad_manager_video_v1` — gam live stream status; ad manager cdn configuration
- `platform_reads_google_analytics_activity_v1` — analytics oturum verisi; GA4 attribution paths
- `platform_reads_google_analytics_segments_v1` — GA4 hangi metrikleri destekliyor; list ga4 dimensions and metrics
- `platform_reads_google_analytics_v1` — ga4; which app does this GA4 property measure
- `platform_reads_google_assets_v1` — Google başlık hangi pozisyona pinli; which ads use this asset
- `platform_reads_google_business_profile_v1` — google işletme profili performansı; what does google show for my business
- `platform_reads_google_changes_v1` — Google değişiklik geçmişi; google recommendations
- `platform_reads_google_conversions_v1` — dönüşüm hedefleri; when did a conversion setting change
- `platform_reads_google_criteria_v1` — Google kampanya ülke kırılımı; which audience is profitable
- `platform_reads_google_segments_v1` — Google kırılımları neler; placement performance
- `platform_reads_google_studies_v1` — Google deneyi anlamlı mı; did my ads lift awareness
- `platform_reads_google_travel_v1` — Google otel sınıfına göre performans; hotel performance by city
- `platform_reads_google_v1` — google ads; ad approval status google
- `platform_reads_hardal_v1` — hardal ziyaretçileri; hardal leads
- `platform_reads_hepsiburada_v1` — hepsiburada ürünlerim; hepsiburada orders
- `platform_reads_ideasoft_v1` — ideasoft siparişleri; ideasoft skus
- `platform_reads_ikas_v1` — ikas; ikas siparişleri
- `platform_reads_klaviyo_v1` — klaviyo campaigns; klaviyo kampanyaları
- `platform_reads_linkedin_activity_v1` — linkedin spend; linkedin ad level report
- `platform_reads_linkedin_v1` — linkedin; linkedin kitleleri
- `platform_reads_mailchimp_v1` — mailchimp accounts; mailchimp siparişleri
- `platform_reads_merchant_center_structure_v1` — merchant center alt hesapları; merchant center availability
- `platform_reads_merchant_center_v1` — merchant center; merchant center conversion value
- `platform_reads_meta_activity_v1` — Meta performans oku; how many purchases on meta
- `platform_reads_meta_catalog_v1` — meta catalog products; meta katalog feed zamanlaması
- `platform_reads_meta_changes_v1` — Meta değişiklik geçmişi; meta recommendations
- `platform_reads_meta_segments_v1` — Meta kırılımları; meta creative asset breakdown
- `platform_reads_meta_social_v1` — bağlı facebook sayfalarını listele; organic reach and views
- `platform_reads_meta_v1` — meta; meta custom conversions
- `platform_reads_mixpanel_v1` — mixpanel events; mixpanel kayıtlı rapor
- `platform_reads_n11_v1` — n11 ürünlerim; n11 catalog search
- `platform_reads_nebim_v1` — nebim sorgusu çalıştır; nebim procedure
- `platform_reads_openai_ads_activity_v1` — OpenAI Ads performansı; openai ads attributed events
- `platform_reads_openai_ads_v1` — OpenAI Ads hesabını listele; openai ads account currency
- `platform_reads_pinterest_v1` — pinterest; pinterest haftalık performans
- `platform_reads_pipedrive_communication_v1` — Pipedrive e-postaları; Pipedrive deal files and emails
- `platform_reads_pipedrive_crm_v1` — Pipedrive CRM oku; Pipedrive activity notes products
- `platform_reads_pipedrive_relations_v1` — Pipedrive takipçileri ve katılımcılar; Pipedrive teams roles permission sets
- `platform_reads_playstore_structure_v1` — Play Store uygulama listesi; google play app recovery actions
- `platform_reads_playstore_v1` — google play okuması; play store data freshness
- `platform_reads_reddit_structure_v1` — Reddit Ads hesaplarını listele; reddit ad group bid strategy
- `platform_reads_reddit_v1` — Reddit Ads performans; reddit ads change history
- `platform_reads_rtb_house_v1` — rtb house performansı; rtb house count convention
- `platform_reads_search_console_v1` — search console; which pages rank
- `platform_reads_shopify_activity_v1` — Shopify satışları; Shopify son dakikalar
- `platform_reads_shopify_v1` — shopify; list Shopify segments
- `platform_reads_singular_activity_v1` — Singular install sayısı; singular data freshness
- `platform_reads_singular_segments_v1` — Singular kırılımları; singular filter by app
- `platform_reads_singular_v1` — singular; singular tracking links
- `platform_reads_snapchat_changes_v1` — Snapchat değişiklik geçmişi; snapchat budget before and after
- `platform_reads_snapchat_structure_v1` — Snapchat organizasyon; snapchat custom conversions
- `platform_reads_snapchat_v1` — snapchat performans; snapchat ad account list
- `platform_reads_stripe_balance_v1` — stripe bakiyesi; stripe financial accounts
- `platform_reads_stripe_cards_v1` — stripe issuing kartları; stripe terminal locations
- `platform_reads_stripe_connect_v1` — stripe bağlı hesaplar; stripe risk signals
- `platform_reads_stripe_payments_v1` — stripe ödemeleri; stripe fraud reviews
- `platform_reads_stripe_subscriptions_v1` — stripe abonelikleri; stripe upcoming invoice
- `platform_reads_stripe_v1` — stripe ürünleri; what can orphex do with stripe
- `platform_reads_taboola_v1` — taboola reklamları; taboola change history
- `platform_reads_tag_manager_v1` — GTM container denetimi; is the GA4 tag installed in GTM
- `platform_reads_ticimax_v1` — ticimax siparişlerim; ticimax üyeleri
- `platform_reads_tiktok_activity_v1` — TikTok performans oku; tiktok view-through conversions
- `platform_reads_tiktok_segments_v1` — TikTok ülke kırılımı; tiktok hourly breakdown
- `platform_reads_tiktok_v1` — tiktok; tiktok business center hierarchy
- `platform_reads_trendyol_v1` — trendyol ürünlerim; trendyol müşteri soruları
- `platform_reads_tsoft_v1` — t-soft storefront; t-soft iptal iade
- `platform_reads_twitter_conversions_v1` — X Ads dönüşüm sayısı; x ads web event tags
- `platform_reads_twitter_structure_v1` — X Ads hesaplarını listele; which currency is this x ads campaign in
- `platform_reads_twitter_v1` — X Ads performans; x ads clicks and cpc
- `platform_reads_upspring_v1` — upspring; upspring marka analizi
- `platform_reads_woocommerce_v1` — woocommerce ürün yorumları; woocommerce star ratings
- `platform_reads_yandex_activity_v1` — yandex kampanya performansı; yandex keyword performance
- `platform_reads_yandex_v1` — yandex; yandex dönüşüm hedefleri
- `tiktok_business_messaging_v1` — TikTok işletme mesajı gönder; TikTok messaging webhook status
- `tiktok_catalog_video_v1` — TikTok katalog videoları; TikTok catalog trending products
- `tiktok_lead_sheet_export_v1` — tiktok lead formunu google sheets'e aktar; TikTok lead form export
- `tiktok_organic_actions_v1` — tiktok yorumuna yanıt ver; TikTok creator post advertising authorization

`skill_catalog` — not this list — is the authority on what exists here, and it returns each entry's summary and the capabilities its flow uses. Always `skill_read` the live entry before executing its flow.

<!-- /generated: routing -->

## What this file deliberately does not carry

- **No flows.** The stepwise bodies live in `skill_read` and update server-side.
- **No vocabulary.** Which metrics and dimensions a provider publishes is the provider's
  own guide, and below that the live read's own answer.
- **No eligibility.** Which platforms a workspace has connected is decided per connection,
  never here; a platform absent from a catalog is not a platform Orphex cannot read.
- **No method.** Capability discovery, workspace addressing, windows and aggregation are
  `orphex-analyst`.
- **No write discipline.** This is the read side; proposing and confirming a change is a
  separate surface with its own rules.
