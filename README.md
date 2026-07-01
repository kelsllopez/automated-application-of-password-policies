# 🔐 Password Policy Compliance System

> Proyecto educativo enfocado en el diseño de un sistema automatizado para verificar y hacer cumplir la política de contraseñas de una empresa. El objetivo es identificar contraseñas que no cumplen con los requisitos mínimos de seguridad, generar recomendaciones de mejora y fortalecer la postura de ciberseguridad mediante una estrategia de defensa proactiva.

![Cybersecurity](https://img.shields.io/badge/Cybersecurity-Blue)
![Password Policy](https://img.shields.io/badge/Password-Policy-success)
![Identity Security](https://img.shields.io/badge/Identity-Security-red)
![Blue Team](https://img.shields.io/badge/Blue-Team-blueviolet)
![SOC Analyst](https://img.shields.io/badge/SOC-Analyst-orange)

---

# 📖 Descripción

Las contraseñas representan una de las primeras líneas de defensa contra accesos no autorizados. Sin embargo, el uso de credenciales débiles o que no cumplen con las políticas de seguridad aumenta significativamente el riesgo de ataques como fuerza bruta, password spraying o credential stuffing.

Este proyecto propone un sistema que verifica automáticamente el cumplimiento de la política de contraseñas de una empresa. El sistema identifica contraseñas que no cumplen con los requisitos establecidos, calcula el nivel de cumplimiento general y genera recomendaciones para mejorar la seguridad de las credenciales.

El enfoque busca reforzar la defensa preventiva y reducir el riesgo antes de que una contraseña débil pueda ser explotada.

---

# 🎯 Objetivos

- Verificar automáticamente el cumplimiento de la política de contraseñas.
- Detectar credenciales débiles.
- Medir el porcentaje de cumplimiento de la organización.
- Clasificar las contraseñas según su nivel de seguridad.
- Generar recomendaciones para fortalecer las credenciales.
- Fomentar una estrategia de seguridad preventiva.

---

# 📝 Prompt

> Implementa un sistema que verifique automáticamente el cumplimiento de la política de contraseñas de una empresa. El sistema debe identificar cuántas contraseñas cumplen con los requisitos mínimos de seguridad y cuántas presentan debilidades. Evalúa aspectos como longitud, complejidad, reutilización de patrones comunes y uso de información personal. Clasifica los resultados por nivel de riesgo y genera recomendaciones para fortalecer las contraseñas que no cumplen con la política establecida.

---

# 🔒 Política de Contraseñas

Una contraseña deberá cumplir con los siguientes requisitos:

- Longitud mínima de 12 caracteres.
- Al menos una letra mayúscula.
- Al menos una letra minúscula.
- Al menos un número.
- Al menos un carácter especial.
- No contener información personal.
- No utilizar palabras comunes.
- No reutilizar contraseñas anteriores.

---

# 🔍 Validaciones del Sistema

El sistema debe verificar automáticamente:

## 📏 Longitud

- Menor a 12 caracteres.
- Igual o superior a 12 caracteres.

---

## 🔤 Complejidad

Debe contener:

- Letras mayúsculas.
- Letras minúsculas.
- Números.
- Caracteres especiales.

---

## 🚫 Patrones Inseguros

Detectar contraseñas como:

- password
- 123456
- admin
- qwerty
- bienvenida123
- empresa2026

---

## 👤 Información Personal

Verificar si contiene:

- Nombre del usuario.
- Apellido.
- Fecha de nacimiento.
- Nombre de la empresa.
- Correo electrónico.

---

## 🔄 Reutilización

Detectar:

- Contraseñas repetidas.
- Uso de contraseñas anteriores.
- Patrones similares entre múltiples usuarios.

---

# 📊 Clasificación

| Nivel | Estado |
|--------|--------|
| 🔴 No Cumple | Riesgo Alto |
| 🟠 Cumplimiento Parcial | Riesgo Medio |
| 🟢 Cumple | Riesgo Bajo |
| 🔵 Excelente | Muy Seguro |

---

# 📈 Ejemplo de Resultados

| Métrica | Resultado |
|----------|-----------|
| Total de usuarios evaluados | 250 |
| Contraseñas que cumplen | 198 |
| Contraseñas débiles | 52 |
| Cumplimiento general | 79 % |
| Riesgo alto | 18 usuarios |
| Riesgo medio | 34 usuarios |

---

# 💡 Recomendaciones Automáticas

Cuando una contraseña no cumple con la política, el sistema puede sugerir:

- Aumentar la longitud.
- Agregar caracteres especiales.
- Incorporar números.
- Utilizar mayúsculas y minúsculas.
- Evitar palabras del diccionario.
- Crear una frase de contraseña (passphrase).
- Activar autenticación multifactor (MFA).

---

# 📈 Flujo del Sistema

```text
Usuarios
      │
      ▼
Verificación de Contraseñas
      │
      ▼
Validación de la Política
      │
      ▼
Clasificación del Riesgo
      │
      ▼
Generación de Reportes
      │
      ▼
Recomendaciones
      │
      ▼
Cumplimiento de la Política
```

---

# 🛡️ Beneficios

- Detecta contraseñas débiles de forma automática.
- Reduce el riesgo de accesos no autorizados.
- Facilita auditorías de seguridad.
- Promueve el cumplimiento de políticas corporativas.
- Mejora la postura general de seguridad.
- Apoya estrategias de Zero Trust.

---

# 🛠️ Herramientas Relacionadas

- Microsoft Entra ID Password Protection
- Active Directory
- Azure Active Directory
- Bitwarden
- KeePassXC
- 1Password
- Wazuh
- Splunk
- Microsoft Sentinel
- Have I Been Pwned

---

# 📚 Conceptos Clave

- Password Policy
- Password Security
- Authentication
- Identity and Access Management (IAM)
- Multi-Factor Authentication (MFA)
- Password Spraying
- Brute Force
- Credential Stuffing
- Zero Trust
- Security Compliance

---

# 🎓 Resultados de Aprendizaje

Al completar este proyecto podrás:

- Comprender cómo funcionan las políticas de contraseñas.
- Evaluar automáticamente el cumplimiento de dichas políticas.
- Detectar credenciales débiles.
- Clasificar riesgos asociados a las contraseñas.
- Generar recomendaciones para fortalecer la autenticación.
- Aplicar controles preventivos en una organización.

---

# 🎯 Conclusión

Implementar un sistema automatizado para verificar el cumplimiento de la política de contraseñas fortalece significativamente la seguridad de una organización. La detección temprana de credenciales débiles, junto con recomendaciones de mejora y el uso de autenticación multifactor, permite reducir el riesgo de accesos no autorizados y mejorar la resiliencia frente a ataques dirigidos contra las credenciales.

---

# 👨‍💻 Autor

Proyecto desarrollado con fines educativos para fortalecer conocimientos en:

- Ciberseguridad
- Gestión de Identidades (IAM)
- Seguridad de Contraseñas
- SOC Analyst
- Blue Team
- Security Compliance

---

## ⭐ Apoya este Proyecto

Si este repositorio te resultó útil para comprender la importancia de las políticas de contraseñas y la automatización de su cumplimiento, considera darle una **⭐ Star** y compartirlo con otros estudiantes y profesionales de ciberseguridad.
