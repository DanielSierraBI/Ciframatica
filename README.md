# Ciframática

Página web de Ciframática: automatización de reportes, dashboards en Power BI y mejora de procesos para empresas en Ecuador.

Este repositorio es solo del negocio. El portafolio personal de Daniel Sierra está aparte, en [`portafolio-datos`](https://github.com/DanielSierraBI/portafolio-datos).

## Qué hay aquí

| Archivo | Para qué sirve |
|---|---|
| `index.html` | La página completa. Es el archivo que Netlify muestra |
| `img/` | Capturas de los dashboards y `og.png`, la imagen al compartir el enlace |
| `fonts/` | Tipografías de la marca (licencia OFL) |
| `favicon.svg` | Ícono de la pestaña |
| `netlify.toml` | Configuración de Netlify |
| `Ciframática marca y página web-project/` | Exportación del diseño (paleta, logotipo y maqueta). Es material de referencia, no la página |

## Publicar

Netlify conectado a este repositorio, rama `main`, sin comando de compilación. Cada cambio en `main` se publica solo.

## Secciones de la página

1. Portada: el mismo reporte hecho a mano y con Ciframática
2. Ejemplos: los 7 dashboards publicados, con datos sintéticos
3. Servicios: ordenar los datos, automatizar el trabajo, decidir a tiempo
4. Calculadora: personas × horas × costo, supone automatizar el 70% durante 52 semanas
5. Autodiagnóstico: 6 preguntas, resultado y envío por WhatsApp
6. Cómo trabajamos: conversación, Diagnóstico 360 e implementación
7. Preguntas frecuentes y contacto

El formulario y el autodiagnóstico no guardan datos: abren WhatsApp con el mensaje escrito.

## Marca

| Color | Código | Uso |
|---|---|---|
| Manglar | `#0E3B36` | Principal |
| Estero | `#2F8F83` | Gráficos e íconos |
| Azafrán | `#F2B33D` | Botones y la cifra clave |
| Bruma | `#EEF1EC` | Fondo |
| Tinta | `#18211F` | Texto |
| Granate | `#B3263B` | Solo alertas |

Títulos en Bricolage Grotesque, textos en IBM Plex Sans. El nombre lleva tilde en los textos y va sin tilde en direcciones y usuarios.

## Editar

- WhatsApp: línea `EDITA AQUÍ` del script en `index.html`, y los enlaces `wa.me`.
- Con la dirección definitiva: cambiar `og:url` y `og:image` en el `<head>`.
