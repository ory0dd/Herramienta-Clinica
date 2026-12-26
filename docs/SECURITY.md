# Seguridad de aniima

Cada terapeuta tiene su copia y su base de datos. Quien hizo la plantilla no ve a sus pacientes.

| Riesgo | Qué lo frena |
|---|---|
| Un consultante lee a otro | permisos por fila en Supabase (`supabase/esquema.sql`) |
| Alguien sin cuenta usa la IA de la terapeuta | el servidor pide sesión de terapeuta y pone límites |
| Se filtran las llaves | las secretas viven en Railway, nunca en la página ni en el repo |
| Una dirección mal escrita tumba el consultorio | responde 400 y sigue (corregido en dic 2026) |

## Lo que no cubre
- Si alguien entra a la cuenta de Railway, Supabase o GitHub de la terapeuta, ve todo: hay que activar la verificación en dos pasos.
- Con el asistente encendido, el texto sale hacia Cloudflare. Usar alias, no nombres.
- El límite de uso por conexión se puede esquivar; el que protege de verdad es la sesión.

## Al programar
Tabla nueva: permisos por fila desde el primer día. Nunca datos reales en ejemplos, pruebas ni capturas.
