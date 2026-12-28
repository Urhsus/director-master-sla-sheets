# Sistema de Gobernanza Operativa y Auditoría SLA (Google Workspace)

Sistema desarrollado en **Google Sheets** y **Google Apps Script** para coordinar tareas por área, controlar rutinas críticas bajo horarios SLA, generar actas de seguimiento y mantener un registro histórico y de auditoría.

> **Nota de privacidad:** Este repositorio contiene únicamente la **documentación, estructura de columnas y datos ficticios de ejemplo**. No incluye nombres reales, correos ni información institucional.

## Problema que resuelve
Centraliza en un solo panel el seguimiento diario y semanal de distintas áreas operativas, reduciendo atrasos, detectando bloqueos a tiempo y dejando trazabilidad verificable para la toma de decisiones.

## Arquitectura de Hojas (5 módulos)

| Hoja | Propósito |
|---|---|
| `Tareas` | Gestión centralizada de tareas por área, prioridad, plazo, estado y última actualización. |
| `Rutinas_Base` | Catálogo de actividades recurrentes con frecuencia, **hora límite SLA** y **nivel de criticidad**. |
| `Actas` | Consolidación ejecutiva con `% de cumplimiento de rutina`, bloqueos, atrasos y acuerdos. |
| `Historial` | Archivo histórico de tareas cerradas con indicador de cumplimiento (`Cumplio`). |
| `Log_Auditoria` | Bitácora de cambios con marca de tiempo, cambio realizado y **dependencias** (`Depende_De`). |

## Buenas prácticas aplicadas (enfoque ITIL)
- **Gestión por SLA y Criticidad:** cada rutina define `Hora_Limite_SLA` y nivel de criticidad.
- **Trazabilidad y Auditoría:** `Log_Auditoria` registra cada cambio relevante y sus dependencias.
- **Mejora continua basada en datos:** el `Historial` permite analizar cumplimiento histórico por área y período.

## Tecnologías utilizadas
- **Google Sheets** (modelo tabular, validaciones e indicadores).
- **Google Apps Script** (automatización de actas, archivo histórico y registro de auditoría).

## Autor
**Darío Ellihot Ruz Saavedra**  
Egresado de Ingeniería en Informática (Mención Ciberseguridad) | Soporte TI & Automatización  
[LinkedIn](https://linkedin.com/in/dario-ruz) · [GitHub](https://github.com/Urhsus)
