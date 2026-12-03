# Administración Leider website

Public, content-first website for Administración Leider. The project language is
Spanish. Keep the site static-first, accessible, fast, and easy for a small team
to maintain. Do not add a UI framework, CMS, runtime adapter, analytics, or
third-party scripts without a concrete requirement and an explicit review of
their privacy and operational cost.

## Development

When starting the dev server, use background mode:

```
astro dev --background
```

Before committing, run:

```sh
npm run check
npm run build
```

Manage the background server with `astro dev stop`, `astro dev status`, and `astro dev logs`.

## Documentation

Full documentation: https://docs.astro.build

Consult these guides before working on related tasks:

- [Adding pages, dynamic routes, or middleware](https://docs.astro.build/en/guides/routing/)
- [Working with Astro components](https://docs.astro.build/en/basics/astro-components/)
- [Using React, Vue, Svelte, or other framework components](https://docs.astro.build/en/guides/framework-components/)
- [Adding or managing content](https://docs.astro.build/en/guides/content-collections/)
- [Adding styles or using Tailwind](https://docs.astro.build/en/guides/styling/)
- [Supporting multiple languages](https://docs.astro.build/en/guides/internationalization/)
