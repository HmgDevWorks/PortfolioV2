# Handoff · PortfolioV2

Abierto para el inventario de pods del 2026-12-17. No hay documentación de producto propia (`docs/plan-estudio.md` es un plan de estudio).

## Siguiente

Pods (inventario del 2026-12-17, ver cuakl/pods-forge docs/POD-INVENTORY.md):

- [ ] (construir) Adoptar el pod `cookie-consent` cuando esté publicado: reconciliar antes con `components/CookieConsent.tsx` del remoto (la copia local no lo tiene) y hacer que `components/GoogleAnalytics.tsx` espere al consentimiento (hoy carga gtag sin condiciones).
- [ ] (construir) Migrar `app/api/contact/route.ts` al pod `contact-form` cuando esté publicado, con el envío por el adaptador nodemailer de `@cuakl/pod-notifications` (hoy es nodemailer con Gmail en línea).
- [ ] (construir) Migrar `app/sitemap.ts`, `app/robots.ts` y `utils/site.ts` al pod `seo-metadata` cuando esté publicado.
- [ ] (construir) Cablear `@cuakl/pod-analytics` con el consentimiento (`components/GoogleAnalytics.tsx` es una copia del cargador de GTM que el pod `cookie-consent` también necesita).
