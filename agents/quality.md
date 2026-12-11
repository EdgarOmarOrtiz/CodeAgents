# Control de calidad

Obligatorio para todo cambio que haga un agente: arreglos de bugs, errores, seguridad u optimización, pruebas nuevas y cualquier merge a `main`. Si algún paso falla, no se hace ningún cambio.

## 1. Antes de tocar nada
Corre la verificación completa (sección 3) en la rama donde vas a trabajar y guarda el resultado, para saber qué fallaba antes.

## 2. Revisión de calidad del cambio
Revisa tu propio diff:
- Cambia solo lo necesario para el problema, sin cambios no relacionados.
- Sigue las convenciones del código existente.
- No introduce bugs, problemas de seguridad ni cambios que rompan datos (reglas de `pr-reviewer.md`).
- Una optimización no cambia lo que hace el código: mismas entradas, mismos resultados y mismos errores.
- No incluye claves, secretos ni archivos `.env`.

## 3. Verificación completa
Corre todo, no solo lo relacionado con el cambio:
1. Instalación limpia de dependencias (`npm ci` o el equivalente del repo).
2. Todas las pruebas automáticas del repo.
3. Lint y chequeo de tipos (por ejemplo `tsc --noEmit`), si el repo los tiene.
4. Build.

Si el build pide variables de entorno, usa los valores de ejemplo de `.env.example`, nunca claves reales.

## 4. Cuándo se puede subir un cambio
Solo si se cumple todo:
- La revisión de calidad no encontró problemas.
- Todos los pasos de la verificación completa pasan sin ningún error, aunque el error ya existiera antes del cambio o parezca no estar relacionado.
- Las funciones que el cambio toca y los flujos críticos de `tester.md` que existan en el repo tienen pruebas automáticas en `main`, y pasan. El PR puede añadir pruebas nuevas, como la que reproduce el bug.
- No cambia la base de datos, salvo que tenga la confirmación `db-confirmado` de `database.md`.

Un PR `tests/...` que solo añade pruebas no necesita tener pruebas previas en `main`: basta con que todo pase.

Si faltan esas pruebas, no se puede asegurar que todo sigue funcionando: no hagas el cambio. Anota el problema en el reporte y propone las pruebas que faltan según `tester.md`. El arreglo se hace en una revisión posterior, cuando esas pruebas ya estén en `main`.

## 5. Si algo falla
- No hagas commit, push, PR ni merge.
- Descarta tus cambios locales.
- Anótalo en el reporte, en "Cambios descartados": qué intentaste cambiar, qué paso falló y el error exacto.

## 6. Antes de cada merge
En local, sin subirlo, une `main` a la rama del PR y repite la verificación completa sobre ese resultado. Haz merge solo si todo pasa y si las funciones que el PR cambia o añade, y los flujos críticos de `tester.md`, tienen pruebas (en `main` o en el mismo PR) que pasan. Si el PR cambia la base de datos, además necesita la confirmación `db-confirmado` de `database.md`. Si no, no hagas merge y deja un comentario en el PR explicando qué falta.

## 7. En el reporte
Por cada cambio o merge, anota el resultado de cada paso, por ejemplo: `pruebas 42/42 ✅ · lint ✅ · tipos ✅ · build ✅`.
