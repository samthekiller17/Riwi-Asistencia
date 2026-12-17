# Riwi Asistencia — Proyecto Análisis de Datos (Semanas 1 y 2)

**Cohorte:** Desarrollo de Software - MED (C8+)  
**Módulo:** T2.3 · Análisis de Datos (Trayecto 2)  
**Equipo:** SamuelTuring  
**Privacidad:** Todos los nombres, códigos y registros son **100% ficticios** (sin documentos de identidad ni teléfonos), en cumplimiento de la **Ley 1581 de 2012** de protección de datos personales en Colombia.

---

## 1. Preguntas iniciales de negocio

1. **¿Qué clan y qué día de la semana concentran la menor asistencia y la mayor cantidad de llegadas tarde?**
2. **¿Cuántos coders acumulan 3 o más ausencias injustificadas y requieren seguimiento temprano por parte de su TL?**
3. **¿Existe diferencia en la asistencia y puntualidad entre la jornada de la mañana y la jornada de la tarde?**

---

## 2. Estructura del repositorio y entregables

```text
Riwi-Asistencia/
├── README.md                              # Documentación general, KPIs, hallazgo y recomendación
├── ENLACES.md                             # Enlaces oficiales a Google Sheets, Google Form y Looker Studio
├── GUIA_LOOKER_STUDIO.md                  # Fórmulas CASE WHEN, diseño de 2 páginas y hallazgos del dashboard
├── Riwi_Asistencia_BD_SamuelTuring.xlsx   # Base de datos completa (7 hojas, fórmulas, validaciones y formato condicional)
└── csv/                                   # Exportaciones listas para Semana 3 (Proyecto 2)
    ├── Coders.csv
    ├── Sesiones.csv
    └── Asistencias.csv
```

---

## 3. Semana 1 — Base de datos en Google Sheets (`Riwi_Asistencia_BD_SamuelTuring.xlsx`)

### Hojas incluidas
1. **`Coders`**: 30 coders ficticios (`C001` a `C030`, listos para cruzar con Semana 3), distribuidos en 3 clanes (`Turing`, `Lovelace`, `Berners`).
2. **`Clanes`**: 3 clanes con su TL ficticio y jornada asignada.
3. **`Sesiones`**: 12 sesiones distribuidas en 3 semanas (`2026-11-02` al `2026-11-19`, lunes a jueves).
4. **`Asistencias`**: **360 registros** (`R001` a `R360`) con fechas en formato real, validación de datos desplegable en `CoderID` y `Estado`, regla numérica en `MinutosTarde`, y 3 columnas calculadas (`Clan`, `DiaSemana`, `EsAsistencia`).
5. **`Catalogos`**: Listas controladas de `Estados` (`Presente`, `Tarde`, `Ausente`, `Excusa`), `Jornadas`, `Rutas` y `TiposSesion` (**hoja protegida**).
6. **`KPIs`**: Indicadores dinámicos con fórmulas, 2 KPIs propios, matriz de asistencia por clan y día, y ranking de ausencias por coder con **formato condicional en rojo para `>= 3` ausencias**.
7. **`Documentacion`**: Diccionario de datos completo (hoja, columna, tipo, descripción y ejemplo).

### Resultados principales de la hoja `KPIs`

| Indicador | Valor real |
| :--- | ---: |
| Total de registros | `360` |
| **% Asistencia general** (`Presente + Tarde`) | **`80.6%`** |
| **% Puntualidad general** (solo `Presente`) | **`63.9%`** |
| **Minutos promedio de retraso** (solo `Tarde`) | **`22.0 min`** |
| **Total de llegadas tarde** | **`60`** (`Turing: 24`, `Berners: 22`, `Lovelace: 14`) |
| **Total de ausencias injustificadas** | **`54`** (`Excusas: 16`) |
| **KPI Propio 1 — % Ausentismo total** (`Ausente + Excusa`) | **`19.4%`** |
| **KPI Propio 2 — % Impuntualidad sobre asistencias** | **`20.7%`** |

### Asistencia por Clan y por Día

| Clan | Jornada | % Asistencia | Llegadas tarde | Ausencias |
| :--- | :--- | ---: | ---: | ---: |
| **Turing** | Mañana | `75.8%` | `24` | `24` |
| **Berners** | Mañana | `80.0%` | `22` | `21` |
| **Lovelace** | Tarde | `85.8%` | `14` | `9` |

| Día de la semana | % Asistencia | Llegadas tarde |
| :--- | ---: | ---: |
| **lunes** | `70.0%` | `18` |
| **miércoles** | `81.1%` | `14` |
| **martes** | `84.4%` | `11` |
| **jueves** | `86.7%` | `17` |

---

## 4. Semana 2 — Dashboard en Looker Studio (Hallazgo y Recomendación)

- **Hallazgo principal:** El clan **Turing** (jornada Mañana) presenta la menor asistencia del periodo (**75.8%**, 10 puntos por debajo de Lovelace con **85.8%**) y concentra el mayor número de llegadas tarde (**24**) y ausencias (**24**). Además, los **lunes** son el día más crítico en toda la cohorte (**70.0%** de asistencia y **18** llegadas tarde), y **9 coders** ya acumulan 3 o más ausencias (liderados por `C007 Nicolás Prado` y `C003 Santiago Vera` con 6 ausencias cada uno).
- **Recomendación para coordinación:** Implementar un **seguimiento 1 a 1 inmediato** con los 9 coders en alerta (priorizando `C007`, `C003` y `C024`) y abrir una ventana de flexibilidad o actividad de arranque los **lunes a primera hora en la jornada Mañana** (clanes Turing y Berners), donde se concentra el mayor rezago de puntualidad y ausentismo.

Consulta [ENLACES.md](ENLACES.md) para acceder directamente a Google Sheets, Google Forms y Looker Studio, y [GUIA_LOOKER_STUDIO.md](GUIA_LOOKER_STUDIO.md) para ver todas las fórmulas `CASE WHEN` y el diseño detallado del dashboard.
