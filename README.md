# Valhalla Landing Page

Pagina web de una empresa ficticia llamada **Valhalla**, una startup de Medellin que audita la calidad y seguridad del software para empresas en Latinoamerica.

## Autor

**Daniel Andres Orrego Palacio**
Clan Ritchie — Cohorte 8

## Enlaces

- Repositorio: https://github.com/dnloropo/Valhalla-Landing-Prueba-Tecnica-daniel-orrego
- Sitio publicado: https://dnloropo.github.io/Valhalla-Landing-Prueba-Tecnica-daniel-orrego

## Que es esto

Una landing page (pagina de aterrizaje) creada como prueba tecnica. Es una sola pagina con varias secciones que presenta los servicios, precios y testimonios de la empresa.

## Secciones de la pagina

| Seccion | Que hace |
|---------|----------|
| Header | Barra de navegacion fija arriba con menu hamburguesa en celular |
| Hero | Titulo principal con formulario de suscripcion |
| Nosotros | Descripcion de la empresa con imagen |
| Servicios | Tres tarjetas: Publicacion, Analitica, Acompanamiento |
| Preguntas | Acordeon con preguntas frecuentes + formulario de newsletter |
| Testimonios | Carrusel horizontal con opiniones de clientes |
| Precios | Tres planes: Basico ($40), Pro ($70), Empresa ($110) |
| Footer | Copyright y enlaces rapidos |

## Capturas de pantalla

### Movil (375px)

![Vista movil](capturas/movil.png)

### Escritorio (1440px)

![Vista escritorio](capturas/escritorio.png)

### Validador W3C

![Validacion W3C](capturas/w3c.png)

## Que se uso

- **HTML5** con etiquetas semanticas (header, main, section, footer, article, nav)
- **CSS puro** para todo el diseno (sin JavaScript)
- **Bootstrap 5.3** solo para la seccion de precios (se carga desde CDN)
- **Google Fonts** con la fuente Inter
- **Iconos SVG** de Lucide, puestos directo en el HTML
- Menu movil hecho con `<details>` y `<summary>` (no necesita JavaScript)
- Carrusel de testimonios hecho con CSS scroll-snap (tampoco necesita JavaScript)

## Estructura de archivos

```
valhalla-landing/
├── index.html          ← la pagina principal
├── css/
│   └── styles.css      ← todos los estilos
├── assets/
│   └── img/
│       ├── about.jpg       ← imagen seccion Nosotros
│       ├── avatar-1.jpg    ← foto testimonio 1
│       ├── avatar-2.jpg    ← foto testimonio 2
│       └── avatar-3.jpg    ← foto testimonio 3
├── capturas/               ← capturas de pantalla
└── README.md           ← este archivo
```

## Responsive

La pagina se adapta a tres tamanos:
- **Celular** (menos de 768px): todo en una columna, menu hamburguesa
- **Tablet** (768px en adelante): dos columnas en varias secciones
- **Escritorio** (1024px en adelante): menu desplegado, carrusel con 3 tarjetas visibles

## Paleta de colores

| Color | Codigo | Donde se usa |
|-------|--------|-------------|
| Fondo oscuro | `#0D121C` | Fondo general de la pagina |
| Superficie | `#1C2333` | Tarjetas y menu movil |
| Acento verde | `#D6F98A` | Botones, links, iconos, badges |
| Texto blanco | `#FFFFFF` | Texto principal |
| Texto gris | `#8A93A6` | Texto secundario y placeholders |

## Tres decisiones tecnicas

1. **Menu movil sin JavaScript**: Use la etiqueta `<details>` con `<summary>` del HTML para hacer el menu hamburguesa. Se abre y cierra solo con CSS, sin necesidad de escribir ni una linea de JavaScript. Funciona en todos los navegadores modernos.

2. **Carrusel de testimonios con CSS puro**: En vez de usar una libreria como Swiper o Slick, hice el carrusel con `scroll-snap` de CSS. Las tarjetas se deslizan con el dedo en celular y los puntos indicadores funcionan con anclas (`#t1`, `#t2`, `#t3`). Cero JavaScript.

3. **Bootstrap solo donde hacia falta**: En vez de meter Bootstrap en toda la pagina, lo use unicamente para la seccion de precios. Asi las clases de Bootstrap no chocan con mis estilos propios y la pagina carga mas rapido porque el CSS propio es mucho mas liviano.

## Plus realizados

- **Plus A — Seccion de precios con Bootstrap 5.3**: Agregue una seccion de precios con tres planes usando la grilla y los componentes de Bootstrap 5.3 (solo CSS, sin JavaScript de Bootstrap). Se uso `data-bs-theme="dark"` para que Bootstrap respetara el tema oscuro del sitio, y se sobreescribieron las variables de Bootstrap para que los colores coincidieran con la paleta propia.

## Uso de IA

Se uso inteligencia artificial (Claude) en la ultima media hora de clase para corregir detalles y ajustar textos.

## Retos encontrados

- **Los commits no se subian**: Al principio tuve problemas para subir los commits al repositorio remoto. Lo resolvi revisando la configuracion del remoto y volviendo a hacer push.
