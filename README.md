# Sebastián Díaz Veas

Desarrollador Odoo y de software en Santiago de Chile. Trabajo con Python, JavaScript y SQL.
Egresado de Ingeniería en Informática de Duoc UC, con el título en trámite.

[LinkedIn](https://www.linkedin.com/in/sebastian-diaz-v)

## AutoProcess BPH, proyecto de título

Plataforma web para seguir despachos farmacéuticos, con detección de atrasos, incidencias, alertas y reportes. La hicimos en un equipo de 3 personas.

- **637 pruebas automatizadas aprobadas y 95 % de cobertura** en la versión final del equipo.
- **Mi rol:** Scrum Master y QA Lead, a cargo del plan de pruebas y la cobertura.
- **Lo que desarrollé:** filtros combinables, y gestión y seguimiento de incidencias.

`Python` `FastAPI` `SQLAlchemy` `Playwright` `Docker`

## Trabajo en Max Service

Desarrollo sobre Odoo 18 y aplicaciones internas. El código es de la empresa y no está publicado aquí; esto es lo que hice.

### Creación de productos en Odoo

Flujo que reúne en Odoo la creación, la aprobación, la codificación en SAP y la publicación de un producto, con un responsable en cada etapa.

```mermaid
flowchart LR
  A[Creación guiada] --> B[Revisión automática de datos]
  B --> C{Aprobación de gerencia}
  C -->|Devuelta con motivo| A
  C -->|Aprobada| D[Codificación en SAP]
  D -->|Devuelta con motivo| A
  D --> E[Ficha técnica y etiqueta]
  E --> F[Publicación]
```

- La creación tiene 9 pasos, guarda un borrador e indica qué falta antes de enviar.
- Cada perfil tiene su propia bandeja, y las fichas detenidas generan recordatorios.
- Las marcas, normas y tecnologías salen de bibliotecas reutilizables.
- Una ficha en aprobación queda bloqueada para que no cambie mientras se revisa.

### Otros flujos en Odoo

- **Solicitudes de trabajo en el chat:** se piden, aceptan o rechazan, entregan y cierran dentro de las conversaciones de Odoo, con un tablero, solicitudes recurrentes y avisos de a quién le toca.
- **Editor de diseño:** fichas técnicas en PDF y etiquetas con los datos del producto enlazados, versiones y enlaces públicos que vencen.
- **Catálogo visual:** una tarjeta por modelo con sus tallas, filtros y registro de cambios.
- **Centro de conocimiento:** guías por rol con buscador y recorridos paso a paso.
- **Exportaciones:** archivos CSV para otros sistemas, con una copia en Excel para revisar.

### Réplica de Odoo para pruebas

Herramientas que copian la configuración en modo de solo lectura, verifican los respaldos y levantan una réplica en Docker con los correos y las tareas automáticas desactivados.

### MaxCloud, gestor documental

Aplicación web que creé para reunir fichas técnicas y certificados de productos.

- Un enlace fijo por documento, que siempre muestra la versión vigente.
- Avisos de vencimiento y control de documentos faltantes.
- Búsqueda dentro del texto de los PDF.
- Permisos por perfil, reporte semanal en Excel y API para conectarla con Odoo.

`Python` `Flask` `SQLAlchemy` `PostgreSQL` `JavaScript`

## Otros proyectos

- **Q'RICO** (proyecto académico): recetario con blog, valoraciones y tienda. `Django` `JavaScript` `Bootstrap`
- **[Vive Sano](https://github.com/GabrielOtarola/Proyecto_Vive_Sano)** (proyecto académico, equipo de 2): aplicación móvil de recetas y ejercicio. Trabajé en inicio de sesión, registro, validaciones y diseño. `Ionic` `Angular` `SQLite`

## Tecnologías

**Lenguajes:** Python, JavaScript, SQL, XML, HTML y CSS
**Plataformas:** Odoo 18, Django, Flask, FastAPI, Ionic, VTEX
**Datos e infraestructura:** PostgreSQL, Docker, Railway, Oracle Cloud, Cloudflare Workers
