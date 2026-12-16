# Filtrados · Modelos de landing

Cinco propuestas de landing page para Filtrados, en HTML estático (sin build).

| Carpeta | Modelo |
|---|---|
| `modelo-1-oferta-directa/` | Oferta directa para pauta |
| `modelo-2-comunidad/` | Comunidad: Metas VIP, votaciones, referidos |
| `modelo-3-catalogo-comparador/` | Catálogo filtrable y comparador de planes |
| `modelo-4-unificado/` | Une los tres anteriores |
| `modelo-5-captacion-formulario/` | Atención → interés → formulario de registro |

`index.html` en la raíz enlaza los cinco.

## Notas
- Los CTA conservan UTM, gclid, fbclid, ttclid y el código de invitación en el enlace a filtrados.org.
- Cada clic en un CTA envía `cta_click` al `dataLayer` (GTM) con `cta_position` y `landing`.
- Descripciones de canales, "Canal de ejemplo", porcentajes de Metas y propuestas de votación son contenido de relleno.
- El logo es una aproximación en SVG del isotipo; reemplazar por el archivo oficial.
- Modelo 5: el formulario envía `lead_form_start` y `lead_form_submit` a GTM. Para guardar los datos, poner la URL receptora en `FORM_ENDPOINT` dentro del script.
