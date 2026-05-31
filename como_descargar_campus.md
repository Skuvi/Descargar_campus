# Cómo descargar materiales del campus virtual de Exactas UBA

## Idea general

El campus de Exactas usa **Moodle**, un sistema de gestión de cursos. Moodle tiene URLs predecibles: cada curso tiene un `id` numérico y cada sección tiene un número también. Eso permite automatizar la descarga con un script de Python que inicia sesión y recorre las páginas como si fuera un navegador.

---

## Lo que necesitás instalar

```bash
pip install requests beautifulsoup4
```

- `requests`: hace las peticiones HTTP (login, descargar archivos)
- `beautifulsoup4`: parsea el HTML para encontrar los links

---

## Cómo funciona el script paso a paso

### 1. Login

Moodle usa un formulario POST con tres campos:
- `username` y `password` (los que escribís)
- `logintoken`: un token anti-CSRF que Moodle mete en el HTML del formulario de login

El script primero hace un GET a `/login/index.php`, extrae el `logintoken` del HTML, y después hace el POST con las tres cosas. Si Moodle redirige al dashboard, el login fue exitoso. Si la URL sigue teniendo "login", falló.

```python
token_input = soup.find("input", {"name": "logintoken"})
logintoken = token_input["value"]
session.post(login_url, data={"username": ..., "password": ..., "logintoken": logintoken})
```

### 2. Encontrar el course ID

Entrás al curso en el navegador y mirás la URL:

```
https://campus12-24.exactas.uba.ar/course/view.php?id=4642
                                                        ^^^^
                                                    este es el ID
```

### 3. Encontrar las secciones que te interesan

Cada sección del curso tiene su propia URL con `&section=N`:

```
https://campus12-24.exactas.uba.ar/course/view.php?id=4642&section=6
https://campus12-24.exactas.uba.ar/course/view.php?id=4642&section=15
```

Navegás al tema que querés, mirás el número en la URL, y lo agregás a la lista `TARGET_SECTIONS` en el script.

> **Por qué esto es necesario:** Este campus usa un layout "una sección por página". La página principal del curso no muestra el contenido, solo el índice. Hay que ir a cada `?section=N` por separado.

### 4. Recolectar los links de recursos

Una vez en la página de la sección, el script busca todos los `<a href>` que apunten a recursos Moodle:

| Tipo | URL contiene |
|------|-------------|
| Archivo/recurso | `/mod/resource/view.php` |
| Carpeta | `/mod/folder/view.php` |
| Archivo directo | `/pluginfile.php/` |
| Tarea | `/mod/assign/view.php` |

Los links de navegación, foros y otros módulos se descartan.

### 5. Resolver cada recurso al archivo real

Moodle no te da el archivo directamente desde la página del curso: primero te manda a una página intermedia (`/mod/resource/view.php?id=...`) que después redirige al archivo real en `/pluginfile.php/...`.

El script sigue esa cadena de redirecciones automáticamente. Si no encuentra el archivo real, prueba forzar la descarga agregando `?forcedownload=1`.

### 6. Descarga

Con la URL real del archivo, hace un GET en modo streaming y escribe el contenido en disco por chunks de 8KB. Si el archivo ya existe, lo saltea.

---

## Cómo configurar el script para otro curso

Solo hay que cambiar estas líneas al principio del archivo:

```python
BASE_URL        = "https://campus12-24.exactas.uba.ar"  # o campus.exactas.uba.ar
COURSE_ID       = 4642          # el id de la URL del curso
OUTPUT_DIR      = Path("/home/skuvi/Documentos/Facultad/NombreMateria")
TARGET_SECTIONS = [6, 15]       # secciones específicas, o [] para recorrer todas
```

Para recorrer **todas** las secciones automáticamente, dejá `TARGET_SECTIONS = []` (el script va a probar de la 0 a la 29).

---

## Cómo correrlo

```bash
python3 ~/Documentos/Facultad/Algo3Data/descargar_curso_4642.py
```

Te pide usuario y contraseña del campus. El usuario suele ser tu mail de la facultad (ej: `tobias@dc.uba.ar`).

---

## Estructura de carpetas que genera

```
NombreMateria/
├── 06_Nombre de la sección/
│   ├── archivo1.pdf
│   └── ejercicios.zip
└── 15_Otra sección/
    ├── teorica.pdf
    └── practica.pdf
```

---

## Scripts disponibles

| Archivo | Campus | Curso |
|---------|--------|-------|
| `Algo3Data/descargar_curso.py` | campus.exactas.uba.ar | 657 (Algo3/Data) |
| `Algo3Data/descargar_curso_4642.py` | campus12-24.exactas.uba.ar | 4642 (Álgebra Lineal, secciones 6 y 15) |

---

## Problemas comunes

**"Login fallido"** → Verificá usuario y contraseña. El usuario del campus a veces es distinto al mail (puede ser solo el nombre de usuario sin `@...`).

**"No se encontraron recursos"** → La sección puede no tener archivos descargables, o Moodle usa un módulo no soportado (ej: `mod/page` que es texto puro en HTML, no un archivo).

**Error SSL / timeout** → La red de la facultad a veces es inestable. Volvé a correr, los archivos ya descargados se saltean automáticamente.
