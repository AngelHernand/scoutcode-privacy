# Política de Privacidad — ScoutCode

**Última actualización:** 28 de mayo de 2026
**Desarrollador:** AngelDev (Roberto Ángel Hernández Díaz)
**Contacto:** hernandezdiazrobertoangel@gmail.com
**Aplicación:** ScoutCode (`mx.angeldev.scoutcode`)

ScoutCode es una aplicación gratuita, sin fines de lucro, hecha para la comunidad scout de México. Esta política explica con claridad qué información recopila la app, qué hace con ella, y qué NO recopila.

---

## 1. Lo que la app NO hace

- **No tiene cuentas de usuario.** No te pedimos crear cuenta, iniciar sesión, ni dar tu email.
- **No te identifica.** No registramos tu nombre, edad, teléfono, dirección ni datos biométricos.
- **No te rastrea.** No usamos analytics de comportamiento (Firebase, Google Analytics, Mixpanel, etc.).
- **No accede a tu ubicación.**
- **No accede a tus contactos, calendario, llamadas ni SMS.**
- **No comparte ni vende datos a terceros con fines publicitarios.**
- **No muestra publicidad.**

---

## 2. Permisos que la app pide

### 2.1 Cámara

**Para qué:** descifrado de claves scout simbólicas con foto y captura de tu credencial scout para tenerla disponible offline.

**Cómo se procesa:**
- Las fotos del cifrado se procesan **localmente en tu dispositivo** usando Google ML Kit (Android) o Apple Vision (iOS). Nunca salen de tu teléfono.
- La foto de tu credencial scout se guarda **solo en tu dispositivo**, en almacenamiento privado de la app. No se sube a ningún servidor.

### 2.2 Almacenamiento / Galería

**Para qué:** seleccionar una foto existente de tu credencial scout en vez de tomarla con la cámara.

**Cómo se procesa:** mismo principio — la foto se guarda solo localmente.

### 2.3 Internet

**Para qué:** únicamente para el modo "Asistente IA" de la sección ASMAC, que consulta la documentación oficial scout mediante un servicio en la nube.

**Detalles en sección 3.**

---

## 3. Sección "Asistente IA" (ASMAC)

Esta sección es **el único momento** en que la app envía algo a internet. Es opcional: el modo "Buscador" funciona 100% offline.

Cuando usas el Asistente IA:

1. Tu pregunta se envía a nuestro servidor (Microsoft Azure, región Sudamérica).
2. El servidor consulta un modelo de lenguaje (LLM) provisto por uno de los siguientes proveedores: **Groq, DeepSeek o Google Gemini**. La pregunta se reenvía a la API del proveedor de IA.
3. La respuesta vuelve a tu app.

### 3.1 Qué se guarda en nuestro servidor

Para fines de monitoreo, control de abuso y mejora del servicio, almacenamos en Azure Table Storage:

- **El texto de tu pregunta.**
- **El texto de la respuesta del LLM.**
- **Hash anónimo de tu IP** (SHA-256 con sal — no es reversible al IP real ni a un usuario; se usa solo para limitar abuso por IP).
- **Marca de tiempo de la consulta.**
- **Tiempo de respuesta y proveedor que respondió.**

**Importante:** las preguntas pueden incluir datos personales si tú decides escribirlos. Te recomendamos NO incluir nombres, direcciones, teléfonos ni otra información sensible en tus preguntas.

### 3.2 Cuánto tiempo se guarda

Los registros se conservan **hasta 90 días** con fines de monitoreo de abuso y luego se eliminan automáticamente. No se comparten con terceros más allá de los proveedores de IA mencionados.

### 3.3 Qué hacen los proveedores de IA con la pregunta

Cada uno tiene su propia política. Por su parte:

- **Google Gemini:** [policies.google.com/privacy](https://policies.google.com/privacy)
- **Groq:** [groq.com/privacy-policy](https://groq.com/privacy-policy)
- **DeepSeek:** [deepseek.com/privacy_policy](https://deepseek.com/privacy_policy)

ScoutCode no tiene control sobre estas políticas. Usar el modo Asistente IA implica aceptarlas.

---

## 4. Integridad de la app (Play Integrity)

ScoutCode usa la **Play Integrity API** de Google para verificar que las peticiones al backend vienen desde una instalación legítima de la app firmada y no modificada. Esto previene abuso del servicio.

El token de integridad que se envía con cada consulta al backend contiene:
- El paquete (`mx.angeldev.scoutcode`).
- El verdict de integridad del dispositivo y de la app.
- **No contiene** tu nombre, ubicación, IMEI ni datos personales.

Esto cumple con [Google Play Services Privacy Policy](https://policies.google.com/privacy).

---

## 5. Datos de menores

ScoutCode está dirigida a la comunidad scout, que incluye menores de edad. La app **no recopila datos personales identificables** de nadie, sin importar la edad.

Si eres dirigente, líder o padre/madre y quieres ejercer derechos de acceso, rectificación o eliminación sobre el registro hash anónimo del backend, contacta a la dirección de correo arriba.

---

## 6. Seguridad

- Todas las comunicaciones entre la app y el servidor usan HTTPS (TLS 1.2+).
- El backend está alojado en Microsoft Azure con protecciones estándar.
- Las credenciales del servicio (Service Account, API keys) están almacenadas como secretos en Azure App Settings, nunca en el código fuente.
- El código fuente de la app es **open source** y auditable: [github.com/angelheart/ScoutCode](https://github.com/angelheart/ScoutCode) *(actualizar a la URL real cuando publiques el repo)*.

---

## 7. Cambios a esta política

Si actualizamos esta política, notificaremos a través de la app y de esta página. La fecha al inicio refleja la última actualización.

---

## 8. Contacto

Para cualquier pregunta sobre privacidad:

📧 **hernandezdiazrobertoangel@gmail.com**
📱 **Instagram:** [@_angelin_angel0n_](https://instagram.com/_angelin_angel0n_)

---

*ScoutCode es un proyecto independiente sin afiliación oficial con la Asociación de Scouts de México A.C. (ASMAC). Es una herramienta comunitaria desarrollada por scouts para scouts.*
