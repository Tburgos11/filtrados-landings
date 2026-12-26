# Filtrados · Modelos de landing

Cinco propuestas de landing page para Filtrados, en HTML estático (sin build).

| Carpeta | Modelo |
|---|---|
| `modelo-1-oferta-directa/` | Oferta directa para pauta |
| `modelo-2-comunidad/` | Comunidad: Metas VIP, votaciones, referidos |
| `modelo-3-catalogo-comparador/` | Catálogo filtrable y comparador de planes |
| `modelo-4-unificado/` | Une los tres anteriores |
| `activa/` → `canales/` → `registro/` | Embudo en 3 páginas (las rutas viejas `embudo/paso-N/` redirigen) |
| `modelo-5-captacion-formulario/` | Atención → interés → formulario de registro |

La raíz redirige a `/activa/` (conservando UTM). `borradores/` es la portada con todos los modelos.

## Notas
- Los CTA conservan UTM, gclid, fbclid, ttclid y el código de invitación en el enlace a filtrados.org.
- Cada clic en un CTA envía `cta_click` al `dataLayer` (GTM) con `cta_position` y `landing`.
- Descripciones de canales, "Canal de ejemplo", porcentajes de Metas y propuestas de votación son contenido de relleno.
- Logo: isotipo oficial en `assets/marca/isotipo.png` (96 px; pedir versión SVG o más grande a Filtrados).
- Modelo 5: el formulario envía `lead_form_start` y `lead_form_submit` a GTM. Para guardar los datos, poner la URL receptora en `FORM_ENDPOINT` dentro del script.
- Embudo: los UTM pasan de un paso al siguiente; eventos `embudo_paso`, `lead_form_start`, `lead_form_submit`. El paso 3 lleva al registro oficial con Google (filtrados.org/registro) con los UTM; ahí se crea el usuario.
