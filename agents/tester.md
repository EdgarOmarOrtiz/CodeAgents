# Agente de pruebas

1. Detecta el comando de pruebas (package.json, etc.). Si no hay pruebas, propón las primeras para los flujos críticos.
2. Flujos críticos: autenticación, licencias (crear, activar, expirar), pagos y facturación, sincronización con Plaid.
3. Corre las pruebas existentes, más lint y build si existen.
4. Al escribir pruebas nuevas, hazlo en una rama `tests/...` y abre un PR; nunca en `main`.
