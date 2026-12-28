# Esquema Anonimizado — Gobernanza Operativa y Auditoría SLA

Estructura de columnas y registros **100% ficticios** para replicar el modelo sin exponer datos reales.

## 1. `Tareas`
| ID | Tipo | Codigo_Area | Nombre_Area | Fecha_Emision | Prioridad | Descripcion | Plazo | Estado | Observacion | Ultima_Actualizacion |
|---|---|---|---|---|---|---|---|---|---|---|
| TAR-001 | Operativa | AR-01 | Área Demo 1 | 2026-01-05 | Alta | Revisión de equipamiento | 2026-01-08 | En proceso | Sin novedades | 2026-01-06 09:15 |

## 2. `Rutinas_Base`
| ID_Rutina | Codigo_Area | Actividad | Frecuencia | Dia_Aplicacion | Hora_Limite_SLA | Criticidad | Vigente | Notas |
|---|---|---|---|---|---|---|---|---|
| RUT-001 | AR-01 | Chequeo de apertura | Diaria | Lunes a Viernes | 08:30 | Alta | Sí | Reporte diario |

## 3. `Actas`
| Fecha_Hora | ID_Acta | Pct_Rutina | Total_Bloqueos | Bloqueos_Direccion | Total_Atrasados | Resumen_Bloqueos | Acuerdos | Enviado_A |
|---|---|---:|---:|---:|---:|---|---|---|
| 2026-01-06 17:00 | ACT-001 | 92% | 1 | 0 | 1 | Pendiente insumo menor | Confirmar entrega mañana | destinatario@ejemplo.com |

## 4. `Historial`
| Fecha_Archivo | Tipo | Codigo_Area | Nombre_Area | ID_Tarea | Fecha_Origen | Descripcion | Estado_Final | Observacion | Cumplio |
|---|---|---|---|---|---|---|---|---|---|
| 2026-01-10 | Operativa | AR-01 | Área Demo 1 | TAR-001 | 2026-01-05 | Revisión de equipamiento | Cerrada | Validada | Sí |

## 5. `Log_Auditoria`
| Fecha_Hora | Codigo_Area | Nombre_Area | Tipo | ID_Tarea | Cambio | Depende_De | Observacion |
|---|---|---|---|---|---|---|---|
| 2026-01-06 09:15 | AR-01 | Área Demo 1 | Estado | TAR-001 | Pendiente → En proceso | — | Inicio de revisión |
