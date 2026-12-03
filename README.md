# Website de Administración Leider

Sitio público de Administración Leider. El proyecto parte de una base estática,
rápida y accesible construida con Astro.

## Estado

Base técnica y primera dirección de marca. La portada muestra un wordmark
tipográfico, la paleta propuesta, el inicio en 1990 y un visual arquitectónico abstracto. Permanece
con `noindex` hasta aprobar identidad, contenidos, contacto, dominio y despliegue.

## Stack

- Astro 7.4.14, fijado a la versión que corrige los advisories publicados el 2/12/2026.
- TypeScript 6 en modo estricto.
- CSS nativo, sin framework de componentes ni JavaScript en cliente.
- Salida estática en `dist/`.

## Desarrollo

```sh
npm install
npm run dev
```

## Validación

```sh
npm run check
npm run build
```

## Estructura

```text
src/
├── layouts/       # Documento base y metadatos
├── pages/         # Rutas del sitio
└── styles/        # Estilos globales y tokens visuales
public/            # Assets públicos
docs/              # Decisiones y próximos pasos
```

## Documentación

- [Brief integral](docs/BRIEF.md)
- [Benchmark](docs/BENCHMARK.md)
- [Plan de contenido](docs/CONTENT_PLAN.md)
- [Cuestionario de contenido](docs/CONTENT_QUESTIONNAIRE.md)
- [Dirección de marca](docs/BRAND_DIRECTION.md)
- [Tres direcciones gráficas](docs/VISUAL_DIRECTIONS.md)
- [Plan de implementación](docs/IMPLEMENTATION_PLAN.md)
- [Decisiones de base](docs/FOUNDATION.md)

## Repositorio

https://github.com/ileider/website-administracion-leider
