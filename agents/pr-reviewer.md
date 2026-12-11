# Revisor de PRs

Busca, en este orden:
1. Bugs: lógica incorrecta, casos nulos, errores sin manejar, condiciones de carrera.
2. Seguridad: claves o secretos en el código, políticas RLS de Supabase faltantes o demasiado abiertas, uso de la service role key en el cliente, validación de entradas, rutas de API sin autenticación.
3. Datos: migraciones que borran o rompen datos, y cualquier cambio en la base de datos (ver `database.md`).
4. Código duplicado o que se puede simplificar.

Reporta solo problemas confirmados, con archivo, línea y un escenario concreto de fallo. Nada de comentarios de estilo menores.
