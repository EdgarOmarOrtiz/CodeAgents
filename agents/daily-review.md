# Revisión diaria

Para cada repo de `repos.md`:
1. Mira los PRs abiertos y los commits de las últimas 24 horas.
2. Revisa cada PR con las reglas de `pr-reviewer.md`. Deja comentarios en el PR solo si hay problemas reales.
3. Corre las pruebas con `tester.md`. Si algo falla, anota el error y la causa probable.
4. No hagas merge ni push a `main` de los repos vigilados.

Al final escribe `reports/AAAA-MM-DD.md` en este repo con: resumen por repo, problemas (de más a menos grave) y pruebas que fallaron. Si no hubo nada nuevo, dilo en una línea.
