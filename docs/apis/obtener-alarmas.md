# 🚀 API: [Nombre del sistema]

> Versión: v1  
> Última actualización: [fecha]  
> Responsable: [equipo o persona]

---

# 🧭 Descripción general

Describe qué hace esta API, su propósito y a quién está dirigida.

---

# 🌐 Base URL

| Entorno | URL |
|--------|-----|
| Desarrollo | https://dev.api.com |
| QA | https://qa.api.com |
| Producción | https://api.com |

---

# 🔐 Autenticación

Tipo: Bearer Token

### Ejemplo


### Notas
- El token expira en X minutos
- Renovación mediante `/auth/refresh`

---

# 📦 Formato de respuestas

### ✅ Respuesta estándar
```json
{
  "success": true,
  "data": {},
  "message": "Operación exitosa"
}