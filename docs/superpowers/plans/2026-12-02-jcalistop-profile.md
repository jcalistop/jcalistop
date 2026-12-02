# jcalistop Profile README Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Publicar el perfil mínimo de GitHub de `jcalistop` (README + bio/X + 2 pines).

**Architecture:** El README especial vive en el repo público `jcalistop/jcalistop` como `README.md` en la raíz. La bio y el username de X se actualizan con la API de usuario. Los pines del perfil personal se configuran en la UI de GitHub (sin mutation pública fiable) y se verifican visualmente.

**Tech Stack:** GitHub profile README, GitHub Flavored Markdown, `gh` CLI, REST API de usuario.

**Spec:** `docs/superpowers/specs/2026-12-02-jcalistop-profile-design.md`

**Working copy:** `C:\Users\jcali\src\jcalistop\jcalistop`

## Global Constraints

- Idioma README: español, tono directo, ~20–35 líneas, sin emojis decorativos
- Bio exacta: `Desarrollador · Control de gestión / salud · Chile`
- X username exacto: `josecalisto`
- LinkedIn solo en README: `https://www.linkedin.com/in/jos%C3%A9-luis-calisto-pe%C3%B1afiel-15392746/`
- Pines exactos: `centinela-public`, `jekyll-scaffolding`
- Sin badges/stats/tablas de skills; sin portfolio largo
- No modificar repos de producto ni orgs

## File map

| Path | Responsibility |
| --- | --- |
| `README.md` | Contenido visible en https://github.com/jcalistop |
| User settings (API) | `bio` + `twitter_username` |
| Profile pins (UI) | `centinela-public`, `jekyll-scaffolding` |

---

### Task 1: README de perfil (`README.md`)

**Files:**
- Create: `README.md`
- Test: checks locales + `gh api` del contenido en `main`

**Interfaces:**
- Consumes: copy y URLs del spec
- Produces: `README.md` en `main` de `jcalistop/jcalistop`

- [ ] **Step 1: Working copy limpia**

```powershell
cd C:\Users\jcali\src\jcalistop\jcalistop
git status
git pull
```

Expected: `main` limpia, tracking `origin/main`.

- [ ] **Step 2: Precondición (README de perfil aún no existe en raíz o no es el hub final)**

```powershell
Test-Path .\README.md
```

Expected: `False` (hoy solo existe el spec bajo `docs/`; no hay README de perfil en raíz).

- [ ] **Step 3: Crear `README.md` con este contenido exacto**

```markdown
# José Luis Calisto

Desarrollador · Control de gestión / salud · Chile

## Links

- GitHub: [github.com/jcalistop](https://github.com/jcalistop)
- LinkedIn: [José Luis Calisto Peñafiel](https://www.linkedin.com/in/jos%C3%A9-luis-calisto-pe%C3%B1afiel-15392746/)
- X: [@josecalisto](https://x.com/josecalisto)

## Atajos

- Org: [Fenix-Austral](https://github.com/Fenix-Austral)
- Repos pineados: [`centinela-public`](https://github.com/jcalistop/centinela-public), [`jekyll-scaffolding`](https://github.com/jcalistop/jekyll-scaffolding)
```

- [ ] **Step 4: Verificar contenido local**

```powershell
(Get-Content .\README.md).Count
Select-String -Path .\README.md -Pattern 'badge|shields\.io|streak|GymboOS' -SimpleMatch
Select-String -Path .\README.md -Pattern 'josecalisto|linkedin.com|Fenix-Austral|centinela-public' | ForEach-Object Line
```

Expected:
- Conteo entre ~15 y ~35
- Sin matches de badges/stats
- Matches de X, LinkedIn, org y `centinela-public` presentes

- [ ] **Step 5: Commit y push**

```powershell
git add README.md
git commit -m "Add personal GitHub profile README."
git push
```

- [ ] **Step 6: Verificar remoto**

```powershell
gh api repos/jcalistop/jcalistop/contents/README.md --jq "{name,path,sha}"
```

Expected: `name` = `README.md`, `path` = `README.md`, `sha` no vacío.

---

### Task 2: Metadata del usuario

**Files:**
- Modify: settings de usuario `jcalistop` (vía API; no hay archivo local)

**Interfaces:**
- Consumes: bio y X exactos del spec
- Produces: `bio` y `twitter_username` actualizados

- [ ] **Step 1: Leer estado actual**

```powershell
gh api user --jq "{bio,twitter_username,name}"
```

- [ ] **Step 2: Aplicar metadata**

```powershell
gh api --method PATCH user -f bio='Desarrollador · Control de gestión / salud · Chile' -f twitter_username='josecalisto'
```

Expected: HTTP 200 / JSON con los nuevos valores.

- [ ] **Step 3: Verificar**

```powershell
gh api user --jq "{bio,twitter_username}"
```

Expected exacto:

```json
{
  "bio": "Desarrollador · Control de gestión / salud · Chile",
  "twitter_username": "josecalisto"
}
```

No hay commit git en esta task.

---

### Task 3: Pines del perfil (UI) + verificación

**Files:**
- Modify: pines del perfil personal (UI de GitHub)

**Interfaces:**
- Consumes: lista fija de 2 repos
- Produces: sección Pinned en https://github.com/jcalistop con esos 2 repos

- [ ] **Step 1: Abrir perfil**

Abrir: https://github.com/jcalistop (sesión `jcalistop`).

- [ ] **Step 2: Configurar pines**

1. En la sección **Pinned** / **Customize your pins** (o equivalente), abrir el diálogo.
2. Seleccionar exactamente:
   - `centinela-public`
   - `jekyll-scaffolding`
3. Desmarcar cualquier otro.
4. Guardar.

Si no hay API de escritura fiable, no inventar mutations; usar solo UI / browser.

- [ ] **Step 3: Verificar visualmente**

En https://github.com/jcalistop, la sección Pinned muestra esos 2 repos.

- [ ] **Step 4: Lectura GraphQL (best-effort)**

```powershell
$body = '{"query":"query { user(login: \"jcalistop\") { pinnedItems(first: 6, types: REPOSITORY) { nodes { ... on Repository { name } } } } }"}'
$body | gh api graphql --input -
```

Expected: nodos `centinela-public` y `jekyll-scaffolding` (si la API refleja pines de usuario).

---

### Task 4: Verificación end-to-end

**Files:**
- None (solo checks)

**Interfaces:**
- Consumes: outputs de Tasks 1–3
- Produces: checklist de aceptación del spec

- [ ] **Step 1: README en perfil**

Abrir https://github.com/jcalistop.  
Expected: se renderiza el README (José Luis Calisto, links, atajos).

- [ ] **Step 2: Exclusiones en README remoto**

```powershell
$b64 = gh api repos/jcalistop/jcalistop/contents/README.md --jq .content
$text = [Text.Encoding]::UTF8.GetString([Convert]::FromBase64String(($b64 -replace "`n","")))
$text -match 'badge|shields\.io|streak'
$text -match 'josecalisto' -and $text -match 'linkedin.com'
```

Expected: primer match `False`; segundo `True`.

- [ ] **Step 3: Metadata**

```powershell
gh api user --jq "{bio,twitter_username}"
```

Expected: valores exactos de Task 2.

- [ ] **Step 4: Pines**

Confirmar visualmente (y GraphQL si aplica) los 2 repos.

- [ ] **Step 5: Cierre**

Constancia en el reporte de la task; commit opcional de checkboxes del plan solo si se editaron.

---

## Self-review (plan vs spec)

| Spec requirement | Task |
| --- | --- |
| `README.md` en `jcalistop/jcalistop` | Task 1 |
| Encabezado, línea, links, atajos | Task 1 Step 3 |
| Bio + X | Task 2 |
| Pines 2 repos | Task 3 |
| Verificación perfil | Task 4 |
| Sin badges/portfolio | Task 1 Steps 3–4, Task 4 Step 2 |
