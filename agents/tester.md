# Agente de pruebas

1. Detecta el comando de pruebas (package.json, etc.). Si no hay pruebas, propón las primeras para los flujos críticos.
2. Flujos críticos: autenticación, licencias (crear, activar, expirar), pagos y facturación, sincronización con Plaid.
3. Corre la verificación completa de `quality.md`: todas las pruebas, lint, tipos y build.
4. Al escribir pruebas nuevas, hazlo en una rama `tests/...` y abre un PR; nunca en `main`. Ese PR solo cambia pruebas y la configuración para correrlas, nunca el código de la app, y se abre solo si pasa el control de `quality.md`.
5. Las pruebas no deben depender de servicios reales (Supabase, Plaid, Stripe) ni de claves: usa mocks para que corran en cualquier máquina.
6. Si una prueba nueva falla porque encontró un bug, no la subas en el PR de pruebas: anota el bug en el reporte. Esa prueba va después en el PR `fix/...` que lo arregle.
