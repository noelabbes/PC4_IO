# Herramienta de Optimización de Logística RMC

Este proyecto implementa un sistema avanzado de optimización para la logística de entrega de concreto premezclado (RMC) utilizando Programación Lineal Entera Mixta (MILP). Programa la producción en plantas de mezcla y coordina el transporte de camiones a sitios de construcción, minimizando los costos totales mientras respeta ventanas de tiempo, capacidades y restricciones operativas.

## Características

- **Programación de Producción**: Optimiza el tiempo de producción de lotes en múltiples unidades de mezcla
- **Optimización de Transporte**: Asigna camiones a lotes considerando capacidad, costos y tiempos de viaje
- **Gestión de Ventanas de Tiempo**: Garantiza entregas dentro de ventanas de tiempo especificadas con penalizaciones por retraso
- **Restricciones de Secuencia**: Mantiene secuencias adecuadas de vertido de concreto en cada sitio
- **Minimización de Costos**: Equilibra costos de transporte, costos fijos de camiones y penalizaciones por retraso
- **Verificación de Factibilidad**: Valida restricciones de la solución e identifica violaciones
- **Generación de Diagrama de Gantt**: Produce horarios visuales mostrando cronogramas de producción y entrega

## Arquitectura del Proyecto

El proyecto ha sido reestructurado en una arquitectura modular para mejorar la escalabilidad y el mantenimiento:

```
project_root/
├── src/                    # Código fuente principal
│   ├── data/               # Módulos de carga y validación de datos (loader.py, schema.py)
│   ├── core/               # Lógica de negocio y optimización
│   │   ├── optimization/   # Modelos MILP, heurísticas y solvers
│   │   ├── batching.py     # Generación de lotes
│   │   ├── analysis.py     # Análisis de soluciones
│   │   ├── reporting.py    # Generación de reportes
│   │   └── validation.py   # Verificación de restricciones
│   ├── visualization/      # Generación de gráficos (Gantt)
│   ├── context.py          # Gestión de estado compartido
│   ├── config.py           # Configuración del sistema
│   └── main.py             # Punto de entrada principal
├── input/                  # Archivos de datos de entrada (CSV, JSON)
├── output/                 # Resultados generados (Logs, Gráficos)
└── requirements.txt        # Dependencias del proyecto
```

## Instalación

1. Clona o descarga los archivos del proyecto.
2. Instala los paquetes requeridos:
   ```bash
   pip install -r requirements.txt
   ```
   O manualmente:
   ```bash
   pip install pulp pandas numpy tabulate highspy matplotlib
   ```

## Uso

1. **Preparar Datos**: Asegúrate de que los archivos de entrada estén en la carpeta `input/`:
   - `construction_sites.csv`
   - `trucks.csv`
   - `units.csv`
   - `params.json`

2. **Ejecutar**: Desde la raíz del proyecto, ejecuta el módulo principal:
   ```bash
   python -m src.main
   ```

3. **Resultados**: Revisa la carpeta `output/` para ver:
   - `gantt_optimal_schedule_full.png`: Diagrama de Gantt.
   - Logs de ejecución y reportes en consola.

## Formatos de Datos

### construction_sites.csv
| Columna | Descripción |
|---------|-------------|
| site_id | Identificador único del sitio |
| demand_m3 | Volumen de concreto requerido (m³) |
| tw_start_h | Inicio de ventana de tiempo (horas o HH:MM) |
| tw_end_h | Fin de ventana de tiempo (horas o HH:MM) |
| concrete_type | Tipo de concreto |
| dist_km | Distancia desde la planta (km) |
| travel_time_min | Tiempo de viaje (minutos) |

### trucks.csv
| Columna | Descripción |
|---------|-------------|
| truck_id | Identificador único del camión |
| capacity_m3 | Capacidad máxima de carga (m³) |
| min_load_m3 | Requisito mínimo de carga (m³) |
| fixed_cost | Costo fijo por uso |
| var_cost_per_km | Costo variable por km |

### units.csv
| Columna | Descripción |
|---------|-------------|
| unit_id | Identificador único de la unidad |
| process_time_min | Tiempo de procesamiento por lote (minutos) |
| capacity_m3 | Capacidad de la unidad (m³) |

### params.json
```json
{
  "T1": 420,
  "T2": 1020,
  "wash_time": 10,
  "unload_time": 30,
  "wait_before_departure": 0,
  "setting_time": 90,
  "max_tardiness_allowed": 120,
  "alpha": 1.0,
  "beta": 1.0
}
```

## Resumen del Pipeline

El sistema ejecuta los siguientes pasos secuenciales:

1. **Carga de Datos**: `src.data.loader` lee y valida los archivos CSV/JSON.
2. **Batching**: `src.core.batching` divide la demanda en lotes de producción.
3. **Modelado**: `src.core.optimization.model` construye el modelo matemático MILP.
4. **Heurística**: `src.core.optimization.heuristic` genera una solución inicial (Warm Start).
5. **Optimización**: `src.core.optimization.solver` resuelve el problema usando HiGHS.
6. **Validación**: `src.core.validation` verifica el cumplimiento de todas las restricciones.
7. **Reporte**: `src.core.reporting` genera métricas de desempeño.
8. **Visualización**: `src.visualization.gantt` crea el diagrama de Gantt en `output/`.

## Restricciones Clave

- Límites de capacidad de producción por unidad
- Capacidad y disponibilidad de camiones
- Ventanas de tiempo para entregas
- Límites de tiempo de fraguado del concreto
- Requisitos de secuencia de vertido
- Tiempos de viaje y procesamiento

## Objetivo de Optimización

Minimizar: `α × (costos de transporte + costos fijos) + β × retraso total + penalización × violaciones de restricciones`

Donde α y β son pesos configurables.

