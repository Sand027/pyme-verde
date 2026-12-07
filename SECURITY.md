# Política de seguridad

## Reportar una vulnerabilidad
**No abras un issue público.** Usa **Security → Report a vulnerability** en este repositorio para avisarnos en privado. Incluye qué encontraste, cómo reproducirlo y su posible impacto.

## Medidas que ya incluye el proyecto
- Contraseñas con `bcryptjs`, sesiones guardadas en PostgreSQL y cookies seguras en producción.
- Protección CSRF en formularios, cabeceras con `helmet` y límite de intentos de inicio de sesión.
- Permisos por rol (visitante, colaborador, administrador) verificados en el servidor.
- Bitácora de acciones administrativas.

## Si despliegas tu propia copia
- Usa un `SESSION_SECRET` largo y aleatorio.
- Cambia las contraseñas de las cuentas `*.demo` o desactívalas.
