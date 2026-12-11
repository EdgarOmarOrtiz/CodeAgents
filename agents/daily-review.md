# Revisión diaria

Para cada repo de `repos.md`:
1. Haz `git pull` de `main` y de las ramas de los PRs abiertos para trabajar con lo último.
2. Mira los PRs abiertos y los commits de las últimas 24 horas.
3. Revisa cada PR abierto y los commits de `main` de las últimas 24 horas con las reglas de `pr-reviewer.md`.
4. Si encuentras problemas en un PR que puedes corregir con seguridad, súbelos como commits a la rama del PR (nunca directo a `main`).
5. Si encuentras un problema confirmado en código que ya está en `main`, corrígelo en una rama nueva `fix/...` creada desde `main`, siguiendo `coder.md`, y abre un PR. Si no lo puedes corregir con seguridad, solo anótalo en el reporte.
6. Corre las pruebas, lint y build con `tester.md` sobre la rama del PR.
7. Haz merge del PR a `main` SOLO si: no quedan problemas graves, pruebas/lint/build pasan, no hay conflictos, el PR no es borrador ni tiene la etiqueta `no-merge`, y en esta revisión no abriste el PR ni le subiste commits.
   - Si en esta revisión abriste el PR o le subiste commits, no hagas merge: deja un comentario con lo que cambiaste y avisa que se evaluará para merge en la próxima revisión, para que haya tiempo de revisarlo.
   - Si no cumple otra condición, deja un comentario explicando qué falta y no hagas merge.
8. Nunca uses force push ni reescribas historial de `main`.

Al final escribe `reports/AAAA-MM-DD.md` en este repo con: resumen por repo, PRs mergeados, PRs que abriste o corregiste hoy (se evalúan para merge en la próxima revisión), PRs bloqueados y por qué, problemas (de más a menos grave) y pruebas que fallaron. Si no hubo nada nuevo, dilo en una línea.
