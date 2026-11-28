# ine

Consulta desde el terminal las estadísticas oficiales del INE (Instituto Nacional
de Estadística) usando su API pública Tempus. Sin claves, sin registro y sin
dependencias.

El INE publica 166 operaciones estadísticas (IPC, EPA, padrón, PIB, natalidad,
salarios…) con miles de tablas. Esta herramienta sirve para encontrar la
operación, llegar a la tabla, ver qué variables la desglosan y sacar el último
dato, la variación y el histórico de un periodo, en texto, JSON o CSV.

## Requisitos

- Python 3.9 o superior. Nada más: usa solo la biblioteca estándar.
- Conexión a internet.

## Instalación

```sh
git clone https://github.com/paoloacx/ine-cli.git
cd ine-cli
./ine --help
```

Para tenerlo en el PATH:

```sh
cp ine ~/.local/bin/ine
chmod +x ~/.local/bin/ine
```

También funciona sin instalación, descargando el fichero `ine` y dándole permisos
de ejecución.

## Comandos

### `ine buscar TEXTO`

Busca operaciones estadísticas por nombre, código o descripción. No distingue
acentos ni mayúsculas.

```sh
$ ine buscar "precios de consumo"
3 operaciones; para ver sus tablas: ine tablas <id>
id   código  nombre
314  EPF     Encuesta de Presupuestos Familiares (EPF)
25   IPC     Índice de Precios de Consumo (IPC)
18   IPCA    Índice de Precios de Consumo Armonizado (IPCA)
```

El identificador que se usa después es el de la primera columna. También se
acepta el código, así que `ine tablas IPC` y `ine tablas 25` valen lo mismo.

### `ine tablas OPERACION`

Lista las tablas de una operación, con su id y el año desde el que hay datos.

```sh
$ ine tablas IPC | head -4
Índice de Precios de Consumo (IPC) — operación 25
   id  desde  nombre
24077   1961  Índice general nacional. Series desde enero de 1961
24080   1993  Índice nacionales de grupos ECOICOP. Series desde enero de 1993
35083   2017  Índices nacionales: Componentes para el análisis de la COVID-19
```

### `ine variables TABLA`

Muestra por qué variables se puede filtrar una tabla y cuántos valores tiene cada
una.

```sh
$ ine variables 76136
tabla 76136: 3 variables
    id  valores  variable
155612       20  Comunidades y Ciudades Autónomas
155613       14  Grupos ECOICOP ver.2
155614        4  Tipo de dato
```

### `ine valores TABLA VARIABLE`

Lista los valores de una variable. La variable se puede indicar por nombre o por
id.

```sh
$ ine valores 76136 "Tipo de dato"
tabla 76136, variable Tipo de dato (155614): 4 valores
para filtrar: ine ultimo <tabla> --donde "Tipo de dato=<valor>"
id  codigo  valor
83  0       Índice
84  1       Variación mensual
74  2       Variación anual
87  5       Variación en lo que va de año
```

### `ine ultimo TABLA|SERIE`

Con una serie (una cadena de letras y números), da el último dato y el anterior:

```sh
$ ine ultimo IPC290751
IPC290751 — Nacional. Índice general. Índice.

  Último dato        2026-10-01   105,651  (Índice)
  Periodo anterior   2026-09-01   104,978   +0,673 (+0,64 %)
```

Con una tabla (un número), da el último dato de todas sus series en una sola
petición:

```sh
$ ine ultimo 24077
tabla 24077: 1 series
periodo más reciente: 2026-10-01
serie                                           periodo    valor  variación        %
IPC290751 Nacional. Índice general. Índice.  2026-10-01  105,651     +0,673  +0,64 %
```

Si la tabla mezcla tipos de dato, se añade una columna que lo indica:

```sh
$ ine ultimo 76125 --limite 3
tabla 76125: 56 series
periodo más reciente: 2026-11-01
mostrando 3 de 56 series
serie                                                      periodo    valor  unidad        tipo  variación          %
IPC290751 Nacional. Índice general. Índice.             2026-10-01  105,651  Índice  Definitivo     +0,673    +0,64 %
IPC290752 Nacional. Índice general. Variación mensual.  2026-11-01     -0,6   Tasas      Avance     -1,200  -200,00 %
IPC290750 Nacional. Índice general. Variación anual.    2026-11-01      4,1   Tasas      Avance     -0,800   -16,33 %
```

#### Filtrar por variables: `--donde`

`--donde` se puede repetir y acepta el nombre de la variable y el del valor. Los
nombres se resuelven contra la propia tabla, así que no hay que memorizar ids.

```sh
$ ine ultimo 76141 --donde "Provincias=Madrid" --donde "Tipo de dato=Índice" \
    --donde "Grupos ECOICOP ver.2=Índice general"
tabla 76141: 1 series, filtrada
periodo más reciente: 2026-10-01
serie                                         periodo    valor  variación        %
IPC307256 Madrid. Índice general. Índice.  2026-10-01  106,385     +0,636  +0,60 %
```

Con tablas grandes sirve para quedarse con lo que interesa:

```sh
$ ine ultimo 76136 --donde "Grupos ECOICOP ver.2=Índice general" \
    --donde "Tipo de dato=Variación anual" --limite 4
tabla 76136: 20 series, filtrada
periodo más reciente: 2026-11-01
mostrando 4 de 20 series
serie                                                        periodo  valor        tipo  variación         %
IPC290750 Nacional. Índice general. Variación anual.      2026-11-01    4,1      Avance     -0,800  -16,33 %
IPC293659 Andalucía. Índice general. Variación anual.     2026-10-01    4,4  Definitivo     -0,300   -6,38 %
IPC293715 Aragón. Índice general. Variación anual.        2026-10-01    4,5  Definitivo     +0,100   +2,27 %
IPC293771 Asturias, Principado de. Índice general. Vari…  2026-10-01    4,7  Definitivo     +0,200   +4,44 %
```

#### Consultar un periodo concreto: `--desde` y `--hasta`

Ambas aceptan `2020-01-01` o `20200101`. El resultado es el último dato dentro de
la ventana y su variación respecto al periodo inmediatamente anterior dentro de
esa misma ventana.

```sh
$ ine ultimo IPC290750 --desde 2020-01-01 --hasta 2021-12-31
IPC290750 — Nacional. Índice general. Variación anual.

  Último dato        2021-12-01   6,5  (Tasas)
  Periodo anterior   2021-11-01   5,5   +1,000 (+18,18 %)
```

## `--json` y `--csv`

Los cinco comandos aceptan `--json` o `--csv`. En texto la salida va pensada para
leerse; en JSON y CSV van los mismos campos en todas las filas, sin recortar
nombres.

```sh
$ ine ultimo IPC290751 --json
[
  {
    "serie": "IPC290751",
    "nombre": "Nacional. Índice general. Índice.",
    "periodo": "2026-10-01",
    "valor": 105.651,
    "unidad": "Índice",
    "tipo": "Definitivo",
    "periodo_anterior": "2026-09-01",
    "valor_anterior": 104.978,
    "variacion": 0.6730000000000018,
    "variacion_pct": 0.64,
    "secreto": false
  }
]
```

```sh
$ ine ultimo 76125 --limite 2 --csv
serie,nombre,periodo,valor,unidad,tipo,periodo_anterior,valor_anterior,variacion,variacion_pct,secreto
IPC290751,Nacional. Índice general. Índice.,2026-10-01,105.651,Índice,Definitivo,2026-09-01,104.978,0.6730000000000018,0.64,False
IPC290752,Nacional. Índice general. Variación mensual.,2026-11-01,-0.6,Tasas,Avance,2026-10-01,0.6,-1.2,-200.0,False
```

Con `--json` y `--csv` los avisos no se mezclan con los datos: el resultado sale
por la salida estándar y los mensajes por la de errores, así que se puede
redirigir sin miedo.

`--limite N` recorta el número de filas. Sin `--limite`, o con `--limite 0`, salen
todas.

## Códigos de salida

| Código | Significado |
| --- | --- |
| 0 | Bien |
| 1 | La consulta fue válida pero no hay resultados |
| 2 | Error de uso, de red o de la API |
| 130 | Interrumpido con Ctrl-C |

## Qué hay detrás

Todo sale de la API Tempus del INE
(`https://servicios.ine.es/wstempus/js/ES`), que no necesita autenticación. La
herramienta usa cinco puntos de esa API: `OPERACIONES_DISPONIBLES`,
`TABLAS_OPERACION`, `GRUPOS_TABLA`, `VALORES_GRUPOSTABLA` y `DATOS_TABLA` /
`DATOS_SERIE`.

Detalles de la API que condicionan el código:

- **`nult` no es fiable en `DATOS_TABLA`.** Pide N periodos y devuelve menos: en
  la tabla 24077, `nult=1` no devuelve nada, `nult=2` devuelve uno y `nult=13`
  devuelve doce. Por eso las tablas se piden con cuatro periodos y se usan los dos
  últimos de cada serie; las series sueltas van a `DATOS_SERIE`, donde `nult` sí
  es exacto.
- **El filtro `tv` se repite** (`&tv=a&tv=b`). Unido por comas la API responde
  HTTP 500.
- **Las fechas vienen de dos formas.** Con `det=2` y `tip=A` llegan en ISO con el
  desfase de Madrid; en las respuestas escuetas llegan en milisegundos de
  medianoche local. Se aceptan las dos.
- **El orden cambia según el endpoint**: `DATOS_SERIE` devuelve de más antiguo a
  más reciente y `DATOS_TABLA` al revés. Se ordena siempre antes de usar.
- **Una serie inexistente devuelve HTTP 500**, no 404, y se traduce a un mensaje
  claro.
- **`det=2` es lo que da los nombres**: unidad, escala, tipo de dato ("Definitivo",
  "Avance") y periodo ("M10", "T3"). Sin eso solo llegan números internos.

## Limitaciones

- Los datos son los que publique el INE en el momento de la consulta. No hay
  caché ni copia local.
- La API no ofrece un catálogo de tipos de dato. Se muestran los nombres que
  vienen en la respuesta; si un día aparece un código nuevo sin nombre, se verá
  como `tipo N`.
- Las tablas con muchas series se piden de una vez, pero el INE puede tardar unos
  segundos y devolver varios megas.
- No hay búsqueda por municipio ni por texto libre dentro de una tabla: para eso
  están `variables`, `valores` y `--donde`.

## Licencia

GNU General Public License v3.0. El texto completo está en [LICENSE](LICENSE).
