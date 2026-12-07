# Cómo contribuir a PyME Verde

¡Gracias por tu interés! Puedes ayudar reportando errores, proponiendo indicadores nuevos, mejorando la accesibilidad o la documentación.

## Preparar tu entorno
```bash
git clone https://github.com/Sand027/pyme-verde.git
cd pyme-verde
npm install
cp .env.example .env
npm run db:local      # en otra terminal: PostgreSQL embebido en el puerto 5433
npm run db:seed
npm run dev           # http://localhost:3000
```

## Flujo de trabajo
1. Haz un *fork* y crea una rama: `git checkout -b mejora/descripcion-corta`.
2. Respeta la arquitectura en capas: rutas → controladores → servicios → repositorios.
3. Agrega o ajusta pruebas en `tests/` y verifica que `npm test` pase.
4. Usa mensajes de commit claros (`feat: ...`, `fix: ...`, `docs: ...`).
5. Abre un *Pull Request* explicando qué cambia y cómo lo probaste.

## Reglas importantes
- **Nunca subas** tu `.env`, cadenas de conexión ni contraseñas.
- Las reglas de permisos se validan **en el servidor**, no solo en la vista.
- Mantén el sitio accesible: etiquetas en formularios, contraste suficiente y navegación con teclado.

Al participar aceptas el [Código de Conducta](CODE_OF_CONDUCT.md).
