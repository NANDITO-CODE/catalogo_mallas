# catalogo_mallas

Catálogo público de mallas curriculares para la app **MiMalla**. La app descarga los JSON desde aquí la primera vez que el usuario elige una malla; después los cachea localmente.

## Estructura

```
catalogo_mallas/
├── catalog.json                   ← índice de universidades, facultades, escuelas y mallas
├── mallas/
│   ├── <universidad-id>/          ← ej. unsaac
│   │   ├── <facultad-id>/         ← ej. fieim
│   │   │   ├── <escuela>-<plan>.json
│   │   │   └── ...
│   │   └── ...
│   └── ...
└── README.md
```

- `catalog.json` — define el catálogo (1 sola universidad al inicio: UNSAAC)
- `mallas/<universidad>/<facultad>/<archivo>.json` — un JSON por malla curricular. La jerarquía
  de 3 niveles permite agregar más universidades en el futuro sin colisionar rutas ni nombres
  de facultad/escuela entre instituciones.

## ¿Quién consume este repo?

La app Flutter **MiMalla** descarga:

1. **`catalog.json`** desde `assets/` (embebido en el APK, pero apunta a este repo para URLs)
2. **Cada malla** desde `https://raw.githubusercontent.com/NANDITO-CODE/catalogo_mallas/master/mallas/<universidad>/<facultad>/<archivo>.json`

## Cómo agregar una malla nueva

1. Crear el JSON de la malla siguiendo el schema de `mallas/unsaac/fieim/ing-sistemas-2024.json` (ver ejemplo abajo)
2. Subirlo a `mallas/<universidad-id>/<facultad-id>/<escuela>-<plan>.json`
3. Editar `catalog.json` agregando la entrada en `universidades[].facultades[].escuelas[].mallas[]` con
   `filename` apuntando a la ruta del paso 2 (incluyendo el prefijo de universidad)

## Schema de una malla

```json
{
  "id": "ing-sistemas-unsaac",
  "nombre": "Ing. de Sistemas",
  "universidad": "UNSAAC",
  "facultad": "Ingeniería",
  "ciclos": 10,
  "planAnio": 2024,
  "grupos": [
    {
      "id": "eg",
      "abreviatura": "EG",
      "nombre": "Estudios Generales",
      "color": "#3E6B2E",
      "minCursos": 10,
      "minCreditos": 37
    }
  ],
  "cursos": [
    {
      "id": "eg01",
      "codigo": "MAT101",
      "abreviatura": "CAL I",
      "nombre": "Cálculo I",
      "creditos": 4,
      "grupoId": "eg",
      "ciclo": 1,
      "prerequisitos": []
    },
    {
      "id": "eg04",
      "codigo": "MAT102",
      "abreviatura": "CAL II",
      "nombre": "Cálculo II",
      "creditos": 4,
      "grupoId": "eg",
      "ciclo": 2,
      "prerequisitos": ["eg01"]
    }
  ]
}
```

### Reglas de IDs

- Cada `curso.id` debe ser único dentro de la malla (se usa como clave primaria en SQLite)
- Para evitar colisiones entre carreras, prefija con la facultad: `fcfm-mat101`, `fcef-mat101`
- Los `prerequisitos` referencian `curso.id` (no `codigo`)
- El `grupoId` referencia `grupo.id` dentro del mismo JSON

## Estructura del `catalog.json`

```json
{
  "version": 1,
  "updatedAt": "2026-07-31",
  "universidades": [
    {
      "id": "unsaac",
      "nombre": "Universidad Nacional de San Antonio Abad del Cusco",
      "codigo": "UNSAAC",
      "pais": "Perú",
      "region": "Cusco",
      "mallasBaseUrl": "https://raw.githubusercontent.com/NANDITO-CODE/catalogo_mallas/master/mallas",
      "facultades": [
        {
          "id": "fieim",
          "nombre": "Facultad de Ingeniería Eléctrica, Electrónica, Informática y Mecánica",
          "abreviatura": "FIEIM",
          "escuelas": [
            {
              "id": "ing-informatica-sistemas",
              "nombre": "Escuela Profesional de Ingeniería Informática y de Sistemas",
              "abreviatura": "IIS",
              "filial": null,
              "mallas": [
                {
                  "id": "ing-sistemas-unsaac",
                  "planAnio": 2024,
                  "filename": "unsaac/fieim/ing-sistemas-2024.json"
                }
              ]
            }
          ]
        }
      ]
    }
  ]
}
```

## Cómo probar antes de subir

```bash
# Verifica que un JSON sea válido:
curl -s https://raw.githubusercontent.com/NANDITO-CODE/catalogo_mallas/master/catalog.json | python3 -m json.tool

# Descarga una malla de prueba:
curl -O https://raw.githubusercontent.com/NANDITO-CODE/catalogo_mallas/master/mallas/unsaac/fieim/ing-sistemas-2024.json
```

## Contribuir

Los pull requests son bienvenidos. Si eres de otra universidad y quieres agregar tus mallas, edita `catalog.json` agregando una entrada nueva en `universidades[]` con su propio `mallasBaseUrl` apuntando a tu repo/carpeta.