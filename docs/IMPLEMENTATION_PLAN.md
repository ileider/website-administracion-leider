# Plan de implementación

El sitio se construye en decisiones cortas y verificables. No se fija calendario
hasta conocer disponibilidad de contenido, identidad y aprobaciones.

## Fase 0 — Definición

### Entregables

- Brief aprobado.
- Audiencia y propuesta de valor confirmadas.
- Inventario de contenido completo.
- Datos legales y de contacto verificados.
- Decisión sobre identidad existente o logotipo mínimo.

### Salida

No quedan promesas operativas sin validar.

## Fase 1 — Contenido y wireframe

### Trabajo

- Redactar copy completo de v1.
- Ordenar la página por prioridad.
- Definir CTA principal y acceso para clientes actuales.
- Resolver formulario y estados.
- Construir wireframe responsive en HTML/CSS, sin decoración final.

### Validación

- La propuesta se entiende sin imágenes.
- Cada sección responde una pregunta distinta.
- Contacto y urgencias no se confunden.
- El formulario pide sólo datos necesarios.

## Fase 2 — Dirección visual

### Trabajo

- Logotipo/wordmark provisional o definitivo.
- Prueba Montserrat y alternativa para texto.
- Paleta y tokens.
- Grilla, espaciado, botones, campos y estados.
- Tratamiento de fotografía o sistema tipográfico sin fotos.
- Una pantalla desktop y una mobile representativas.

### Validación

- Se siente Buenos Aires contemporánea sin símbolos literales.
- La trayectoria se percibe sólida, no antigua.
- No parece una desarrolladora de lujo ni un SaaS.
- Contraste y jerarquía cumplen accesibilidad.

## Fase 3 — Construcción

### Trabajo

- Componentizar portada y legal en Astro.
- Integrar fuentes autoalojadas y assets optimizados.
- Implementar formulario y anti-spam.
- Crear metadata, social cards, sitemap y datos estructurados.
- Mantener `noindex` en entornos no aprobados.

### Restricciones

- Sin framework UI.
- Sin CMS, analytics o JavaScript de cliente salvo justificación.
- Sin dependencias nuevas innecesarias.
- Sin datos sensibles ni credenciales en el repositorio.

## Fase 4 — QA

### Contenido

- Nombres, cifras, matrícula y canales verificados.
- Ortografía, tono y CTAs aprobados.
- Ningún placeholder visible.

### Técnica

- `npm run check`.
- `npm run build`.
- Navegación por teclado y lector semántico.
- Contraste y `prefers-reduced-motion`.
- Responsive sin overflow.
- Formulario probado en éxito, error y spam.
- Links, teléfono, email y dirección verificados.
- Lighthouse/Core Web Vitals como diagnóstico, no sólo como número.
- Headers de seguridad y caché revisados en hosting real.

## Fase 5 — Lanzamiento

### Secuencia

1. Conectar dominio y TLS.
2. Verificar recepción del formulario.
3. Revisar canonical, robots y sitemap en producción.
4. Quitar `noindex` sólo con aprobación final.
5. Enviar sitemap y revisar indexación.
6. Confirmar que el responsable recibe consultas.
7. Registrar baseline de rendimiento y errores.

## Fase 6 — Aprendizaje

Después de suficiente uso real:

- revisar calidad de consultas;
- detectar preguntas repetidas;
- decidir páginas de servicio;
- producir casos/portfolio autorizados;
- planificar fotografías del equipo;
- definir si existe capacidad editorial para SEO continuo;
- agregar analytics sólo si hay decisiones concretas que tomar con esos datos.

## Dependencias y responsables a definir

| Decisión | Responsable | Estado |
|---|---|---|
| Brief y posicionamiento | Ivan / Administración Leider | pendiente |
| Historia, servicios y proceso | Carmen / Lucía Leider | pendiente de corrección |
| Datos legales y matrícula | Administración Leider | pendiente |
| Identidad visual | Ivan / Carmen / Lucía | concepto 01 preparado |
| Copy final | a definir | pendiente |
| Formulario y privacidad | a definir | pendiente |
| Dominio y hosting | Ivan / John | pendiente |
| Implementación y QA | John | preparado |

