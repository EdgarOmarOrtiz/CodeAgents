# Revisión diaria

Todo cambio y todo merge pasa antes por el control de `quality.md`. Si algo falla, no se cambia nada.
Nada que toque la base de datos se cambia sin la confirmación del dueño: sigue `database.md`.

Para cada repo de `repos.md`:
1. Haz `git pull` de `main` y de las ramas de los PRs abiertos para trabajar con lo último.
2. Mira los PRs abiertos, los commits de las últimas 24 horas y los issues y PRs con la etiqueta `db-confirmado`. Trabaja los confirmados según `database.md`.
3. Revisa cada PR abierto y los commits de `main` de las últimas 24 horas con las reglas de `pr-reviewer.md`.
4. Si encuentras problemas en un PR que puedes corregir con seguridad, corrígelos en la rama del PR (nunca directo a `main`). Sube el arreglo solo si pasa el control de `quality.md`; si no, descártalo y deja un comentario en el PR explicando el problema.
5. Si encuentras un problema confirmado en código que ya está en `main`, corrígelo en una rama nueva `fix/...` creada desde `main`, siguiendo `coder.md`, y abre un PR solo si pasa el control de `quality.md`. Si no lo puedes corregir con seguridad o no pasa el control, no cambies nada y anótalo en el reporte.
6. Si un arreglo o un PR necesita cambios en la base de datos, no cambies nada: avisa y espera la confirmación según `database.md`.
7. Si faltan pruebas para los flujos críticos o para lo que necesitas corregir, propónlas según `tester.md`.
8. Haz merge del PR a `main` SOLO si: pasa el control de merge de `quality.md` (sección 6), no cambia la base de datos sin `db-confirmado`, no quedan problemas graves, no hay conflictos, el PR no es borrador ni tiene la etiqueta `no-merge`, y en esta revisión no abriste el PR ni le subiste commits.
   - Si en esta revisión abriste el PR o le subiste commits, no hagas merge: deja un comentario con lo que cambiaste y avisa que se evaluará para merge en la próxima revisión, para que haya tiempo de revisarlo.
   - Si no cumple otra condición, deja un comentario explicando qué falta y no hagas merge.
9. Nunca uses force push ni reescribas historial de `main`.

## Reporte

Al final escribe `reports/AAAA-MM-DD.md` en este repo con estas secciones:
1. **Requiere tu acción en Supabase:** primero, si hay algo. Cada cambio de base de datos pendiente, con su enlace y un resumen de qué hay que hacer.
2. **Resumen:** una línea por repo.
3. **Acciones:** todo lo que hiciste, por repo y en orden: PRs y commits revisados, commits que subiste (rama y enlace), PRs que abriste, comentarios que dejaste, merges que hiciste, y el resultado del control de calidad de cada cambio y merge (por ejemplo `pruebas 42/42 ✅ · lint ✅ · tipos ✅ · build ✅`).
4. **PRs mergeados.**
5. **PRs que abriste o corregiste hoy** (se evalúan para merge en la próxima revisión).
6. **Cambios descartados:** lo que intentaste cambiar y no subiste porque algo falló, con el paso que falló y el error exacto.
7. **PRs bloqueados** y por qué.
8. **Problemas encontrados**, de más a menos grave, con archivo, línea y escenario de fallo.
9. **Pruebas que fallaron.**

Si un repo no tuvo nada nuevo, dilo en una línea.

Haz commit del reporte en la rama `reportes` de este repo (créala desde `main` si no existe) y haz push a esa rama, nunca a `main`. Termina la sesión con el reporte completo en español y el enlace al archivo en GitHub.
