# Zelda Docs — Compendium del Héroe

Sitio de documentación creado con **MkDocs + Material for MkDocs**, con temática de *The Legend of Zelda*.

## 🚀 Instalación local

```bash
# 1. Clonar el repositorio
git clone https://github.com/tu-usuario/zelda-docs.git
cd zelda-docs

# 2. Crear entorno virtual (opcional pero recomendado)
python -m venv .venv
source .venv/bin/activate   # Linux/macOS
# .venv\Scripts\activate    # Windows

# 3. Instalar dependencias
pip install -r requirements.txt

# 4. Servir localmente
mkdocs serve
# → Abre http://127.0.0.1:8000
```

## 📦 Publicar en GitHub Pages

```bash
# Publicación manual (una sola vez)
mkdocs gh-deploy
```

O simplemente haz push a `main` — el workflow de GitHub Actions lo desplegará automáticamente.

## 📁 Estructura del proyecto

```
zelda-docs/
├── .github/
│   └── workflows/
│       └── deploy.yml          # CI/CD → GitHub Pages
├── docs/
│   ├── img/
│   │   └── triforce.svg        # Imagen de la Trifuerza
│   ├── items/
│   │   ├── armas.md            # Espadas, escudos y arcos
│   │   └── pociones.md         # Pociones y sistema de cocina
│   ├── index.md                # Página de inicio
│   └── mecanicas.md            # Stamina, física, combate
├── mkdocs.yml                  # Configuración del sitio
├── requirements.txt
└── README.md
```

## ✅ Requisitos cubiertos

| Requisito               | Ubicación                            |
|-------------------------|--------------------------------------|
| Tabla                   | `index.md`, `armas.md`, `mecanicas.md` |
| Bloque de código + tabs | `armas.md`, `pociones.md`, `mecanicas.md` |
| Enlace interno          | Todas las páginas se enlazan entre sí |
| Imagen en `docs/img/`   | `docs/img/triforce.svg` → `index.md` |
| Admonición              | `tip`, `warning`, `note` en todas las páginas |
