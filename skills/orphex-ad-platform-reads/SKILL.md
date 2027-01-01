---
name: orphex-ad-platform-reads
description: >-
  Route a question that names one advertising platform to the Orphex guide that documents
  that platform's own live reads — Google Ads, Meta (its ads, catalog, Facebook Pages and
  Instagram), TikTok (its ads, catalog, creator and messaging accounts), LinkedIn,
  Pinterest, Snapchat, X, Reddit, Apple Ads, Microsoft Ads, Amazon Ads and DSP, Criteo,
  Taboola, RTB House, Adform, Yandex, OpenAI Ads and the ad server Google Ad Manager. Use it
  when the answer has to be what the platform says right now — account settings, which
  campaigns, ad sets, ads or line items exist and their status, fresh performance and
  breakdowns, recent changes — rather than Orphex's stored analytics, and use
  orphex-analyst for the method that surrounds the call. Analytics, store, CRM, messaging
  and payment platforms are orphex-platform-reads. This file names which guide to open.
---

# Orphex ad platform reads

## When this applies

A question that names an advertising platform and that only the platform can answer: what an
ad account is set to today, which campaigns are active and on what budget, what a number
looks like before the warehouse has it, what changed this week, what the platform itself
recommends. The `orphex-analyst` skill carries the method around every call — finding a
capability, naming the workspace, reading the vocabulary first, the window, the evidence
loop and the arithmetic — and none of it is repeated here. This file answers one question:
**which prepared guide documents this ad platform's reads.**

Every other platform's read guides, from analytics and app measurement to stores, CRM,
messaging and payments, are routed by `orphex-platform-reads`. An ad platform with no row
below may have its guide there too, so look there before reporting that it has none.

## Stored and live are two different answers

Orphex also holds an ingested warehouse, normalized across platforms and wider in time; the
live read is current and in the platform's own vocabulary. Neither is a fallback for the
other, and a figure from one is not comparable to a figure from the other without saying so.
A stored amount is in the workspace's reporting currency; a live one is in the ad account's
own.

> skill_read one before building an analysis or change by hand, or stating how a number is computed, attributed or denominated.

## Open the guide before the flow

> skill_catalog lists methods, procedures and doctrine; skill_read one before building an analysis or change by hand

The routing map below lets you pick a guide without a round-trip. It is not the authority:
eligibility is decided per workspace and the guides are updated server-side without this
package moving, so `skill_catalog` is what exists and `skill_read` is what it says. **Always
`skill_read` the live entry before executing its flow.** A guide this workspace is not
eligible for is withheld whole; that is the connection's answer, not an error to work
around.

Two things are worth knowing before you pick a row. What is true of every platform — the
refs, coverage and paging discipline, and the account and entity walk — is in the shared
guide `platform_management_reads_v1`, so a platform's own guide carries only what is
different about it. And a busy platform has **more than one guide**, divided by the question
a reader arrives with: what an account is set to, what it did, what changed, how the numbers
break down. Pick the one that matches the question rather than the first row whose name
matches the platform.

## Routing map

<!-- generated: routing -->

Each line is one `guide` entry: its id, then a sample of the Turkish and English phrases that indicate it.

- `platform_reads_adform_v1` — adform advertisers; adform master data
- `platform_reads_amazon_ads_dsp_v1` — amazon dsp hedefleme; amazon dsp campaign insights
- `platform_reads_amazon_ads_v1` — amazon reklam performansı; amazon ads metrics
- `platform_reads_apple_ads_activity_v1` — Apple Ads performans; who changed my apple ads campaign
- `platform_reads_apple_ads_v1` — apple ads; Apple Ads app screenshots and previews
- `platform_reads_bing_v1` — microsoft ads; microsoft ads reklam onay durumu
- `platform_reads_criteo_structure_v1` — Criteo reklamveren listesi; criteo entity settings
- `platform_reads_criteo_v1` — criteo performans; compare criteo with another channel
- `platform_reads_google_activity_v1` — Google performans oku; which keyword match type performed
- `platform_reads_google_ad_manager_administration_v1` — gam advertiser companies; gam değişiklik geçmişi
- `platform_reads_google_ad_manager_forecast_v1` — gam availability forecast; gam trafik tahmini
- `platform_reads_google_ad_manager_programmatic_v1` — gam proposals waiting for us; which advertiser ran this ad on my site
- `platform_reads_google_ad_manager_targeting_v1` — gam key values; ad manager content taxonomy categories
- `platform_reads_google_ad_manager_v1` — google ad manager siparişleri; mcm child publisher invitation
- `platform_reads_google_ad_manager_video_v1` — gam live stream status; ad manager cdn configuration
- `platform_reads_google_assets_v1` — Google başlık hangi pozisyona pinli; which ads use this asset
- `platform_reads_google_changes_v1` — Google değişiklik geçmişi; google recommendations
- `platform_reads_google_conversions_v1` — dönüşüm hedefleri; when did a conversion setting change
- `platform_reads_google_criteria_v1` — Google kampanya ülke kırılımı; which audience is profitable
- `platform_reads_google_segments_v1` — Google kırılımları neler; placement performance
- `platform_reads_google_studies_v1` — Google deneyi anlamlı mı; did my ads lift awareness
- `platform_reads_google_travel_v1` — Google otel sınıfına göre performans; hotel performance by city
- `platform_reads_google_v1` — google ads; ad approval status google
- `platform_reads_linkedin_activity_v1` — linkedin spend; linkedin ad level report
- `platform_reads_linkedin_v1` — linkedin; linkedin kitleleri
- `platform_reads_meta_activity_v1` — Meta performans oku; how many purchases on meta
- `platform_reads_meta_catalog_v1` — meta catalog products; meta katalog feed zamanlaması
- `platform_reads_meta_changes_v1` — Meta değişiklik geçmişi; meta recommendations
- `platform_reads_meta_segments_v1` — Meta kırılımları; meta creative asset breakdown
- `platform_reads_meta_social_v1` — bağlı Facebook sayfalarını listele; organic reach and views
- `platform_reads_meta_v1` — meta; meta custom conversions
- `platform_reads_openai_ads_activity_v1` — OpenAI Ads performansı; openai ads attributed events
- `platform_reads_openai_ads_v1` — OpenAI Ads hesabını listele; openai ads account currency
- `platform_reads_pinterest_v1` — pinterest; pinterest haftalık performans
- `platform_reads_reddit_structure_v1` — Reddit Ads hesaplarını listele; reddit ad group bid strategy
- `platform_reads_reddit_v1` — Reddit Ads performans; reddit ads change history
- `platform_reads_rtb_house_v1` — rtb house performansı; rtb house count convention
- `platform_reads_snapchat_changes_v1` — Snapchat değişiklik geçmişi; snapchat budget before and after
- `platform_reads_snapchat_structure_v1` — Snapchat organizasyon; snapchat custom conversions
- `platform_reads_snapchat_v1` — snapchat performans; snapchat ad account list
- `platform_reads_taboola_v1` — taboola reklamları; taboola change history
- `platform_reads_tiktok_activity_v1` — TikTok performans oku; tiktok view-through conversions
- `platform_reads_tiktok_catalog_v1` — tiktok catalog products; tiktok katalogda reddedilen ürünler
- `platform_reads_tiktok_segments_v1` — TikTok ülke kırılımı; tiktok placement breakdown
- `platform_reads_tiktok_v1` — tiktok; tiktok business center hierarchy
- `platform_reads_twitter_conversions_v1` — X Ads dönüşüm sayısı; x ads web event tags
- `platform_reads_twitter_structure_v1` — X Ads hesaplarını listele; which currency is this x ads campaign in
- `platform_reads_twitter_v1` — X Ads performans; x ads clicks and cpc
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
- **No vocabulary.** Which metrics and dimensions a platform publishes is its own guide,
  and below that the live read's own answer.
- **No eligibility.** Which platforms a workspace has connected is decided per connection,
  never here; a platform absent from a catalog is not a platform Orphex cannot read.
- **No method.** Capability discovery, workspace addressing, windows and aggregation are
  `orphex-analyst`.
- **No write discipline.** This is the read side; proposing and confirming a change is
  `orphex-actions`.
