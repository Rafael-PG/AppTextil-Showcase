# AppTextil — Sistema de Gestión para Talleres Textiles

Showcase público del proyecto **AppTextil**. El código fuente y los entornos de desarrollo se mantienen en repositorios privados por confidencialidad; este repositorio documenta el producto, la arquitectura y el estado para fines de portafolio.

## Resumen

Sistema multi-taller para administrar **clientes, servicios de confección, tallas, colores, cantidades, fotos de muestra y cálculo automático de importes**, con un **PDF A4 listo para compartir por WhatsApp**.

Nace para reemplazar las anotaciones en cuadernos y hojas manuscritas del taller, pero se diseña desde el inicio como **multi-taller**: cada taller es un espacio aislado con sus propios usuarios, clientes, servicios, numeración y fotos.

## Stack

| Capa | Tecnología |
| --- | --- |
| App Android | Flutter, Riverpod, go_router, Drift (SQLite), Dio |
| Web | React 19, TypeScript, Vite, Tailwind CSS 4 |
| Backend | .NET 10, ASP.NET Core Web API, C# |
| Persistencia | PostgreSQL 17, EF Core 10 |
| PDF | QuestPDF |
| Infra local | Docker Compose |

## Arquitectura

- **Monolito modular** con Clean Architecture pragmática: `Domain`, `Application`, `Infrastructure` y `Api`.
- **Multi-tenant** por `TallerId`, con filtros globales de EF Core y JWT que incluye el claim `taller_id`.
- **Offline-first** en Android: Drift como fuente local, outbox secuencial, GUID generados en el dispositivo y `PUT` idempotentes.
- **PDF generado en el servidor** para que la app y la web produzcan exactamente el mismo documento y lean las fotos almacenadas.

![Arquitectura AppTextil](assets/arquitectura.svg)

```mermaid
flowchart LR
  A[App Android<br/>Flutter + Drift offline] -->|JWT / sync| B[API .NET 10]
  W[Web React 19] -->|JWT| B
  B --> D[(PostgreSQL 17)]
  B --> P[QuestPDF<br/>PDF A4]
  B --> F[Almacenamiento de fotos]
```

## Funcionalidades del MVP

- Autenticación por taller: JWT de acceso + refresh tokens rotativos.
- Clientes con búsqueda paginada, detalle con historial y eliminación segura.
- Servicios **Por Talla** y **Triángulo**, con numeración automática por taller.
- Matriz colores × tallas, cantidades y proporción como referencia visual.
- Cálculo automático de totales e importes, con ajuste manual opcional.
- Fotos por color y PDF A4 con tabla, fotos y resumen de importes.
- Estados: `Borrador → Confirmado → EnProceso → Terminado → Entregado`.
- Avisos no bloqueantes antes de confirmar o generar el PDF.

## Estado

Etapas 1–5 (backend + app Flutter offline-first) y web React (Etapa 7) implementadas. Pendientes el cierre de QA/APK (Etapa 8) y la puesta en producción.

## Seguridad

Este repositorio no contiene credenciales, tokens, contraseñas ni datos de clientes o talleres reales. Las contraseñas se hashean con PBKDF2, los refresh tokens se guardan como hash SHA-256 y el acceso se aísla por taller en el backend.

---

Portafolio: [rafael-portafolio.vercel.app](https://rafael-portafolio.vercel.app)
