# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

People and small businesses, mostly in Argentina and often on a phone, who may need software built. They want to know what Solotvj is, how working together goes and how to write. A second group reads the legal pages: assistant customers, and Meta when it verifies the business.

## Product Purpose

The public website of Solotvj, a small studio that designs, builds and operates software. It states plain information and does not sell (decided 2026-12-10). Success is a visitor who understands what Solotvj does and knows how to write to it.

## Positioning

Solotvj develops software to order and operates what it builds. Talking a problem over costs nothing, and when something cheaper or free already solves it, Solotvj says so. It also runs a WhatsApp assistant for businesses, which answers the usual questions at any hour and hands the chat to a person when needed; the site mentions it once, without pitching it.

The rental system was retired from the site on 2026-12-10.

## Operating Context

- Static Astro site at solotvj.com.ar, deployed to GitHub Pages on every push to `main`.
- Spanish (Argentine voseo) is the default language; English mirrors the homepage, `/asistente` and the legal pages. `/precios` and `/baja` are Spanish only.
- The contact channel is WhatsApp, with email as the alternative. There is no sign-up on the site.

## Capabilities and Constraints

- Meta uses the privacy policy and the terms. `/privacidad`, `/privacy`, `/terminos`, `/terms`, `/anexo-datos`, `/data-processing` and `/baja` keep their addresses, and their text changes only when the user asks.
- The terms (section 5) say current prices are those published at `/precios`, so that page stays. Prices are in US dollars, billed in pesos.
- `/alquileres` redirects to the homepage.

## Brand Commitments

- The name is written **Solotvj**, set in Onest Bold. There is no logo mark.
- Voice: "we" and "you", sentence case, no emoji, no exclamation marks, no hype words, no slogans.
- The look is notebook paper whose dots turn into a code editor, described in DESIGN.md and steered by the user on 2026-12-10. Sober, with no visible code. It replaced a door plate the user found too impersonal. `design-system/` no longer applies to this site.
- Fixed customer-facing terms: *conversación*, *pasada a tu equipo*, *modo prueba*.

## Evidence on Hand

- The WhatsApp assistant, which Solotvj built and operates. It is finished and functional; as of 2026-12-10 some businesses are trying it in shadow mode and none use it in production yet.
- Past projects, supplied by the user on 2026-12-10: Jumping Ushuaia (equipment reservations, public site and back office, built from scratch because their old system did not quite meet their needs; it streamlines their workflow), the UNTDF bioimpedance laboratory (website and Directus CMS, mainly for congresses, which they began in 2026 and had nowhere to show; its site was down that day, and the user chose to link it anyway) and MechaniKOI (website and SEO for an indie videogame studio, to widen its internet presence).
- There are no other customer names, and no logos, testimonials or usage figures to show. Future work must not invent any.

## Product Principles

- State, don't sell.
- Don't dress things up. Say nothing twice.
- If a sentence does not inform, leave it out.
- Claim only what exists today.
- The way to write to us is always visible.
