# Filtrados · Modelos de landing

Cuatro propuestas de landing page para Filtrados, en HTML estático (sin build).

| Carpeta | Modelo |
|---|---|
| `modelo-1-oferta-directa/` | Oferta directa para pauta |
| `modelo-2-comunidad/` | Comunidad: Metas VIP, votaciones, referidos |
| `modelo-3-catalogo-comparador/` | Catálogo filtrable y comparador de planes |
| `modelo-4-unificado/` | Une los tres anteriores |

`index.html` en la raíz enlaza los cuatro.

## Notas
- Los CTA conservan UTM, gclid, fbclid, ttclid y el código de invitación en el enlace a filtrados.org.
- Cada clic en un CTA envía `cta_click` al `dataLayer` (GTM) con `cta_position` y `landing`.
- Descripciones de canales, "Canal de ejemplo", porcentajes de Metas y propuestas de votación son contenido de relleno.
- El logo es una aproximación en SVG del isotipo; reemplazar por el archivo oficial.
