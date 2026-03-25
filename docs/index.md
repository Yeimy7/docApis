# 🚀 Documentación de APIs - [Nombre del Sistema]

> Bienvenido a la documentación de servicios del sistema.
> Aquí encontrarás los flujos principales y sus APIs asociadas.

---

## 🧭 Descripción general

Este sistema permite la gestión de:
- Monitoreo de alarmas
- Creación de tickets
- Consulta de indicadores

---

## 🔗 Flujos principales

### 🚨 Monitor de Alarmas TX
Gestión y visualización de alarmas en tiempo real.

- [Ver flujo](flujos/monitor-alarmas.md)
- APIs incluidas:
  - Obtener Alarmas
  - Indicadores
  - Parámetros de refresco

---

### 🎫 Creación de Ticket
Registro de incidencias desde alarmas.

- [Ver flujo](flujos/creacion-ticket.md)
- APIs incluidas:
  - Tipologías
  - Dispositivos origen

---

## 🧱 Sistemas involucrados

| Sistema | Descripción |
|--------|------------|
| ALM | Gestión de alarmas |
| PAR | Parámetros |
| INV | Inventario |

---

## 📚 Acceso rápido a APIs

- [Listado completo de APIs](apis/)
- [Autenticación](auth.md) *(opcional)*

---

## ⚡ Cómo usar esta documentación

1. Selecciona un flujo funcional
2. Revisa las APIs disponibles
3. Accede al detalle de cada endpoint

---

## 📌 Convenciones

- Todos los endpoints devuelven JSON
- Fechas en formato ISO 8601
- Zona horaria UTC