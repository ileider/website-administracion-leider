# Brief integral del website — v1

**Estado:** propuesta de trabajo para validar

**Fecha:** 3 de diciembre de 2026

**Alcance recomendado:** una portada institucional de alta calidad, una página de
privacidad y el flujo de contacto. La arquitectura queda preparada para crecer
sin obligar a producir ahora contenido insuficiente.

## 1. Decisión

El sitio no debería presentarse como otra administración que promete
«transparencia, confianza y atención personalizada». Esas expresiones aparecen
en casi todo el mercado y, sin evidencia, no diferencian.

La v1 debe posicionar a Administración Leider como una administración porteña
con **más de 35 años de experiencia, criterio profesional y una forma de trabajo
visible**. Inició su actividad en 1990. El sitio tiene que hacer tres cosas
rápido:

1. demostrar trayectoria;
2. explicar qué se gestiona y cómo;
3. convertir una visita en una conversación concreta sobre un edificio.

## 2. Objetivos

### Objetivo principal

Generar consultas calificadas de consorcios que evalúan una nueva
administración.

### Objetivos secundarios

- Dar legitimidad y contexto a quien llega por recomendación.
- Explicar el alcance del servicio antes de la primera conversación.
- Facilitar los datos de contacto a propietarios y clientes actuales.
- Construir una base técnica y editorial para SEO, portfolio y contenido futuro.

### No es objetivo de la v1

- Reemplazar el portal operativo de propietarios.
- Publicar información sensible de consorcios.
- Cubrir todos los casos de soporte o emergencia.
- Competir por volumen de contenido desde el primer lanzamiento.

## 3. Audiencias

### Primaria: consejo o propietarios que evalúan un cambio

Necesitan comprobar experiencia, entender el servicio, reducir el riesgo del
traspaso y saber quién se hará responsable.

### Secundaria: propietario o residente de un edificio administrado

Busca contacto, horarios, canal de emergencias o acceso a sistemas existentes.
No conviene mezclar este recorrido con la captación: debe existir un acceso
directo y claramente rotulado.

### Terciaria: proveedor o profesional

Busca datos institucionales y de contacto. No requiere una experiencia propia
en v1.

## 4. Propuesta de posicionamiento

### Territorio

**Experiencia que se puede ver en la forma de trabajar.**

### Pilares

1. **Trayectoria:** desde 1990 resolviendo la complejidad cotidiana de los
   consorcios.
2. **Criterio:** priorizar, recomendar y documentar, no sólo reaccionar.
3. **Claridad:** explicar qué se hizo, qué falta y qué decisión necesita el
   consejo.
4. **Presencia:** una administración identificable y accesible, no una plataforma
   anónima.

Los pilares 2 a 4 son una **hipótesis editorial** surgida del benchmark. Deben
validarse contra la operación real antes de publicarlos como promesas.

## 5. Arquitectura recomendada

### V1

```text
/
├─ Hero y propuesta de valor
├─ Prueba de trayectoria
├─ Servicios
├─ Cómo trabajamos
├─ Quiénes somos / historia breve
├─ Contacto
└─ Footer institucional

/privacidad
/gracias                 # sólo si el formulario necesita confirmación separada
```

Una sola página principal permite lanzar con una narrativa completa y evita
crear páginas de servicios vacías. La navegación usa anclas: `Servicios`, `Cómo
trabajamos`, `Nosotros`, `Contacto`.

### Evolución posterior

```text
/servicios/
/servicios/<servicio>/
/como-trabajamos/
/nosotros/
/portfolio/ o /consorcios/
/recursos/ o /notas/
/preguntas-frecuentes/
```

No conviene crear un blog hasta existir responsable, calendario y capacidad de
mantenerlo. Un blog desactualizado debilita más de lo que ayuda.

## 6. Jerarquía de la portada

### 1. Encabezado

- Marca.
- Navegación corta.
- Acceso secundario para clientes actuales, si existe un destino real.
- CTA principal: `Hablemos de tu consorcio` o `Solicitar una propuesta`.

### 2. Hero

Debe combinar categoría, beneficio y trayectoria sin sonar genérico.

**Dirección recomendada:**

> Administramos edificios con experiencia, criterio y cuentas claras.

**Apoyo:**

> Desde 1990 acompañamos consorcios en Buenos Aires: desde la gestión
> cotidiana hasta las decisiones que cuidan el edificio a largo plazo.

El texto es una base de trabajo, no copy aprobado.

### 3. Prueba inmediata

Una franja de 3 o 4 datos verificables. Ejemplos posibles:

- `Desde 1990` o `Más de 35 años de trayectoria`;
- `X consorcios administrados`;
- `X unidades funcionales`;
- `matrícula RPA N.º X`;
- `guardia / horario`, sólo si existe y puede prometerse.

No publicar números aproximados ni distintivos no verificables.

### 4. Servicios

Mostrar resultados y responsabilidades, no una lista burocrática. Se propone
agrupar la oferta en seis áreas, sujetas a validación:

1. administración contable y expensas;
2. mantenimiento, reparaciones y obras;
3. personal, cargas y proveedores;
4. asambleas, documentación y cumplimiento;
5. cobranzas y seguimiento de mora;
6. atención cotidiana y emergencias.

### 5. Cómo trabajamos

Un proceso corto hace tangible el servicio. Estructura propuesta:

1. **Escuchamos y relevamos.** Situación, documentación y prioridades.
2. **Ordenamos y priorizamos.** Riesgo, urgencia, costo e impacto.
3. **Proponemos.** Opciones y recomendación para decidir.
4. **Ejecutamos y seguimos.** Responsables, plazos y estado.
5. **Rendimos y anticipamos.** Cierre, efecto financiero y próximo paso.

Debe ajustarse al proceso real; no conviene prometer metodología que el equipo no
use.

### 6. Trayectoria / nosotros

Un relato breve: origen en 1990, continuidad, qué aprendió la administración en
más de 35 años y quién responde hoy. Carmen Leider y Lucía Leider son las
referencias humanas disponibles. No es obligatorio incluir retratos en v1, pero
sí recomiendo nombrarlas con sus roles una vez confirmados: una marca de
servicios profesionales gana confianza cuando queda claro quién responde.

### 7. Contacto

- CTA orientado a una conversación, no «Enviar».
- Formulario breve y datos directos.
- Separar consultas comerciales de urgencias/clientes si los canales difieren.
- Explicar quién responde y en qué plazo sólo si puede cumplirse.

### 8. Footer

- Razón social o nombre profesional.
- Matrícula si corresponde.
- Dirección, teléfono y email.
- Horarios.
- Privacidad.
- Acceso de clientes, si existe.

## 7. Dirección visual

### Idea

**Buenos Aires contemporánea, no postal.** Evitar tango, fileteado, Obelisco,
cúpulas, mapas literales y fotografías de stock de torres. La ciudad puede
aparecer a través de proporciones, materiales y detalles: piedra clara, hierro
oscuro, medianeras, grillas de fachada, planos y numeración de edificios.

### Sistema recomendado

- **Base:** hueso/piedra cálida, tinta azul muy oscuro y gris mineral.
- **Acento principal:** celeste mineral, inspirado en luz y cielo pero con menor
  saturación que el celeste institucional argentino.
- **Acento cálido:** terracota u óxido en dosis pequeñas para evitar una marca
  enteramente fría.
- Mucho espacio, grilla editorial y líneas finas como recurso estructural.
- Fotografía arquitectónica documental cuando exista material propio; mientras
  tanto, tipografía, números y composiciones abstractas deben sostener el sitio.
- Movimiento mínimo y funcional; nada de parallax decorativo.

La dirección propuesta parte de `#F2EEE6` (piedra), `#17283A` (tinta),
`#8EC5D6` (celeste mineral) y `#B65C42` (terracota). El celeste distingue y
refresca; la base cálida evita que el sitio parezca una aseguradora o un SaaS.

### Tipografía

**Recomendación: probar Montserrat, pero usarla con intención.** Fue creada por
Julieta Ulanovsky a partir de la tipografía urbana del barrio porteño de
Montserrat. Esa conexión aporta una capa local auténtica sin ilustrar Buenos Aires
de forma literal.

- Montserrat Variable, autoalojada, para marca, títulos y navegación.
- Para texto largo, validar Montserrat Regular contra una sans más neutra. Si la
  lectura queda demasiado geométrica, usar una segunda familia sólo para cuerpo.
- Evitar Playfair/Cormorant como atajo de «lujo»: el benchmark local ya los usa
  mucho y empujan la marca hacia una estética inmobiliaria genérica.
- No cargar fuentes desde Google en producción; autoalojarlas para rendimiento,
  privacidad y estabilidad.

### Identidad

No existe una identidad previa que debamos conservar. La dirección actual usa
sólo un wordmark tipográfico en Montserrat; se descartó el monograma geométrico
inicial. Ver [`BRAND_DIRECTION.md`](BRAND_DIRECTION.md). Cuando la composición
quede aprobada se puede convertir a curvas y exportar como SVG final.

## 8. Estrategia de contenido

### Principios

- Empezar por la preocupación del consejo, no por una autobiografía.
- Reemplazar adjetivos por mecanismos y evidencia.
- Nombrar responsables, canales y procesos cuando sean reales.
- Escribir en español rioplatense profesional, directo y sin tecnicismos
  innecesarios.
- Usar `vos` con moderación en llamadas a la acción; el cuerpo puede mantener un
  tono institucional cercano.
- No prometer «24/7», tiempos de respuesta, ahorro o transparencia total sin una
  definición operativa.

### Mensajes que necesitan evidencia

| Mensaje | Evidencia deseable |
|---|---|
| Desde 1990 | historia breve y continuidad de la administración |
| Experiencia | cantidad/tipo de consorcios, casos o hitos |
| Claridad | ejemplo de reporte, portal o forma de rendición |
| Presencia | equipo, responsable por edificio, visitas o canales |
| Criterio preventivo | proceso real de inspección/priorización |
| Cumplimiento | matrícula vigente, asociaciones o credenciales |

Ver [`CONTENT_PLAN.md`](CONTENT_PLAN.md) para el inventario y los borradores.

## 9. Funcionalidad v1

### Necesaria

- Navegación por anclas con estado de foco correcto.
- Enlaces de teléfono, email y dirección.
- Formulario accesible con validación y protección anti-spam.
- Mensaje claro de éxito/error y alternativa por email.
- Aviso de privacidad asociado al formulario.
- Metadata social, favicon, `sitemap.xml`, canonical y robots.
- Rendimiento alto y cero JavaScript de cliente salvo necesidad demostrable.

### Condicional

- Acceso a portal de propietarios.
- Mapa; por defecto es mejor un enlace a mapas que un embed de terceros.
- WhatsApp; sólo si es un canal atendido y se define el uso.
- Analytics; no es necesario para publicar. Si se agrega, debe tener objetivo,
  propietario y revisión de privacidad.

### No recomendada en v1

- Carruseles automáticos.
- Chatbot.
- Feed de redes sociales.
- Newsletter sin plan editorial.
- CMS antes de que exista un flujo de actualización real.

## 10. SEO y descubrimiento

### V1

- Una intención principal: `administración de consorcios en Buenos Aires/CABA`.
- Title, description, H1 y contenido coherentes, sin repetir keywords de forma
  artificial.
- Datos de organización y contacto consistentes.
- `Organization`/`LocalBusiness` estructurado sólo con datos verificados.
- Página rápida, accesible e indexable después de aprobación.
- Alta y verificación de Google Business Profile como proyecto separado, si aún
  no existe.

### Después de v1

- Páginas de servicio basadas en demanda real.
- FAQ con preguntas recibidas por el equipo, no texto genérico.
- Casos concretos anonimizados o autorizados.
- Contenido local útil sobre traspasos, asambleas, mantenimiento y rendición.

## 11. Accesibilidad, privacidad y confianza

- Contraste AA, teclado completo, foco visible y jerarquía semántica.
- No transmitir datos del formulario a terceros no definidos.
- Solicitar sólo la información necesaria para responder.
- No publicar direcciones de edificios administrados sin autorización.
- Evitar testimonios, logos o cifras sin permiso y fuente.
- Confirmar matrícula y datos legales antes de publicar. En CABA la actividad
  está regulada por la Ley 941 y el RPA; el sitio debe reflejar datos vigentes.

Esto no sustituye una revisión legal del aviso de privacidad y del formulario.

## 12. Criterios de éxito

Antes de tener volumen de tráfico, conviene medir calidad operativa:

- consultas completas y relevantes;
- contactos que llegan a reunión o propuesta;
- canal de origen cuando pueda conocerse sin tracking invasivo;
- errores del formulario;
- Core Web Vitals y accesibilidad;
- consultas repetidas que indiquen contenido faltante.

No fijar metas numéricas hasta contar con una línea de base.

## 13. Insumos faltantes

### Bloquean contenido final

1. Historia breve desde 1990 y continuidad de la administración.
2. Matrícula RPA vigente y dato legal que debe acompañar a «Administración
   Leider».
3. Roles y bios breves de Carmen Leider y Lucía Leider, si decidimos mostrarlas.
4. Correcciones de Lucía al borrador de servicios.
5. Correcciones de Lucía al borrador de traspaso y gestión mensual.
6. Horarios y reglas para urgencias.
7. Portal o sistema al que deben acceder los clientes actuales.
8. Plazo realista de respuesta a nuevas consultas.

### Bloquean identidad/diseño final

1. Aprobación o corrección del wordmark tipográfico.
2. Aprobación o corrección de la paleta propuesta.
3. Fotografías disponibles de edificios, oficina, detalles o documentos; no
   hacen falta retratos para v1.
4. Preferencias o rechazos visuales adicionales.

### Bloquean lanzamiento

1. Dominio canónico y acceso DNS.
2. Hosting elegido.
3. Mecanismo del formulario y tratamiento de datos.
4. Texto legal/privacidad aprobado.
5. Autorización para cifras, testimonios, edificios o logos que se publiquen.
6. Decisión sobre analytics y Google Business Profile.

### Se pueden resolver con supuestos reversibles

- Una sola página principal en v1.
- Español como único idioma.
- Astro estático y CSS nativo.
- Sin CMS, chatbot, newsletter ni analytics al lanzamiento.
- Sin portfolio ni retratos hasta una segunda fase.
- Formulario corto y CTA a una conversación.
- Email público recomendado: `info@administracionleider.com`.
- Teléfono público: `+54 11 4901-2016`.
- Dirección pública: `Rosario 707, C1424CCO, Ciudad Autónoma de Buenos Aires`.
- El formulario envía a un destinatario privado que nunca se imprime en HTML ni
  se guarda en el repositorio público.
- Cobertura comunicada como CABA, con foco actual en Caballito y Villa Crespo y
  presencia en Almagro, Flores, Boedo, Palermo, Recoleta, Villa Urquiza,
  Belgrano y Mataderos. La lista se derivó de los 40 edificios del sistema y no
  publica direcciones individuales.

## 14. Roadmap

1. **Contenido base:** resolver los diez insumos editoriales y redactar.
2. **Wireframe:** validar orden, jerarquía y CTAs sin discutir decoración.
3. **Dirección visual:** probar tipografía, paleta, grilla y tratamiento de
   imagen en una pantalla representativa.
4. **Construcción:** componentes, contenido, formulario y legal.
5. **QA:** contenido, responsive, accesibilidad, rendimiento, metadata y flujo
   completo del formulario.
6. **Lanzamiento controlado:** quitar `noindex`, verificar dominio, indexación y
   recepción de consultas.
7. **Fase 2:** SEO editorial, portfolio, fotografías de personas y páginas de
   servicio según evidencia.

El plan operativo detallado está en
[`IMPLEMENTATION_PLAN.md`](IMPLEMENTATION_PLAN.md).

