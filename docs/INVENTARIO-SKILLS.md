# Inventario de skills — Agencia de viajes (Chroma Travel / Fénix Traveler)

Fecha: 2026-12-01 · Repo `chromatravel.online` · PR: https://github.com/chromatravelboutique-crypto/chromatravel.online/pull/2 (rama `ccr-d4eaf8be-b94chy` → `main`).

Inventario de trading: `trader/docs/INVENTARIO-SKILLS.md`.

---

## 1. Resumen

**28 skills** en `.claude/skills/` (8 marketing + 16 redes sociales + 4 datos). Solo son archivos de Claude Code: **no cambian la web, el build ni el deploy de Railway**. Origen, commit y licencia en `.claude/skills/README.md`; licencias en `.claude/skills/LICENSE-*`.

---

## 2. Instalado

| Origen (licencia) | Skills |
|---|---|
| **coreyhaines31/marketingskills** (MIT) | `cro`, `seo-audit`, `ai-seo`, `schema`, `programmatic-seo`, `copywriting`, `emails`, `conversion-tracking` |
| **social-media-skills/skills** (MIT) | `brand-profile`, `voice-builder`, `social-strategy`, `content-pillars`, `content-calendar`, `batch-content-plan`, `reels-script`, `carousel-writer`, `hook-writer`, `hashtag-strategy`, `instagram-growth`, `instagram-seo`, `tiktok-script`, `tiktok-growth`, `facebook-strategy`, `ugc-and-influencer` |
| **Unknown-333/awesome-data-engineering-skills** (Apache 2.0) | `optimizing-sql-queries`, `implementing-data-quality-checks`, `masking-pii-data`, `designing-data-contracts` |

---

## 3. Guía: para qué sirve cada skill

Claude las activa solo cuando pides algo relacionado, o se llaman con `/nombre-de-la-skill`. Al usarlas se respetan las reglas de `CLAUDE.md`: Chroma = inclusivo LGBT+, Fénix = lujo, `useBrand()` en toda copia por marca.

### 3.1 Web, conversión y SEO
| Skill | Para qué en la agencia |
|---|---|
| `cro` | Más reservas desde el cotizador y el checkout (`tarifas-especiales-section.tsx`) |
| `copywriting` | Textos de páginas de destinos, paquetes y ofertas |
| `seo-audit` | Auditoría SEO técnica y local (por qué una página no posiciona) |
| `ai-seo` | Que ChatGPT, Gemini y Perplexity citen tus destinos; `llms.txt` |
| `schema` | JSON-LD de hoteles, ofertas, eventos LGBT+, FAQ |
| `programmatic-seo` | Páginas por destino/hotel a escala sin contenido flojo |
| `conversion-tracking` | GA4, Meta Pixel/CAPI y Google Ads midiendo reservas reales |
| `emails` | Newsletter semanal, seguimiento de leads y cotizaciones |

### 3.2 Redes sociales
| Skill | Para qué |
|---|---|
| `brand-profile` | **Primero**: perfil de cada marca (quién eres, a quién vendes, qué no dices) |
| `voice-builder` | Guía de voz a partir de tus textos reales |
| `social-strategy` | En qué redes enfocarte y qué lograr |
| `content-pillars` | 3–5 temas recurrentes (destinos, eventos LGBT+, lujo, tips…) |
| `content-calendar` | Ritmo semanal de publicaciones |
| `batch-content-plan` | Planear un mes de posts en una sesión |
| `reels-script` | Guiones de Reels de Instagram |
| `tiktok-script` | Guiones de TikTok |
| `carousel-writer` | Carruseles (Instagram, LinkedIn, TikTok) |
| `hook-writer` | El gancho de los primeros segundos o la primera línea |
| `hashtag-strategy` | Hashtags y palabras clave de búsqueda |
| `instagram-growth` / `instagram-seo` | Crecer y aparecer en la búsqueda de Instagram |
| `tiktok-growth` | Crecer en TikTok |
| `facebook-strategy` | Facebook: Reels, Feed y Grupos |
| `ugc-and-influencer` | Campañas con creadores e influencers, permisos y disclosure |

### 3.3 Datos y base de datos
| Skill | Para qué |
|---|---|
| `optimizing-sql-queries` | Consultas lentas en PostgreSQL (EXPLAIN, índices) |
| `implementing-data-quality-checks` | Detectar datos malos en reservas, leads y bloqueos |
| `masking-pii-data` | Proteger datos de clientes (pasaportes, teléfonos, correos) |
| `designing-data-contracts` | Que un cambio de esquema no rompa reportes ni integraciones |

### 3.4 Flujo recomendado para redes
1. `brand-profile` para Chroma y otro para Fénix (guárdalos, p. ej., en `marketing/chroma/` y `marketing/fenix/`).
2. `voice-builder` con posts o textos reales de cada marca.
3. `social-strategy` → `content-pillars` → `content-calendar`.
4. `batch-content-plan` para el mes, y `reels-script` / `carousel-writer` / `hook-writer` para cada pieza.

---

## 4. Revisión de seguridad

Contenido escaneado antes de copiar (red, ejecución de comandos, instrucciones ocultas, caracteres invisibles): **nada malicioso**. Son instrucciones en Markdown; los únicos scripts (`conversion-tracking/scripts/*.py`) procesan JSON locales y no usan red. No se incluyó `scheduling-and-queue` (publica vía WoopSocial, de pago).

---

## 5. Encontrado y útil, **no instalado**

### 5.1 Reservas, vuelos, facturación y mensajería
| Repo | Licencia | Nota |
|---|---|---|
| bokangsibolla/duffel-mcp | MIT | **Reemplazo de Amadeus Self-Service**. Duffel cobra por boleto; buscar es gratis |
| cmendezs/mcp-cfdi-mx | Apache | Genera y sella CFDI 4.0 y complemento de pagos; timbrado con tu PAC |
| SAT-CFDI/python-satcfdi | MIT | CFDI, PACs (Finkok, SW Sapien), lista 69B |
| negm17111995/mcp-server (MAQAMI) | MIT | 3M+ hoteles, otra fuente de inventario |
| mtnrabi/travel-agent-skills | MIT | Paridad de tarifas, alertas, itinerarios |
| deusyu/google-maps-skill | MIT | Rutas y lugares cerca de hoteles (API de Google de pago tras cuota gratis) |
| mnsmasum62786/was-whatsapp-cloud-mcp | MIT | WhatsApp Business oficial de Meta (cobra por plantilla) |
| nakulben/whatsapp-mcp | MIT | Plantillas de WhatsApp (confirmaciones, vouchers) |
| czlonkowski/n8n-skills | MIT | Automatización con n8n |
| lackeyjb/playwright-skill | MIT | Probar el checkout con navegador |
| vercel-labs/agent-browser | Apache | Navegador ligero para agentes |
| HubSpot/agent-cli-skills | Apache | Solo si cambias tu CRM a HubSpot |

### 5.2 Marketing, anuncios y contenido
| Repo | Licencia | Nota |
|---|---|---|
| coreyhaines31/marketingskills (resto) | MIT | `revops`, `sales-enablement`, `ab-testing`, `analytics`, `ads`… |
| AgriciDaniel/claude-ads | MIT | Auditoría de Meta/Google Ads |
| AgriciDaniel/claude-blog | MIT | Guías de destino SEO (se solapa con tu generador de blog) |
| LeadMagic/gtm-skills | MIT | Go-to-market, RevOps |

### 5.3 Redes sociales
| Repo | Licencia | Nota |
|---|---|---|
| oliverames/meta-mcp-server | MIT | Publica en Facebook/Instagram/Threads, Ads, Insights, CAPI. Token de Meta (gratis), cuenta Business |
| adelaidasofia/instagram-mcp | MIT | Instagram multi-cuenta (Chroma + Fénix) |
| AleemHaider/instagram-mcp | MIT | Instagram, 24 herramientas |
| openclaudia/openclaudia-skills | MIT | 78 skills de marketing |
| borghei/Claude-Skills | MIT | `social-content` |
| charlie947/social-media-skills | MIT | Basadas en tu voz |
| guyaga/claude-code-social-media-skill | MIT | Requiere upload-post.com (de pago) |

---

## 6. Costos

| Gratis | Gratis, pero el servicio cobra | De pago |
|---|---|---|
| Todas las skills instaladas; API de Meta para publicar; leer campañas de Ads; CFDI local | Timbrado PAC; Duffel por boleto; WhatsApp por plantilla; Google Maps tras cuota; n8n Cloud | upload-post.com |

---

## 7. Descartado

| Motivo | Repos |
|---|---|
| Sin licencia | liteapi-travel/liteapi-travel-skill, ComposioHQ/awesome-claude-skills, openai/skills, walidboulanouar/n8n-claude-code-template, tivojn/google-maps-api-skill, moizkamran/ExcursioX, TravelXML/Free-Hotel-Booking-Engine |
| No existen | tanjim67/Travellanda-XML-Integration, DIDA-AI/Dida-Hotel-MCP-Global, Jem-HR/pywa-mcp-server |
| Uso no comercial | apljacob/travel-agent (CC BY-NC 4.0) |
| Abandonados | TravelXML (2016), tate11/traveling y vedici/travel (2018) |
| Duplican tu sistema | dipak24/travel-agency-crm, karamlk/travel-agency, Odoo, stripe/ai (usas Clip), tablas SQL nuevas de CRM/ERP (ya tienes `reservas`, `payments`, `invoices`, `leads`) |
| No aplican | Tourmind-Booking-Skills (API propia), liteapi (no la usas; tienes Hotelbeds, TBO, Ratehawk) |
| Script "setup-ota-skills.sh" del Modo IA de Google | URLs rotas y sobrescribía `CLAUDE.md` con uno genérico |

No hay MCP ni skill público para Hotelbeds, TravelgateX, Ratehawk o TBO.

---

## 8. Hallazgos importantes y pendientes

1. **Amadeus (urgente)**: `server/services/gds/amadeus.ts` usa OAuth tipo Self-Service (`AMADEUS_CLIENT_ID`/`SECRET`). Amadeus **cerró el portal Self-Service el 17-jul-2026**; si las credenciales son de ahí, la búsqueda de vuelos falla o cae a mock. Revisar logs de Railway; alternativa: Duffel.
2. **Perfiles de marca**: crear `brand-profile.md` y `voice.md` para Chroma y para Fénix antes de usar las skills de redes.
3. **CFDI**: `server/services/invoicing/` solo tiene tablas; `mcp-cfdi-mx` / `python-satcfdi` encajan para generar y sellar.
4. **Opcionales**: `meta-mcp-server` para publicar en Instagram/Facebook; WhatsApp Cloud API como alternativa a Twilio.
5. **Fusionar** el PR #2 (Railway hará deploy, pero la web no cambia).

---

## 9. Commits

| Commit | Contenido |
|---|---|
| `4eb27fa` | 8 skills de marketing |
| `cd182cc` | 16 skills de redes sociales |
| `2eb27c4` | 4 skills de datos |
