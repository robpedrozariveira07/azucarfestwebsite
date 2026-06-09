# AzúcarFest 2026 — Sitio Web Oficial

Festival de Timba & Casino · Ciudad de México · 31 Jul – 2 Ago 2026

## Estructura de archivos

```
azucarfest-website/
├── index.html          ← Sitio completo (una sola página)
├── banner.mp4          ← Video de fondo del hero (NO subir a GitHub, ver abajo)
├── elpapi.png
├── yoannis-anita.png
├── adonis-royma.png
├── zaine.png
├── anaylen.png
├── yunier.png
└── ivan.png
```

## Cómo publicar en Netlify

1. Conecta este repositorio en [app.netlify.com](https://app.netlify.com)
2. Build command: (dejar vacío)
3. Publish directory: `.`
4. Deploy ✅

## Video de fondo (banner.mp4)

El video pesa 83MB — GitHub no acepta archivos mayores a 100MB sin Git LFS.

**Opción recomendada:** Sube el video a YouTube como "No listado" y activa la Opción B dentro del `index.html` (las instrucciones están en el comentario `<!-- OPCIÓN B -->`).

**Si quieres subir el video a GitHub igual**, usa Git LFS:
```bash
git lfs install
git lfs track "*.mp4"
git add .gitattributes
git add banner.mp4
```

## Contacto

- Email: info@azucardancestudio.com
- WhatsApp: 55 5909 8750
- Instagram: [@azucarfestmx](https://instagram.com/azucarfestmx)
