# Guía de Construcción — Dashboard «Riwi Asistencia» en Looker Studio (Semana 2)

Esta guía contiene las fórmulas exactas, la configuración de conexión, las 2 páginas del informe y los textos listos para copiar en **Looker Studio** usando la hoja `Riwi_Asistencia_BD_SamuelTuring`.

---

## 1. Conexión de fuente de datos y combinación

1. En Looker Studio: **Crear › Informe › Hojas de cálculo de Google**.
2. Selecciona `Riwi_Asistencia_BD_SamuelTuring` → hoja **`Asistencias`**.
3. Verifica los tipos de campo en **Recurso › Gestionar fuentes de datos añadidas › Editar**:
   - `Fecha` → **Fecha (AAAAMMDD)**
   - `MinutosTarde` → **Número**
   - `EsAsistencia` → **Número**
4. Configura **Credenciales de datos**: **Credenciales del propietario**.
5. **Combinación de datos (`Asistencias` + `Coders`)**:
   - Agrega la hoja `Coders` como segunda fuente de datos.
   - Crea una combinación (**Left Outer Join**) con clave `CoderID = CoderID`.
   - Trae de `Coders`: `NombreFicticio`, `Jornada`, `Ruta`, `Cohorte`.

---

## 2. Campos calculados (copiar y pegar)

| Nombre del campo | Fórmula en Looker Studio | Formato |
| :--- | :--- | :--- |
| `Asistio` | `CASE WHEN Estado IN ("Presente", "Tarde") THEN 1 ELSE 0 END` | Número |
| `Puntual` | `CASE WHEN Estado = "Presente" THEN 1 ELSE 0 END` | Número |
| `EsAusente` | `CASE WHEN Estado = "Ausente" THEN 1 ELSE 0 END` | Número |
| `% Asistencia` | `SUM(Asistio) / COUNT(RegistroID)` | Porcentaje (`0.0%`) |
| `% Puntualidad` | `SUM(Puntual) / COUNT(RegistroID)` | Porcentaje (`0.0%`) |
| `Prom. Minutos Retraso` | `AVG(CASE WHEN Estado = "Tarde" THEN MinutosTarde ELSE NULL END)` | Número (`0.0`) |

---

## 3. Estructura de 2 páginas (Patrón Z, paleta neutra + 1 acento `#2563EB`)

### Página 1: «Resumen Ejecutivo — Riwi Asistencia»

1. **Encabezado + Barra de controles (arriba):**
   - Control de **Periodo** (`Fecha`).
   - Listas desplegables: **`Clan`**, **`Jornada`**, **`Ruta`**.
2. **Fila de 4 tarjetas KPI (activar comparación contra periodo anterior):**
   - `% Asistencia` (`80.6%`)
   - `% Puntualidad` (`63.9%`)
   - `Prom. Minutos Retraso` (`22.0 min`)
   - `Total Ausencias` (`SUM(EsAusente)` = `54`)
3. **Tendencia y Comparación (activar filtro cruzado en todos los gráficos):**
   - **Serie temporal semanal:** Dimensión `Fecha` (agrupada por Semana ISO), Métrica `% Asistencia`.
     - *Título:* `Evolución semanal del % de asistencia en la cohorte C8+`
   - **Barras por Clan (ordenadas ascendente):** Dimensión `Clan`, Métrica `% Asistencia`.
     - *Título:* `El clan Turing registra la asistencia más baja (75.8%)`
   - **Barras por Día de la semana (ordenadas ascendente):** Dimensión `DiaSemana`, Métrica `% Asistencia`.
     - *Título:* `Los lunes concentran la menor asistencia de la semana (70.0%)`
4. **Gráfico propio (responde Pregunta inicial #3 — Mañana vs. Tarde):**
   - **Gráfico de barras agrupadas o anillo:** Dimensión `Jornada`, Métricas `% Asistencia` y `% Puntualidad` (o distribución de `Estado`).
   - *Título:* `La jornada Tarde supera en +8.0 puntos a la jornada Mañana en asistencia`
5. **Detalle por Coder (tabla con mapa de calor sobre la combinación `Asistencias + Coders`):**
   - Dimensiones: `CoderID`, `NombreFicticio`, `Clan`, `Jornada`, `Ruta`.
   - Métricas: `SUM(EsAusente)` (mapa de calor rojo), `Prom. Minutos Retraso` (mapa de calor ámbar).
6. **Cuadro de texto: Hallazgo y Recomendación (dentro del informe):**
   - **Hallazgo:** *El clan Turing (Mañana) tiene la asistencia más baja (75.8%) y 24 llegadas tarde; los lunes caen a 70.0% de asistencia en toda la cohorte y 9 coders acumulan 3 o más ausencias.*
   - **Recomendación:** *Realizar seguimiento 1 a 1 esta semana con los 9 coders en alerta (priorizando C007, C003 y C024) y ajustar la dinámica de arranque los lunes en jornada Mañana.*

### Página 2: «Coders en seguimiento (≥ 3 ausencias)»

- **Tarjetas resumen:** Cantidad de coders en seguimiento (`9`) y total de ausencias de este grupo.
- **Tabla detallada con mapa de calor:**
  - Fuente combinada `Asistencias + Coders`: `CoderID`, `NombreFicticio`, `Clan`, `Jornada`, `Ruta`, `Ausencias`, `Tardanzas`, `Prom. Minutos Retraso`.
  - **Filtro de gráfico:** `SUM(EsAusente) >= 3`.
  - Ordenado por `Ausencias` descendente (`C007` y `C003` arriba con 6 ausencias cada uno).
- **Barras por Clan:** Cantidad de coders en seguimiento por clan (`Berners: 6`, `Turing: 3`, `Lovelace: 0`).
