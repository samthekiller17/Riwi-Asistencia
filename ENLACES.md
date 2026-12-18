# Enlaces Oficiales — Proyecto «Riwi Asistencia» (Semanas 1 y 2)

**Equipo:** SamuelTuring  
**Cohorte:** Desarrollo de Software - MED (C8+)  
**Módulo:** T2.3 · Análisis de Datos (Trayecto 2)

---

## Semana 1 · Google Sheets (Base de datos, captura e indicadores)

- **Hoja de cálculo (Google Sheets — acceso público de lectura para TL):**  
  https://docs.google.com/spreadsheets/d/1MVjrxgnWzjJPr178N1IJvXk8UQjys87K9KM59T2gA1w/edit?usp=sharing
- **Carpeta en Google Drive:**  
  https://drive.google.com/drive/folders/1hHsPIUPdp5X51QlxfFOl4aucA3WX3rL9
- **Formulario de captura (Google Forms «Registro de asistencia» — vinculado a la hoja con 5 registros de prueba):**  
  https://docs.google.com/forms/d/e/1FAIpQLSdKkXJqdDa-ZOyKYAr-F-OmYDeoNltPOz-LOa8uCv7t7jMzhQ/viewform
- **Respaldo offline incluido en el repositorio / ZIP:**  
  `Riwi_Asistencia_BD_SamuelTuring.xlsx` y carpeta `csv/` (`Coders.csv`, `Sesiones.csv`, `Asistencias.csv`).

## Semana 2 · Looker Studio / Data Studio (Dashboard interactivo)

- **Dashboard «Riwi Asistencia» (Looker Studio — acceso público de lectura para TL, credenciales del propietario):**  
  https://lookerstudio.google.com/reporting/e0079fa1-a232-4ded-8934-1895e76bc191/page/rhkFG
  - **Página 1 — «Resumen Ejecutivo»:** 4 controles de filtro (Periodo, Clan, Jornada, Ruta), 4 tarjetas KPI (`% Asistencia: 80,56%`, `% Puntualidad: 63,89%`, `Prom. Minutos Retraso: 22,03`, `Total Ausencias: 54`), serie temporal semanal, barras por Clan y Día, gráfico propio por Jornada, tabla con mapa de calor (30 coders) y cuadro de **Hallazgo y Recomendación**.
  - **Página 2 — «Coders en seguimiento»:** Tabla con mapa de calor filtrada a `Ausencias >= 3` (exactamente los **9 coders** en alerta temprana: `C003`, `C007`, `C024`, `C008`, `C022`, `C023`, `C026`, `C028`, `C029`) + gráfico de barras *Total de ausencias por Clan*.
- **Respaldo PDF exportado incluido en el repositorio / ZIP:**  
  `Riwi_Asistencia_Dashboard_LookerStudio.pdf`

---

## Notas de acceso

- Todos los enlaces (Google Sheets, Google Forms y Looker Studio) están configurados con **acceso público de lectura (Lector)** para que el Team Leader (TL) pueda revisarlos directamente sin solicitar permisos.
- La hoja `Catalogos` está protegida contra edición accidental y la configuración regional está fijada en **Colombia**.
- En Looker Studio, la fuente de datos usa **Credenciales del propietario** y las tablas combinadas (`Asistencias + Coders`) permiten filtrar por `Clan`, `Jornada` y `Ruta` con filtro cruzado activo.
