Estos son los archivos `.test.tsx` del repo, 6 en total, todos en `apps/web/src/`. Las llamadas `test/it` son las que ve un `grep`; los tests reales son algo más, porque las pruebas con `test.each` se ejecutan una vez por caso. Pero esas llamadas son las que cuenta el script de abajo, así que sirven para listarlos.

| Archivo | Qué prueba |
| --- | --- |
| `apps/web/src/components/BoardProgress.test.tsx` | Barra de progreso del tablero: tareas, puntos y porcentaje |
| `apps/web/src/layout/Layout.test.tsx` | Layout general y barra lateral |
| `apps/web/src/pages/BoardPage.test.tsx` | Tablero Kanban: columnas, crear, mover, reordenar, archivar, filtros, límites y ficha de la tarea |
| `apps/web/src/pages/CreateProjectPage.test.tsx` | Página de crear proyecto |
| `apps/web/src/pages/ProjectDetailPage.test.tsx` | Detalle del proyecto: editar, archivar y restaurar |
| `apps/web/src/pages/ProjectsPage.test.tsx` | Listado y búsqueda de proyectos |

Tu compañero pidió solo los `.test.tsx`, pero la wiki probablemente también quiera los demás archivos de prueba. Los dejo aquí por si acaso.

**Otros tests de la web (`.test.ts`, sin JSX):**
- `apps/web/src/utils/boardFilters.test.ts`
- `apps/web/src/utils/format.test.ts`

**API, unitarias (Jest):**
- `apps/api/tests/unit/auth.controller.test.ts`
- `apps/api/tests/unit/password.test.ts`
- `apps/api/tests/unit/uuid.test.ts`

**API, integración (Jest + Supertest):**
- `apps/api/tests/integration/auth.test.ts`
- `apps/api/tests/integration/board.test.ts`
- `apps/api/tests/integration/health.test.ts`
- `apps/api/tests/integration/project.test.ts`
- `apps/api/tests/integration/user.test.ts`

**E2E (Playwright, `.spec.ts`):**
- `tests/e2e/create-project.spec.ts`
- `tests/e2e/edit-archive-project.spec.ts`
- `tests/e2e/smoke.spec.ts`
- `tests/e2e/view-kanban-board.spec.ts`
- `tests/e2e/view-projects.spec.ts`

Si te piden el listado con los nombres de cada prueba, para pegarlo en la wiki, esto lo imprime con el formato del repo:

```bash
git ls-files | grep -E "\.test\.tsx$" | sort
npx vitest list apps/web      # lista los nombres de los tests de la web
```

Los parches anteriores agregan `BoardProgress.test.tsx` y `BoardPage.test.tsx` (este último ya existía y creció). Si tu compañero revisa la rama antes de aplicarlos, no los verá.