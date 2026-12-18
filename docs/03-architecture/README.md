# Arquitectura Conceptual y Despliegue del Sistema 🏗️

Esta sección presenta la arquitectura técnica de alto nivel de **`Wamtɵrmarɵpik — Diccionario Misak`** (`v0.9.0`), detallando sus principios de ingeniería, la separación de responsabilidades en el monorepo, su topología de despliegue cloud a `` `$0 USD` `` (**arc42 §7**), el modelo conceptual de dominio y la estrategia de soberanía y seguridad en `7` capas (`Spec 023`).

> **Nota de Gobernanza y Seguridad (Zero-Leak Policy):** Los documentos de esta sección describen la arquitectura desde una perspectiva conceptual, operativa y sanitizada. Las credenciales, identificadores privados de cuenta, URLs internas reales, correos personales y volcados brutos del corpus se mantienen fuera del repositorio público.

---

## 📐 Índice de Documentos de Arquitectura

1. 🌐 **[Topología del Sistema, Monorepo y Clean Architecture](system-topology.md)**
   - Arquitectura cliente-servidor de mismo origen (BFF Edge en Pages Functions / Nginx Docker), monorepo `pnpm` y capas de **Clean Architecture** en Fastify 5.
2. 🚀 **[Arquitectura de Despliegue y Operación (`$0 USD` — arc42 §7)](deployment-and-operations.md)**
   - Modelo C4 sanitizado (`Cloudflare Pages → Render Docker → Neon PostgreSQL 18 + R2 Privado`), contención en `512 MB RAM`, *keep-warm*, respaldos AES-256, escaneo antimalware **ClamAV** diario en CI y contrato de variables de entorno.
3. 🗄️ **[Modelo Conceptual de Dominio](domain-model-conceptual.md)**
   - Diagrama ER conceptual de las entidades lingüísticas (`1.671` sentidos, `1.789` formas), taxonomía (`76` nodos `C1`–`C6`), matriz bilingüe (`0` migraciones nuevas en `Spec 022`), `46` abreviaturas, medios WebP (`HeroSlide`, `TaxonomiaMedio`) y gobernanza.
4. 🎨 **[Arquitectura Frontend, Sistema de Diseño y PWA](frontend-design-system.md)**
   - Cliente React 19 + Vite 8 (`Rolldown` + `Oxc`), `4` chunks admin aislados, tipografía **`Andika` WOFF2-only (`ADR-0016`)**, motor dual `<NamtrikInlineText language="namtrik" | "spanish" />` (`Spec 022`), **Espiral polar `C¹` Hermite**, scroll en documento raíz, Lightbox `<dialog>` *top-layer* y Workbox `image`-only.
5. 🛡️ **[Soberanía de Datos Indígenas (CARE) y Postura de Seguridad](data-sovereignty-and-security.md)** & **[Política de Seguridad (`SECURITY.md`)](../../SECURITY.md)**
   - Implementación arquitectónica de los Principios CARE, las `7` capas defensivas (`edgeProxyGuard`, `publicAccessGuard`, anti-*ZIP bomb*, MPEG Layer III, CDR WebP, allowlist `10` MIMEs + `415`, ClamAV asíncrono en CI), rotación CAS y respaldos cifrados AES-256.
