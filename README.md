# Web_cristalesVentana

Landing page de **Cristalería López Gijón** (variante formal, paleta A), elegida por el cliente entre las 4 propuestas.

## Stack
- HTML + CSS + JavaScript, sin frameworks
- CSS organizado con atomic design: `css/atoms`, `css/molecules`, `css/organisms`
- Rutas relativas: funciona igual en GitHub Pages que en el dominio del cliente

## Marca
- Logotipos en vector en `assets/img/marca/` (`logo.svg`, `logo-blanco.svg`, `favicon.svg`), extraídos del PDF oficial
- Colores del logo: rojo `#FF0000` y gris `#2B2A29`
- Color principal de la web: rojo corporativo `#FF0000`, definido en `css/atoms/tokens.css` como `--c-primary`

## Previsualización
GitHub Pages desde la rama `main`:
https://gabrielfernandezmelendez.github.io/Web_cristalesVentana/

## Publicación en el dominio (FTP)
Se suben **solo** estos archivos y carpetas a la carpeta pública del hosting (`public_html`, `httpdocs` o `www`, según el proveedor):

```
index.html
css/
js/
assets/
```

No hace falta subir `.git/`, `.gitignore` ni `README.md`.
