# Cómo comprobar que una conversión CSV conserva los datos: guía práctica con Python

**Murat Sönmez · Desarrollador de software · 29 de diciembre de 2026**

Un conversor puede generar un archivo CSV perfectamente legible y, aun así, perder información. Un identificador con ceros iniciales puede convertirse en un número, una coma dentro de una descripción puede crear una columna adicional o una nota de varias líneas puede acabar dividida en registros diferentes. Para comprobar la calidad de una conversión, no basta con verificar que exista un archivo de salida: hay que verificar que se conserve su significado.

Esta guía presenta un ejemplo reproducible para desarrolladores que trabajan con herramientas de datos, automatizaciones y aplicaciones web. Los datos son sintéticos y no pertenecen a clientes ni al código de producción de Toolivoz.

## 1. ¿Qué significa conservar los datos?

CSV no es una base de datos tipada. Un campo puede contener una secuencia de caracteres que representa un identificador, un importe, una fecha o simplemente texto. El significado depende del contrato de la aplicación.

Por ejemplo, el identificador `00123` no es necesariamente equivalente a `123`. La celda vacía no debe convertirse silenciosamente en cero. Y `1,25` puede representar un decimal con coma en un contexto regional determinado, pero no debe interpretarse sin conocer ese contexto.

| Caso de entrada | Riesgo | Resultado esperado en una conversión textual |
| --- | --- | --- |
| Identificador `00123` | Conversión automática a entero | Mantener los ceros iniciales |
| Texto `Madrid, España` | División ingenua por comas | Un solo campo |
| Nota con salto de línea | Contar líneas como registros | Un solo registro |
| Texto con comillas | Escape incorrecto | Conservar el texto original |
| Campo vacío | Sustitución por cero o un valor ficticio | Mantener la cadena vacía |
| Texto en varios idiomas | Decodificación incorrecta | Conservar los caracteres |

No todos los cambios de bytes son pérdidas de datos. Cambiar el delimitador, la codificación admitida o la terminación de línea puede producir otro archivo válido. Para una conversión sin cambios semánticos, compare los registros decodificados y su orden, no únicamente el tamaño o el hash del archivo.

## 2. ¿Cómo leer CSV sin adivinar su estructura?

El módulo estándar `csv` de Python conoce las reglas de delimitadores y comillas. Es preferible declarar explícitamente el dialecto y la codificación en lugar de dividir cada línea con `split(",")`.

Este ejemplo es deliberadamente pequeño y trabaja con archivos de demostración. Lee los registros como cadenas y exige encabezados únicos, no vacíos, además de una cantidad coherente de columnas.

```python
import csv
from pathlib import Path

def read_table(path, delimiter=",", encoding="utf-8-sig"):
    with Path(path).open("r", encoding=encoding, newline="") as f:
        reader = csv.reader(f, delimiter=delimiter, strict=True)
        header = next(reader, None)
        if not header or any(not h for h in header):
            raise ValueError("Missing or empty column name")
        if len(set(header)) != len(header):
            raise ValueError("Duplicate column name")

        rows = []
        for index, row in enumerate(reader, start=2):
            if len(row) != len(header):
                raise ValueError(f"Record {index}: unexpected width")
            rows.append(tuple(row))
        return tuple(header), tuple(rows)

def write_table(path, table, delimiter=";", encoding="utf-8"):
    header, rows = table
    with Path(path).open("w", encoding=encoding, newline="") as f:
        writer = csv.writer(f, delimiter=delimiter,
                            quoting=csv.QUOTE_MINIMAL)
        writer.writerow(header)
        writer.writerows(rows)

def verify_roundtrip(source, target):
    original = read_table(source, delimiter=",")
    converted = read_table(target, delimiter=";")
    if converted != original:
        raise ValueError("Decoded records differ")
    return len(original[1])
```

La codificación `utf-8-sig` permite leer los ejemplos UTF-8 con o sin una marca BOM al comienzo. No es un detector universal de codificaciones. Si el origen utiliza otro juego de caracteres, hay que conocerlo, declarar el valor correcto y gestionar los errores de decodificación.

El argumento `newline=""` permite que la biblioteca gestione las terminaciones de línea, también dentro de campos delimitados por comillas. La función conserva todas las cadenas originales, sin convertir automáticamente identificadores o cantidades.

## 3. ¿Cómo probar casos que suelen provocar errores?

Guarde el bloque siguiente debajo del anterior y ejecute el archivo combinado con Python 3.12. La prueba escribe el archivo de ejemplo en un directorio temporal y no necesita acceso a internet.

```python
from tempfile import TemporaryDirectory

with TemporaryDirectory() as folder:
    root = Path(folder)
    source = root / "entrada.csv"
    target = root / "salida.csv"
    fixture = (
        ("id", "ciudad", "detalle", "cantidad"),
        (
            ("00123", "Madrid, España", 'Dice "hola"', "1,25"),
            ("00007", "İstanbul", "primera línea\nsegunda línea", ""),
            ("00008", "東京", "semicolón; válido", "0"),
        ),
    )

    write_table(source, fixture, delimiter=",", encoding="utf-8-sig")
    parsed = read_table(source)
    assert parsed == fixture
    write_table(target, parsed, delimiter=";")
    assert verify_roundtrip(source, target) == 3

    assert read_table(target, delimiter=";")[1][0][0] == "00123"

    damaged = root / "incorrecto.csv"
    damaged.write_text("id,valor\n00123\n", encoding="utf-8")
    try:
        read_table(damaged)
    except ValueError:
        pass
    else:
        raise AssertionError("Unexpected column count accepted")

    duplicate = root / "duplicado.csv"
    duplicate.write_text("id,id\n00123,7\n", encoding="utf-8")
    try:
        read_table(duplicate)
    except ValueError:
        pass
    else:
        raise AssertionError("Duplicate header accepted")

    # A syntactically valid file can still lose a leading zero.
    changed = root / "alterado.csv"
    rows = list(parsed[1])
    rows[0] = ("123", *rows[0][1:])
    write_table(changed, (parsed[0], rows), delimiter=";")
    try:
        verify_roundtrip(source, changed)
    except ValueError:
        pass
    else:
        raise AssertionError("Changed identifier was accepted")

    print("CSV: datos, Unicode, estructura y regresiones verificados.")
```

El ejemplo compara exactamente los tres registros, acepta un texto con varias líneas dentro de un campo y rechaza tanto la estructura incorrecta como una pérdida semántica en un archivo que sigue siendo legible.

## 4. ¿Qué límites tiene este ejemplo?

La función carga todos los registros en memoria. Para archivos grandes, una implementación real debería comparar los registros de forma incremental, fijar límites de tamaño y tiempo, y controlar los errores sin dejar un destino parcial que parezca correcto. La aplicación también debe definir si conserva el orden de las filas, si permite encabezados repetidos o vacíos y qué transformaciones están autorizadas.

Si el destino es una hoja de cálculo, existe otra consideración: determinados valores de texto pueden ser interpretados como expresiones por algunas aplicaciones. Una política de exportación para hojas de cálculo debe evaluar ese riesgo y explicar cualquier transformación protectora. No confunda una copia textual exacta con una exportación diseñada para abrir contenido no confiable en una hoja de cálculo.

Para importes y fechas, la validación de negocio es una fase adicional. Un tipo decimal, una escala monetaria y una convención de fecha pueden ser requisitos necesarios, pero no deben imponerse silenciosamente durante una conversión puramente textual.

## 5. ¿Qué evidencia conviene guardar?

En una herramienta web o una automatización profesional, registre la versión del conversor, el contrato de entrada y salida, el conjunto de pruebas y los resultados. Incluya errores y casos límite en la revisión. Para proteger la privacidad, utilice datos sintéticos o autorizados y no registre el contenido de archivos de usuarios sin necesidad.

Una comprobación correcta de estos ejemplos demuestra el comportamiento de este ejercicio, no la calidad de todos los conversores CSV ni de aplicaciones externas. La lección es distinguir entre un archivo válido, una transformación semánticamente correcta y una decisión de publicación respaldada por evidencia.

**Referencia técnica:** [Documentación de Python: módulo csv](https://docs.python.org/3/library/csv.html).

## Sobre el autor — Murat Sönmez

**Murat Sönmez** es desarrollador de software de Turquía y creador de Toolivoz en Sönmez Yazılım Teknolojileri. Sus áreas de interés incluyen inteligencia artificial, procesamiento de audio e imágenes, automatización y software a medida. Este artículo didáctico se ha preparado con ayuda de IA para el proyecto; los ejemplos son ilustrativos, no código de producción ni resultados de modelos desplegados.

**Sitio web y redes sociales oficiales**

- [Toolivoz](https://toolivoz.com/en/)
- Instagram: [@officialmuratsonmez](https://www.instagram.com/officialmuratsonmez/)
- YouTube: [@officialmuratsonmez](https://www.youtube.com/@officialmuratsonmez)
- Facebook: [Murat Sönmez](https://www.facebook.com/profile.php?id=100066331803062)
- Threads: [@officialmuratsonmez](https://www.threads.net/@officialmuratsonmez)
- GitHub: [muroo09](https://github.com/muroo09) · [Proyecto Toolivoz y artículos técnicos](https://github.com/muroo09/Toolivoz-Multilingual-Web-Utilities)
