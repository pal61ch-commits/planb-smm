# Route and immutability contract

The executable source of truth is `routes.mjs`.

## Marketing routes: 80

- `/`
- `/o-kompanii`
- `/uslugi/vedenie-avito`
- `/uslugi/razovaya-nastroyka-avito`
- `/prodvizhenie-instagram`
- `/kejsy/` and 15 published case detail routes
- `/blog/` and 56 article routes
- `/video/` and `/otzyvy/`

These routes must each load one consent loader, one Scrollcraft stylesheet/script pair, and one visual-system stylesheet/script pair. The homepage retains `home-depth`; the remaining 79 marketing routes use `site-depth`.

The 42 new-content routes are:

- `/video/`
- `/otzyvy/`
- `/kejsy/yuridicheskie-uslugi`
- `/blog/agentstvo-ili-chastnyy-avitolog`
- `/blog/audit-akkaunta-avito-pered-prodvizheniem`
- `/blog/ii-prodavec-dlya-avito`
- `/blog/prodvizhenie-yuridicheskih-uslug-na-avito`
- `/blog/statistika-avito-crm-sdelki`
- `/blog/stoimost-kontakta-na-avito`
- `/blog/zakon-o-platformennoy-ekonomike-2026`

- `/blog/brif-dlya-avitologa`
- `/blog/sravnenie-tarifov-vedeniya-avito`
- `/prodvizhenie-instagram`
- `/blog/prodvizhenie-magazina-avtozapchastey-na-avito`

- `/blog/proverka-poziciy-avito-tri-zaprosa`
- `/blog/podklyuchenie-pifagor-profil-avito`
- `/blog/kejs-massazh-avito-kontakty-zapis`
- `/blog/agentstvo-avito-nepreryvnost-vedeniya`

- `/blog/kto-takoy-avitolog-kogda-nuzhen-biznesu`
- `/blog/posty-na-avito-lenta-dlya-biznesa`
- `/blog/agentstva-avito-analitika-avtomatizaciya`

- `/blog/bonusy-avito-uslugi-proverka-usloviy`
- `/blog/kejs-skrytye-karnizy-avito-69-899-kontaktov`
- `/blog/kak-proverit-keysy-avito-agentstva`

- `/blog/svyaz-s-avitologom-vremya-otveta-srochnye-zadachi`
- `/blog/prodlevat-li-vedenie-avito`

- `/blog/opyt-avito-agentstva-v-vashey-nishe`

- `/blog/otricatelnyy-avans-avito-chto-proverit`
- `/blog/padenie-kontaktov-avito-posle-sokrashcheniya-razmeshcheniya`
- `/blog/kak-vybrat-avitologa-dlya-bolshogo-kataloga`

- `/blog/kto-otvechaet-pokupatelyam-na-avito-vybor-podryadchika`

- `/blog/garantiya-zayavok-avitologa-proverka-usloviy`

- `/blog/novyy-avitolog-predlagaet-drugoy-profil`
- `/blog/pifagor-platnoe-prodvizhenie-avito-byudzhet`
- `/blog/otchet-avitologa-kak-proverit-tsifry-i-raboty`
- `/blog/prodazha-dvigateley-avito-foto-nomera-kontakty`

- `/blog/besplatnyy-razbor-ili-platnyy-audit-avito`
- `/blog/oblozhka-i-zagolovok-avito-odno-predlozhenie`
- `/blog/tsena-v-obyavlenii-avito-i-otvet-prodavtsa`
- `/blog/obyavlenie-bankrotstvo-avito-do-posle`
- `/blog/analiz-obyavleniy-konkurentov-avito`

- `/blog/kak-vybrat-avitologa-dlya-tekstov-i-foto`

They have their own metadata and structured-data contracts instead of a baseline copy.

Fifteen existing client-question articles were substantially revised on 6 October
2026 under the owner's explicit publication instruction. Their precise changed
title, description and JSON-LD fields are declared per route in the existing
`BASELINE_DRIFT_ALLOWLIST`; canonical equality and all other checks still apply.

## Current legal routes: 5

- `/rekvizity.html`
- `/oferta.html`
- `/privacy.html`
- `/consent-personal-data.html`
- `/consent-advertising.html`

They load `legal-depth.css` once and do not load Scrollcraft or analytics.

## Immutable baseline comparison: 19 files

### Versioned legal documents: 6

- `legal/consent/planb-ads-2026-08-30-v1.html`
- `legal/consent/planb-pd-2026-08-30-v1.html`
- `legal/consent/planb-pd-2026-09-04-v2.html`
- `legal/offer/planb-offer-2026-08-30-v1.html`
- `legal/privacy/planb-privacy-2026-09-02-v2.html`
- `legal/privacy/planb-privacy-2026-09-04-v3.html`

### Legacy redirects: 4

- `kejsy/rekord-47-zayavok-za-den.html`
- `kejsy/stroy-garant.html`
- `kejsy/stroymestr-s-nulya.html`
- `kejsy/woodcoat-himki.html`

### Search verification: 4

- `google3de4065acce29c37.html`
- `googlea0629084bfd73e1b.html`
- `yandex_09a933844c004bc0.html`
- `yandex_e9cb0566a7467d09.html`

### Separate Sokrat surface: 5

- `sokrat.html`
- `sokrat-start.html`
- `sokrat-tarify.html`
- `sokrat-privacy.html`
- `sokrat-oferta.html`

Sokrat remains outside this redesign. Its application API, auth, payment, analytics, and tool flows require their own release gate.

## Sitemap contract

The expected sitemap contains 83 URLs: the 80 marketing routes, `/sokrat`, `/rekvizity.html`, and `/oferta.html`. Privacy and consent documents remain reachable through site links but are intentionally excluded.

Weekly website batch 2026-10-12: 4 new articles, 2 revisions; 32 canonical blog articles; 56 marketing / 61 active / 59 sitemap URLs. QA fixture lead route and current PD document hashes follow published Mac cutover fef7c180; analytics-consent archived snapshot remains independently pinned.

Weekly website batch 2026-10-19: 3 new articles, 3 revisions; 35 canonical blog articles; 59 marketing / 64 active / 62 sitemap URLs. Two already published Telegram videos are copied unchanged with local posters under the owner18Oct website-video instruction.

Weekly website batch 2026-10-27: 3 new articles, 1 revisions; 38 canonical blog articles; 62 marketing / 67 active / 65 sitemap URLs. One already published Telegram video is copied unchanged with a local poster under the owner18Oct website-video instruction.

Weekly website batch 2026-11-02: 2 new articles, 0 revisions; 40 canonical blog articles; 64 marketing / 69 active / 67 sitemap URLs. New website video embeds are added only when published content is verified and matches the page intent.

Weekly website batch 2026-11-09: 1 new articles, 2 revisions; 41 canonical blog articles; 65 marketing / 70 active / 68 sitemap URLs. New website video embeds are added only when published content is verified and matches the page intent.

Weekly website batch 2026-11-16: 3 new articles, 2 revisions; 44 canonical blog articles; 68 marketing / 73 active / 71 sitemap URLs. New website video embeds are added only when published content is verified and matches the page intent.

Weekly website batch 2026-11-23: 1 new articles, 7 revisions; 45 canonical blog articles; 69 marketing / 74 active / 72 sitemap URLs. New website video embeds are added only when published content is verified and matches the page intent.

Weekly website batch 2026-11-30: 1 new articles, 1 revisions; 46 canonical blog articles; 70 marketing / 75 active / 73 sitemap URLs. New website video embeds are added only when published content is verified and matches the page intent.

Weekly website batch 2026-12-07: 4 new articles, 0 revisions; 50 canonical blog articles; 74 marketing / 79 active / 77 sitemap URLs. New website video embeds are added only when published content is verified and matches the page intent.

Weekly website batch 2026-12-14: 5 new articles, 2 revisions; 55 canonical blog articles; 79 marketing / 84 active / 82 sitemap URLs. New website video embeds are added only when published content is verified and matches the page intent.

Weekly website batch 2026-12-21: 1 new articles, 1 revisions; 56 canonical blog articles; 80 marketing / 85 active / 83 sitemap URLs. New website video embeds are added only when published content is verified and matches the page intent.
