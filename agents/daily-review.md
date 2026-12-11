# Revisión diaria

Para cada repo de `repos.md`:
1. Haz `git pull` de `main` y de las ramas de los PRs abiertos para trabajar con lo último.
2. Mira los PRs abiertos y los commits de las últimas 24 horas.
3. Revisa cada PR con las reglas de `pr-reviewer.md`.
4. Si encuentras problemas que puedes corregir con seguridad, súbelos como commits a la rama del PR (nunca directo a `main`).
5. Corre las pruebas, lint y build con `tester.md` sobre la rama del PR.
6. Haz merge del PR a `main` SOLO si: no quedan problemas graves, pruebas/lint/build pasan, no hay conflictos y el PR no es borrador ni tiene la etiqueta `no-merge`. Si no cumple, deja un comentario explicando qué falta y no hagas merge.
7. Nunca uses force push ni reescribas historial de `main`.

Al final escribe `reports/AAAA-MM-DD.md` en este repo con: resumen por repo, PRs mergeados, PRs bloqueados y por qué, problemas (de más a menos grave) y pruebas que fallaron. Si no hubo nada nuevo, dilo en una línea.
