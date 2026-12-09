# Valhalla Landing

Landing page para **Valhalla**, startup de Medellín que audita la calidad y seguridad del software de pymes en Latinoamérica.

## Tecnologías

- HTML
- CSS 
- Bootstrap 5.3 CSS 
- Google Fonts: Inter (400, 500, 600, 700)
- Cero JavaScript

## Estructura

```
valhalla-landing/
├── index.html
├── css/
│   └── styles.css
├── assets/
│   ├── img/
│   │   ├── about.jpg
│   │   ├── avatar-1.jpg
│   │   ├── avatar-2.jpg
│   │   └── avatar-3.jpg
│   └── icons/
├── README.md
└── PROMPTS.md
```

## Secciones

| Sección       | Ancla           | Descripción                                   |
|---------------|-----------------|-----------------------------------------------|
| Header        | `#home`         | Navegación fija con menú móvil CSS-only       |
| Hero          | `#home`         | Título, descripción y formulario de email     |
| Nosotros      | `#about`        | Texto + imagen de persona programando         |
| Servicios     | `#services`     | Tres servicios con íconos SVG inline          |
| FAQ           | `#faq`          | Acordeón CSS-only + formulario newsletter     |
| Testimonios   | `#testimonials` | Carrusel CSS scroll-snap con 3 indicadores    |
| Precios       | `#pricing`      | Tres planes con Bootstrap 5.3 (Plus A)        |
| Footer        | —               | Copyright y enlaces                           |

## Design Tokens

| Variable            | Valor     | Uso                        |
|---------------------|-----------|----------------------------|
| `--color-bg`        | `#0D121C` | Fondo principal            |
| `--color-surface`   | `#1C2333` | Tarjetas y superficies     |
| `--color-footer`    | `#1E293B` | Fondo del footer           |
| `--color-accent`    | `#D6F98A` | Color de acento (lima)     |
| `--color-text`      | `#FFFFFF` | Texto principal            |
| `--color-muted`     | `#8A93A6` | Texto secundario           |
| `--color-on-accent` | `#0D121C` | Texto sobre acento         |
| `--color-error`     | `#FF6B6B` | Estados de error           |
| `--radius-pill`     | `999px`   | Botones e inputs           |
| `--radius-card`     | `24px`    | Tarjetas e imagen about    |

## Responsive

- Mobile-first: base desde 320px
- Tablet: `@media (min-width: 768px)`
- Desktop: `@media (min-width: 1024px)`

## Cómo verlo

1. Clonar el repositorio
2. Abrir `index.html` en el navegador

O visitar la versión publicada en GitHub Pages.

## Autor

Daniel Andrés Orrego Palacio
