# Cheatsheet: uv — Gestión de proyectos Python

## Crear un proyecto nuevo

```bash
uv init mi-proyecto      # crea estructura + git init + .python-version
cd mi-proyecto
```

Genera automáticamente:
```
mi-proyecto/
├── main.py
├── pyproject.toml       # configuración y dependencias del proyecto
├── uv.lock              # versiones exactas de todo (commitearlo a git)
├── .python-version      # fija la versión de Python
├── .gitignore           # ya incluye .venv/
└── README.md
```

> El `.venv` se crea solo la primera vez que añades una dependencia o ejecutas `uv sync`. No tienes que crearlo ni activarlo manualmente.

---

## Gestionar dependencias

```bash
# Añadir dependencia de runtime (se usa en producción)
uv add requests
uv add requests rich pandas   # varias a la vez

# Añadir dependencia de desarrollo (solo en local: tests, linters...)
uv add --dev pytest pytest-cov

# Eliminar una dependencia
uv remove requests

# Ver qué hay instalado en el venv
uv pip list
```

Cada `uv add` / `uv remove` actualiza automáticamente `pyproject.toml` y `uv.lock`.

---

## Ejecutar código (sin activar el venv)

```bash
uv run python main.py       # ejecutar un script
uv run pytest               # ejecutar tests
uv run python -c "import requests; print(requests.__version__)"
```

> Con `uv run` no necesitas hacer `source .venv/bin/activate`. uv usa el venv del proyecto automáticamente.

---

## Flujo con GitHub — llevar el proyecto a otro ordenador

### Lo que SÍ se sube a GitHub

```
✓ pyproject.toml    ← lista de dependencias (abstracta)
✓ uv.lock           ← versiones exactas de todo (IMPORTANTE: commitear)
✓ .python-version   ← versión de Python usada
✓ tu código         ← main.py, src/, tests/, etc.
✗ .venv/            ← NO se sube (está en .gitignore)
```

### En el otro ordenador, tras `git clone`

```bash
git clone https://github.com/tu-usuario/mi-proyecto
cd mi-proyecto

uv sync              # crea el venv e instala exactamente lo del uv.lock
uv run python main.py
```

`uv sync` es el único comando que necesitas. Instala las **mismas versiones exactas** que tenías, sin sorpresas.

---

## Actualizar dependencias

```bash
uv lock --upgrade    # recalcula uv.lock buscando versiones más nuevas
uv sync              # aplica el lock actualizado al venv
```

---

## Referencia rápida

| Tarea | Comando |
|---|---|
| Crear proyecto | `uv init mi-proyecto` |
| Añadir dependencia | `uv add requests` |
| Añadir dep de desarrollo | `uv add --dev pytest` |
| Eliminar dependencia | `uv remove requests` |
| Instalar todo (otro PC) | `uv sync` |
| Ejecutar script | `uv run python main.py` |
| Ejecutar tests | `uv run pytest` |
| Ver instalado | `uv pip list` |
| Actualizar deps | `uv lock --upgrade && uv sync` |

---

## Comparativa: uv vs pip clásico

| Tarea | Clásico (pip + venv) | Con uv |
|---|---|---|
| Crear venv | `python3 -m venv .venv` | automático |
| Activar venv | `source .venv/bin/activate` | no hace falta |
| Instalar dep | `pip install requests` | `uv add requests` |
| Reproducir en otro PC | `pip install -r requirements.txt` (puede variar) | `uv sync` (versiones exactas) |
| Velocidad | lenta | 10-100x más rápido |

---

## Notas

- `uv.lock` **siempre se commitea a git** — es lo que garantiza que todos los ordenadores usen las mismas versiones.
- `pyproject.toml` define las dependencias de forma "abstracta" (`requests>=2.33`). El lock las fija de forma exacta (`requests==2.33.1`).
- Si abres el proyecto en un ordenador que no tiene `uv`, instálalo con: `curl -LsSf https://astral.sh/uv/install.sh | sh`
