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

## Dominio campovivo.uy y HTTPS

```
navegador ──HTTPS──> CloudFront (E3AT0RL8V6CVNJ, cert ACM) ──HTTP──> GitHub Pages (diegomaye.github.io)
```

- DNS: Route 53, zona `Z024591726D1PRVCFETTP`. `campovivo.uy` y `www` son alias A/AAAA a `dnplp6dxwi204.cloudfront.net`.
- Certificado: ACM (us-east-1) para `campovivo.uy` + `www.campovivo.uy`, validado por DNS. Se renueva solo; **no borrar** los CNAME `_xxxx.campovivo.uy` de validación.
- CloudFront reenvía el header Host, así que GitHub ve `campovivo.uy`. Caché por defecto: 5 minutos (política `campovivo-5min`). Para ver un cambio al instante: `aws cloudfront create-invalidation --distribution-id E3AT0RL8V6CVNJ --paths "/*"`.
- En GitHub Pages: el custom domain `campovivo.uy` tiene que **quedar configurado** y "Enforce HTTPS" **desactivado** (si se activa, GitHub redirige a https y CloudFront entra en un bucle).
- Correo: MX a `mail.workspace.code4business.com` (Stalwart), SPF `v=spf1 mx -all`, DMARC.
- Costo: dentro del free tier de CloudFront (1 TB y 10 M requests por mes). Zona Route 53: USD 0,50/mes.
