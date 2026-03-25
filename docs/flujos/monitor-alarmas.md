# 🚨 Monitor de Alarmas TX

> Flujo encargado de la visualización, análisis y actualización de alarmas.

---

## 📌 APIs del flujo

| API | Descripción | Endpoint | Sistema | Observaciones |
|-----|------------|----------|--------|--------------|
| [Obtener Alarmas](../apis/obtener-alarmas.md) | Obtiene alarmas para el alarmero | `/inv/rs/obtenerAlarmas` | ALM | - |
| [Indicadores de Alarmas](../apis/get-indicador.md) | KPIs (critical, major, minor, warning) | `/inv/rs/getIndicador` | ALM | - |
| [Parámetros de Refresco](../apis/get-lista-params.md) | Tiempo de actualización de pantalla | `/inv/rs/getListaParams` | PAR | Usa TX_TIEMPO_ACTUALIZACION_ALM |

---

## 🔄 Flujo funcional

1. Se obtienen alarmas activas
2. Se consultan indicadores (KPIs)
3. Se obtiene tiempo de refresco
4. Se actualiza la pantalla periódicamente

---

## ⚠️ Consideraciones

- El refresco depende de parámetros configurables
- El sistema ALM es el core de alarmas
- PAR gestiona configuración dinámica

---

## 🧱 Sistemas involucrados

| Sistema | Descripción |
|--------|------------|
| ALM | Gestión de alarmas |
| PAR | Parámetros del sistema |
