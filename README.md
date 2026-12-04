# Hackea tu propia tienda con OWASP Juice Shop

[![Portada del taller](docs/portada.png)](presentacion-juiceshop.pdf)

[![Licencia: MIT](https://img.shields.io/badge/Licencia-MIT-green.svg)](LICENSE)

Taller introductorio de pentesting web en un laboratorio local con Docker: de la instalación a tus primeros tres retos. Material de **HackPoint**.

> ⚠️ **Uso exclusivamente educativo.** Juice Shop es vulnerable a propósito: no lo expongas a internet ni a tu red local. Practica solo contra sistemas propios o con autorización por escrito.

## Contenido

| Archivo | Descripción |
|---|---|
| [Presentación (PDF)](presentacion-juiceshop.pdf) | Diapositivas del taller |
| [Presentación con notas (PDF)](presentacion-juiceshop-con-notas.pdf) | Diapositivas con las notas del ponente |
| [Tutorial paso a paso](tutorial-juiceshop.md) | Instalación, retos, mitigaciones y solución de problemas |
| [docker-compose.yml](docker-compose.yml) | Laboratorio listo para levantar |
| [presentacion-juiceshop.md](presentacion-juiceshop.md) | Fuente de las diapositivas ([Marp](https://marp.app)) |

## Inicio rápido

Necesitas Docker Engine 28 o superior (o una versión reciente de Docker Desktop).

```bash
git clone https://github.com/danianmercado/hackpoint-presentacion-juiceshop.git
cd hackpoint-presentacion-juiceshop
docker compose up -d
docker compose ps    # espera el estado "healthy"
```

Abre <http://127.0.0.1:3000>. Al terminar:

```bash
docker compose down
```

## Qué vas a aprender

| Reto | Dificultad | Concepto |
|---|---|---|
| Encontrar el Score Board | ★ | Ocultar no es proteger |
| XSS en el buscador | ★ | DOM XSS |
| Login como administrador | ★★ | Inyección SQL |

De cada fallo se explica también cómo corregirlo. El tutorial incluye las soluciones plegadas: intenta cada reto antes de abrirlas.

## Generar las diapositivas

Con Node.js 18 o superior:

```bash
npx @marp-team/marp-cli@latest presentacion-juiceshop.md --html --pdf --allow-local-files
npx @marp-team/marp-cli@latest presentacion-juiceshop.md --html --pdf --pdf-notes -o presentacion-juiceshop-con-notas.pdf
```

## Versión probada

OWASP Juice Shop **v20.5.0**. En otras versiones pueden cambiar los retos, las rutas y el comportamiento.

## Autor

**Msc. Danilo Anatoli Mercado Oudalova** · HackPoint

## Licencia

© 2026 Danilo Anatoli Mercado Oudalova. Este material se distribuye bajo la [licencia MIT](LICENSE): puedes usarlo, modificarlo y distribuirlo, también con fines comerciales, siempre que conserves el aviso de copyright y el texto de la licencia.

## Créditos

[OWASP Juice Shop](https://owasp.org/www-project-juice-shop/) es un proyecto de la fundación OWASP. Este material es independiente y no está afiliado ni respaldado por OWASP.
