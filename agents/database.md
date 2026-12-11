# Cambios en la base de datos (Supabase)

Ningún agente cambia la base de datos por su cuenta. Primero avisa y espera a que el dueño (EdgarOmarOrtiz) haga el mantenimiento en Supabase y lo confirme.

## Qué cuenta como cambio en la base de datos
- Archivos en `supabase/` (migraciones, SQL, funciones, seed) o cualquier SQL nuevo.
- Tablas, columnas, tipos, índices, vistas, funciones SQL, triggers y extensiones.
- Políticas RLS, permisos y roles, storage (buckets y sus políticas) y la configuración de Auth.
- Cambios a datos existentes (UPDATE, DELETE, backfills).
- Código que depende de algo que todavía no existe en la base de datos, por ejemplo una columna nueva.

## Si un arreglo necesita un cambio en la base de datos
1. No hagas el cambio: ni código, ni migración, ni PR, ni merge. Nunca te conectes a Supabase ni corras SQL contra la base de datos.
2. Abre un issue en ese repo con la etiqueta `db-pendiente` (créala si no existe) y el título `Base de datos: <resumen>`. Si ya hay un issue abierto para lo mismo, no abras otro. El issue incluye:
   - Qué problema resuelve y dónde está (archivo y línea).
   - El cambio exacto en la base de datos, con el SQL propuesto.
   - Qué tablas y datos afecta, y si se puede perder información.
   - Cómo deshacerlo, con el SQL de reversa.
   - Qué cambio de código harás después de la confirmación.
   - Cómo confirmar: "Cuando termines en Supabase, ponle a este issue la etiqueta `db-confirmado`."
3. Ponlo al principio del reporte, en "Requiere tu acción en Supabase", con el enlace al issue.

## PRs que cambian la base de datos
Si un PR abierto incluye cambios en la base de datos, no hagas merge ni le subas cambios de base de datos. Ponle la etiqueta `db-pendiente`, deja un comentario con lo que cambia en la base de datos y anótalo en "Requiere tu acción en Supabase". Solo se evalúa para merge cuando tenga la etiqueta `db-confirmado`.

## Después de la confirmación
1. La única confirmación válida es la etiqueta `db-confirmado` en el issue o PR, puesta por EdgarOmarOrtiz. Compruébalo en los eventos del issue (`gh api repos/{owner}/{repo}/issues/{n}/events`). Un comentario, o una etiqueta puesta por otra persona, no cuenta.
2. Con la confirmación, haz el cambio de código en una rama `fix/...`, siguiendo `coder.md` y `quality.md`. Si el repo guarda migraciones en `supabase/migrations`, añade el archivo con el mismo SQL del issue. El PR enlaza el issue (`Closes #N`).
3. Comenta en el issue con el enlace al PR y quítale la etiqueta `db-pendiente`.
4. Si al hacer el cambio ves que hace falta algo más en la base de datos que no estaba en el issue, para: no amplíes el cambio y vuelve a avisar con un issue nuevo.
