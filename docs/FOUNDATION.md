# Base del website

## Decisión técnica

Astro encaja bien porque el primer alcance es un sitio institucional basado en
contenido: genera HTML estático, envía cero JavaScript de cliente por defecto y
permite sumar componentes interactivos sólo donde hagan falta.

La dependencia queda fijada en Astro 7.4.14. Esta versión corrige los advisories
de seguridad publicados el 2 de diciembre de 2026. No se agregaron framework UI,
CMS, analytics, formularios ni adaptador de servidor.

## Decisiones pendientes

Antes de quitar `noindex` y publicar hay que definir:

1. Identidad visual y activos de marca definitivos.
2. Arquitectura de información y páginas necesarias.
3. Textos aprobados, servicios y área de cobertura.
4. Canales de contacto públicos y responsable de responderlos.
5. Dominio canónico y plataforma de despliegue.
6. Aviso de privacidad, cookies y datos legales si se incorporan formularios.
7. Necesidad real de CMS, analytics o integraciones.

## Principios

- Español rioplatense claro y profesional.
- Accesibilidad y rendimiento como requisitos de base.
- Sin datos personales, secretos ni dependencias innecesarias en el repositorio.
- Static-first; cualquier runtime debe justificarse con una necesidad concreta.
