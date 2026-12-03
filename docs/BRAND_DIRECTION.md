# Dirección de marca — wordmark tipográfico

## Decisión actual

Por ahora la marca se resuelve **sólo con tipografía**. Se descarta el monograma
geométrico inicial: agregaba un símbolo sin historia ni valor suficiente.

El wordmark se compone en HTML/CSS para poder ajustar peso, espaciado y
proporciones durante el diseño:

- `ADMINISTRACIÓN` en caja alta, pequeño y espaciado;
- `LEIDER` como nombre dominante;
- `DESDE 1990` como prueba de trayectoria, no como eslogan.

No se genera todavía un «logo final» separado del sitio. Cuando el tratamiento
tipográfico quede aprobado, se podrá exportar a SVG con el texto convertido a
curvas.

## Tipografía

- **Familia:** Montserrat Variable, autoalojada.
- **Marca:** 560 para `Administración`, 670 para `Leider`.
- **Títulos:** 550–700.
- **Texto:** comenzar con 400; probar legibilidad antes de cerrar.
- **Números/datos:** 600 con cifras tabulares cuando corresponda.

Montserrat aporta una conexión real con Buenos Aires sin recurrir a un símbolo
turístico. El archivo oficial se conserva en `public/fonts/` con su licencia
OFL 1.1.

## Paleta

| Rol | Color | Uso |
|---|---|---|
| Piedra | `#F2EEE6` | fondo principal y superficies cálidas |
| Tinta | `#17283A` | texto y estructura |
| Celeste mineral | `#8EC5D6` | acento principal, datos y estados |
| Terracota | `#B65C42` | llamadas puntuales y contraste cálido |
| Gris mineral | `#69757C` | texto secundario |
| Blanco | `#FFFFFF` | respiración y fondos alternos |

El celeste responde a la intuición de Ivan, pero deliberadamente apagado. Un
celeste saturado empujaría la marca hacia códigos institucionales o tecnológicos;
la piedra y la terracota la mantienen humana y porteña.

## Fotografía

### Recomendación

No usar una foto de stock genérica en la primera versión. Para una empresa que
vende confianza y conocimiento local, una torre anónima puede hacer que el sitio
parezca intercambiable.

Orden de preferencia:

1. seleccionar y mejorar una foto propia de Ivan;
2. producir una sesión corta de detalles reales: fachada, hall, planos, manos
   trabajando, oficina y documentación sin datos visibles;
3. lanzar con el visual abstracto del sistema y sumar fotografía después;
4. usar stock sólo si tiene licencia verificable y muestra un detalle
   arquitectónico no identificable, nunca como falsa imagen de portfolio.

El asset [`facade-placeholder.svg`](../public/images/facade-placeholder.svg) es un
recurso abstracto original para sostener el layout hasta decidir la fotografía.

## Personas

No hace falta abrir la v1 con retratos. Sí recomiendo que Carmen Leider y Lucía
Leider aparezcan por nombre y rol en el relato de trayectoria, si ellas están de
acuerdo. Una administración sin personas visibles pierde parte de la confianza
que el sitio intenta construir.

## Próxima validación visual

1. Ajustar proporción y espaciado del wordmark dentro de la portada completa.
2. Confirmar si el celeste mineral tiene suficiente personalidad.
3. Validar Montserrat para titulares y texto largo.
4. Probar una foto propia contra el placeholder abstracto.

