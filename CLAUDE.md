# research- · repo central

Este repo es el centro de mando. Desde aquí se crean y se gestionan los demás
proyectos de la cuenta de GitHub `DevJhonnTorres`. El registro de proyectos está
en `PROJECTS.md` y la plantilla de cada proyecto nuevo en `templates/proyecto/`.

## Crear un proyecto nuevo

Cuando el usuario pida un proyecto o repo nuevo:

1. Confirma el nombre (en minúsculas, con guiones), una descripción corta y la
   visibilidad. Por defecto el repo es **privado**.
2. Crea el repo con la herramienta de GitHub `create_repository`, con la cuenta
   conectada del usuario. No uses tokens ni contraseñas escritos a mano.
3. Añádelo a la sesión con `add_repo` (acceso `push`) y clónalo junto a este repo.
4. Copia `templates/proyecto/` (incluida la carpeta oculta `.claude/`) al repo
   nuevo y sustituye `{{NOMBRE}}` y `{{DESCRIPCION}}`.
5. Haz el commit inicial en `main` y súbelo. Es un repo vacío, así que aquí no
   hace falta una rama aparte; los cambios posteriores sí van en rama y PR.
6. Añade una fila a `PROJECTS.md` (estado `activo`, fecha de hoy) y haz commit
   aquí también.
7. Responde con el enlace al repo nuevo.

## Gestionar un proyecto existente

- Busca el proyecto en `PROJECTS.md`.
- Para un cambio pequeño: `add_repo`, clónalo y trabaja desde esta sesión.
- Para un trabajo largo: abre una sesión aparte con `create_session` y el
  `source_url` del repo, y anota en la respuesta qué sesión se encarga.
- Si el usuario archiva o abandona un proyecto, cambia su estado en `PROJECTS.md`.

## Reglas

- Nunca guardes credenciales, tokens ni claves en ningún repo.
- No borres ni hagas públicos repos sin que el usuario lo pida explícitamente.
- Si GitHub rechaza crear o acceder a un repo, explica el motivo y cómo
  dar acceso a la app de Claude; no busques otra vía.
