# Guía de Contribución

Antes de realizar cualquier aporte, revisa las reglas de formato y contenido en [CONVENTIONS.md](CONVENTIONS.md).

## Formas de contribuir

Puedes colaborar de dos maneras principales: abriendo un **Issue** o enviando un **Pull Request (PR)**.

### Mediante Issues

Puedes usar un issue si no deseas hacer el trabajo de un PR. Debes de incluir:
- Un título claro y descritivo (ejemplo: "Agregar recurso `PAGINAWEB` para INF144" o "Enlace roto de recurso `almacen` en Almacenes").
- Si sugieres un recurso, indicar como agregarlo según [CONVENTIONS.md](CONVENTIONS.md). Es decir, `[<nombre>](<enlace>) [<malla>]: <descripción>`
- Si reportas un error indicar exactamente donde se encuentra y el problema.
- Utiliza la tag correspondiente 

### Mediante Pull Requests (PR)

Si quieres agregar, editar o corregir recursos directamente, sigue este flujo:

1. Haz un Fork del repositorio en GitHub.
2. Clona tu fork en tu equipo local:
   ```bash
   git clone https://github.com/<tu-usuario>/awesome-CS-UTFSM.git
   cd awesome-CS-UTFSM
   ```
3. Crea una rama nueva desde `main` para tu cambio:
   ```bash
   git checkout -b feat/agregar-recurso-ejemplo
   ```
   Debe de tener un nombre claro y descriptivo.
4. Realiza tus cambios en [README.md](README.md) (o el archivo correspondiente) respetando:
   - El formato de cada entrada indicado en [CONVENTIONS.md](CONVENTIONS.md):
     ```markdown
     - [<name>](<link>): [<tipo>] <descripcion>
     ```
   - La notación de mallas (`[+]`, `[-]`, `[*]`).
   - El formato de siglas en la sección de cursos: `<SIGLA-NUEVA> (<SIGLA-ANTIGUA>)` (o una sola sigla si es la misma en ambas mallas, o `xxx` si aún no hay confirmación de la sigla nueva).
   - Los estándares de calidad y valores de la UTFSM descritos en [CONVENTIONS.md](CONVENTIONS.md).
5. Verifica tus cambios:
   - Comprueba que los enlaces funcionen correctamente.
   - Revisa la ortografía y que el Markdown se renderice bien.
6. Haz commit de tus cambios con un mensaje claro:
   ```bash
   git add README.md
   git commit -m "Agrega recurso <nombre> en sección <sección>"
   ```
7. Sube tu rama a tu fork:
   ```bash
   git push origin feat/agregar-recurso-ejemplo
   ```
8. **Abre un Pull Request** hacia la rama `main` del repositorio original:
   - Explica brevemente qué recurso agregas o modificas y por qué aporta valor a los estudiantes.
   - Si tu PR resuelve un Issue existente, menciónalo en la descripción (por ejemplo, `Closes #12`).

## Revisión

Todos los Pull Requests e Issues serán revisados para asegurar que cumplan con [CONVENTIONS.md](CONVENTIONS.md). En caso de requerir ajustes de formato o descripción, se dejarán comentarios en el mismo PR para que puedas actualizarlo antes de hacer merge.
