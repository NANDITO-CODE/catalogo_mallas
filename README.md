# Catálogo de mallas de MiMalla

Mallas curriculares en formato JSON para **MiMalla**, la app que ayuda a estudiantes universitarios a seguir su carrera. La app lee este repositorio directamente: lo que se sube a la rama `master` queda disponible para todos los usuarios.

Los datos se transcriben de los planes de estudio que publica cada universidad. Si algo no coincide, vale el documento oficial.

## Qué incluye

Por ahora, la **Universidad Nacional de San Antonio Abad del Cusco (UNSAAC)**: 18 facultades, 51 escuelas y 89 mallas, con planes de 2017 en adelante.

| Facultad | Carpeta | Escuelas | Mallas |
|---|---|:-:|:-:|
| Administración y Turismo | `fat` | 2 | 4 |
| Agronomía y Zootecnia | `faz` | 7 | 11 |
| Arquitectura y Artes Plásticas | `faap` | 1 | 1 |
| Ciencias Biológicas | `fcb` | 1 | 2 |
| Ciencias Contables y Financieras | `fccf` | 1 | 2 |
| Ciencias de la Salud | `fcs` | 3 | 5 |
| Ciencias Químicas, Físicas y Matemáticas | `fcqfm` | 3 | 5 |
| Ciencias Sociales | `fcsoc` | 4 | 7 |
| Comunicación Social e Idiomas | `fcsi` | 1 | 2 |
| Derecho y Ciencias Políticas | `fdcp` | 1 | 2 |
| Economía | `fe` | 1 | 2 |
| Educación | `fedu` | 11 | 23 |
| Enfermería | `fenf` | 1 | 1 |
| Ingeniería Civil | `fic` | 1 | 1 |
| Ingeniería Eléctrica, Electrónica, Informática y Mecánica | `fieim` | 4 | 8 |
| Ingeniería Geológica, Minas y Metalúrgica | `figmm` | 3 | 5 |
| Ingeniería de Procesos | `fip` | 4 | 5 |
| Medicina Humana | `fmh` | 2 | 3 |

Las escuelas con sede fuera del Cusco (filiales) cuentan como escuelas aparte.

## Cómo está organizado

```
catalogo_mallas/
├── catalog.json                  Índice: universidades, facultades, escuelas y mallas
└── mallas/
    └── unsaac/                   Universidad
        └── fic/                  Facultad
            └── ing-civil-2025.json   Escuela y año del plan
```

La app descarga primero `catalog.json` para mostrar la lista. Cuando el estudiante elige una malla, descarga ese archivo y lo guarda en el teléfono para usarlo sin conexión. Por eso, quien ya descargó una malla no ve las correcciones hasta que la vuelve a descargar.

Una malla que no figura en `catalog.json` no aparece en la app, aunque el archivo exista.

## Agregar una malla

1. Crea el archivo en `mallas/<universidad>/<facultad>/<escuela>-<año>.json`.
2. Agrega su entrada en `catalog.json`, dentro de la escuela, y actualiza `updatedAt`.
3. [Valida los archivos](#validar-antes-de-subir).
4. Compara los créditos por ciclo y el total con el plan oficial.

### Formato de la malla

```json
{
    "facultad": "Ingeniería Civil",
    "id": "ing_civil_unsaac_2025",
    "nombre": "Ingeniería Civil",
    "universidad": "UNSAAC",
    "ciclos": 10,
    "planAnio": 2025,
    "grupos": [
        {
            "id": "eg",
            "nombre": "Estudios Generales",
            "color": "#F1C40F",
            "minCursos": 2,
            "minCreditos": 8,
            "abreviatura": "EG"
        }
    ],
    "cursos": [
        {
            "codigo": "MEG02",
            "id": "eg-c01",
            "nombre": "Cálculo I",
            "creditos": 4,
            "grupoId": "eg",
            "abreviatura": "C I",
            "ciclo": 1
        },
        {
            "codigo": "MEG04",
            "id": "eg-c02",
            "nombre": "Cálculo II",
            "creditos": 4,
            "grupoId": "eg",
            "abreviatura": "C II",
            "ciclo": 2,
            "prerequisitos": ["eg-c01"]
        }
    ]
}
```

El ejemplo está recortado: una malla real lleva todos sus grupos y cursos.

| Campo | Qué poner |
|---|---|
| `id` de la malla | Único en todo el catálogo. No lo cambies después de publicar: la app lo usa para conservar los datos del estudiante. |
| `planAnio` | Año del plan, igual que en `catalog.json`. |
| `grupos` | Áreas del plan, con los cursos y créditos mínimos que exige cada una. |
| `id` del curso | Único dentro de la malla. Se usa `<grupo>-c<número>`. Tampoco lo cambies después de publicar. |
| `codigo` | Código oficial del curso. |
| `grupoId` | `id` de uno de los grupos de la misma malla. |
| `prerequisitos` | Lista de `id` de cursos, no de códigos. Si no tiene, se omite. |

`filial` es opcional y lleva el nombre de la sede, por ejemplo `"Espinar"`.

### Criterios de transcripción

- **Nombres:** completos y con tildes, aunque el documento los traiga abreviados o en mayúsculas.
- **Electivos:** un curso por cada espacio del plan ("Electivo 1", "Electivo 2"), no la lista de opciones.
- **Requisitos por créditos** (por ejemplo, "150 créditos aprobados"): se omiten, porque el formato solo admite cursos.
- **Nombres de grupo:** la app trata como electivo todo grupo cuyo nombre contenga "electiv", "extracurricular", "práctica" o "tópico".

### Entrada en el índice

Cada escuela de `catalog.json` lleva la lista de sus mallas:

```json
{
  "id": "ing-geologica",
  "nombre": "Escuela Profesional de Ingeniería Geológica",
  "abreviatura": "GEO",
  "mallas": [
    {
      "id": "ing-geologica-unsaac-2025",
      "planAnio": 2025,
      "filename": "unsaac/figmm/ing-geologica-2025.json"
    }
  ]
}
```

`filename` es la ruta a partir de la carpeta `mallas/`.

## Validar antes de subir

Ejecuta esto con Python 3 desde la raíz del repositorio. Revisa que cada archivo del índice exista y que los `id`, grupos, años y requisitos sean correctos:

```python
import json

def leer(ruta):
    with open(ruta, encoding="utf-8") as f:
        return json.load(f)

errores, total = [], 0
for u in leer("catalog.json")["universidades"]:
    for f in u["facultades"]:
        for e in f["escuelas"]:
            for ref in e["mallas"]:
                total += 1
                nombre = ref["filename"]
                try:
                    malla = leer("mallas/" + nombre)
                except (OSError, ValueError) as err:
                    errores.append(f"{nombre}: {err}")
                    continue
                ids = [c["id"] for c in malla["cursos"]]
                grupos = {g["id"] for g in malla["grupos"]}
                if malla["planAnio"] != ref["planAnio"]:
                    errores.append(f"{nombre}: planAnio distinto al del índice")
                if len(ids) != len(set(ids)):
                    errores.append(f"{nombre}: hay cursos con id repetido")
                for c in malla["cursos"]:
                    if c["grupoId"] not in grupos:
                        errores.append(f"{nombre}: {c['id']} usa un grupo que no existe")
                    for p in c.get("prerequisitos", []):
                        if p not in ids:
                            errores.append(f"{nombre}: {c['id']} pide {p}, que no existe")

print("\n".join(errores) or f"Todo bien: {total} mallas revisadas")
```

## Colaborar

Si encuentras un error o falta tu malla, abre un *issue* o un *pull request* e incluye el enlace al plan de estudios oficial.

Para sumar otra universidad, crea su carpeta en `mallas/` y agrégala en `universidades` dentro de `catalog.json`. Su `mallasBaseUrl` puede apuntar a este repositorio o al tuyo.
