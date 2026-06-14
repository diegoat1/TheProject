# TheProject

Sitio web publicado con **GitHub Pages** mediante **GitHub Actions**.

## Cómo funciona

- El contenido del sitio vive en la carpeta [`site/`](./site).
- El workflow [`.github/workflows/deploy-pages.yml`](./.github/workflows/deploy-pages.yml)
  despliega ese contenido a GitHub Pages en cada push a `main`.

## Activación

El workflow usa `actions/configure-pages` con `enablement: true`, por lo que
intenta habilitar Pages automáticamente la primera vez que corre. Si tu cuenta
requiere activación manual, andá a **Settings → Pages → Source** y seleccioná
**GitHub Actions**.

Una vez desplegado, el sitio queda disponible en:

```
https://diegoat1.github.io/TheProject/
```

## Desarrollo local

Es un sitio estático: abrí `site/index.html` en el navegador o servilo con
cualquier servidor estático (por ejemplo `python3 -m http.server` dentro de `site/`).
