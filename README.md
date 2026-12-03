# Website de Administración Leider

Sitio público de Administración Leider. El proyecto parte de una base estática,
rápida y accesible construida con Astro.

## Estado

Scaffold técnico inicial. La portada es deliberadamente mínima y permanece con
`noindex` hasta aprobar identidad, contenidos, contacto, dominio y despliegue.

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

## Pendiente antes de publicar

Ver el [brief v1](docs/BRIEF.md) y las [decisiones de base](docs/FOUNDATION.md).

## Repositorio

https://github.com/ileider/website-administracion-leider
