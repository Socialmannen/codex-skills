# Changelog

## Ej publicerat

- Tydliggjort appägarens checklista för HTTPS-staging, separat testdatabas, hemliga servervariabler och skillnaden mellan intern appport och publik URL. Lagt till SBS som markerat portexempel och varning mot att exponera databasportar.
- Utökat web-to-mobile-app med ett återanvändbart upplägg för isolerad iOS- och Android-testning: staging-backend, lokal Supabase, HTTPS/nätverksväg, simulatorer, fysiska enheter och tydlig evidens per plattform.
- Skärpt web-to-mobile-app med tidig kontroll av Xcode/JDK/Android SDK, KVM eller fysiska enheter, byggd HTTPS-routning och tydliga bevissteg från sync till installerad app. Kompletterat app-store-readiness med WebView-pilotbevis, faktisk CORS/origin-kontroll samt rättigheter och villkor för kartor, bilder och externa dataflöden.
- Förtydligat mobilskills efter granskning av SBS, Dedquist, Spelkväll och Träningsapp: korsappberoenden, dynamisk katalog, osynkade träningsdata, sensorstöd och motsägande spelvillkor.
- Lagt till app-store-readiness med källbelagda avslagsfall och kontroll av exakt butiksversion samt web-to-mobile-app med felsökning av installerade webbklienter. Jämförelsen med fyra externa skills finns i [ursprungsunderlaget](docs/PROVENANCE.md#mobilappar).
- Utökat UI-vägledningen med formulärfel, inmatningsmetoder, dialoger, containerfrågor och tillgänglig rörelse efter granskning av GoogleChrome Modern Web Guidance.
- Utökat SEO med källkritisk konkurrentanalys och tydlig skillnad mellan observationer och trafikuppskattningar.
- Kompletterat onboarding med rättvisande, tillgänglig framstegsvisning och mätbara hypoteser.
- Förtydligat hur moderna webbfunktioner väljs utifrån webbläsarstöd, tillgänglighet och projektets komponenter.

## 1.0.0 - 2026-11-14

- Skapat en separat Codex-version av Socialmannen/skills från revision e09293227511c642ac5e00c2f4b775f1d01bd911.
- Omarbetat samtliga 28 skills för verkliga projektverktyg, Git, lokala ändringar och proportionerlig verifiering.
- Lagt till browser-qa, preview-deploy och git-pr.
- Förtydligat tillgänglighet, mobilbeteende, motion, SEO-botar, tracking och juridisk källkontroll.
- Lagt till starturval, svensk dokumentation och Codex UI-metadata.
- Lagt till en installerare med dry-run, kollisionsskydd och uppdatering av oförändrade hanterade skills.
- Lagt till validerare, beteendetester och GitHub Actions.
