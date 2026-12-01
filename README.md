# campovivo.uy

Sitio de **Granjas CampoVivo**: más natural, alimento sano. Empresa familiar desde 1981.

Sitio estático (HTML + CSS, sin build) publicado con **GitHub Pages**. Costo de hosting: $0.

## Estructura

```
index.html          # la página (todas las secciones)
styles.css          # estilos
assets/img/         # logo, fotos y og.jpg (vista previa al compartir)
favicon.png, apple-touch-icon.png
```

## Editar y publicar

1. Editá `index.html` o `styles.css`.
2. `git commit` y `git push` a `main`.
3. GitHub Pages publica solo en ~1 minuto.

Para verlo local: `python3 -m http.server 8000` y abrir http://localhost:8000

## Dominio campovivo.uy

DNS (Cloudflare u otro proveedor), registros en modo "DNS only":

| Tipo  | Nombre | Valor |
|-------|--------|-------|
| A     | @      | 185.199.108.153 |
| A     | @      | 185.199.109.153 |
| A     | @      | 185.199.110.153 |
| A     | @      | 185.199.111.153 |
| AAAA  | @      | 2606:50c0:8000::153 |
| AAAA  | @      | 2606:50c0:8001::153 |
| AAAA  | @      | 2606:50c0:8002::153 |
| AAAA  | @      | 2606:50c0:8003::153 |
| CNAME | www    | diegomaye.github.io |

Después: Settings → Pages → Custom domain = `campovivo.uy` → Enforce HTTPS.

Contenido, logo (sello vectorial), colores y tipografías (Fraunces + Work Sans) tomados del manual de marca y del brochure CampoVivo – PedidosYa (final, dic 2026). Recetas de @campovivo.uy. Imágenes ilustrativas.
