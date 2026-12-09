# PFR-01 – Parte 1: Reglas de limpieza y validación

Dataset: `pi_movies_complete.csv` (separador `;`, 28 columnas, 3497 registros leídos).
Lenguaje: Scala 3.3.4 (compilado y probado: 39 pruebas, 0 fallas).

> No abrir el archivo completo en Excel: algunas celdas superan el límite de caracteres y se cortan, lo que daría problemas falsos.

## 1. Problemas de calidad identificados (insumo para BD-03, Tabla 7)

Se revisó el archivo columna por columna: vacíos, ceros que significan dato faltante, formatos de fecha y números, valores fuera de rango, textos cortados e ids repetidos. Los ids de ejemplo son registros reales.

| Columna | Problema | Ejemplo real (id) | Tratamiento propuesto | Función |
|---|---|---|---|---|
| Todas | Espacios de relleno (el `id` ocupa un campo de 100 caracteres) | 100 | `trim` en cada campo | `limpiarEspacios` |
| id | Ids no numéricos (fila desalineada) | 108869, 109516, 117680 | Rechazar con `Left` | `validarId` |
| id | Ids repetidos: 78 filas duplicadas (62 ids distintos) | 102051, 103851, 104041 | Conservar la primera aparición | `eliminarDuplicados` |
| budget / revenue | 0 o vacío = dato faltante (2638 y 2685 filas); valores menores a 1000 sospechosos | 100010, 100017; 114922 (250), 106417 | `None` si es menor a 1000 | `limpiarMonto` |
| runtime | 0 (104), vacío (16) y fuera de rango (más de 300 min) | 100287, 101352; 100490 (360), 138394 (464) | `Left` si está fuera de 1 a 300 | `validarRuntime` |
| vote_average | 0 cuando no hay votos (257 filas) | 100287, 101281, 101289 | `None` si `vote_count` = 0 | `limpiarPromedioVotos` |
| release_date | Vacía o con formato incorrecto (13 casos) | 118013, 124504, 139909 | `Try` de `LocalDate.parse` | `parsearFecha` |
| imdb_id | Vacío o con formato inválido | 118013 | Regex `tt` + 7 u 8 dígitos | `validarImdbId` |
| original_language | Vacío o sin código de 2 letras | 144410 | `None` si no cumple `[a-z]{2}` | `limpiarIdioma` |
| status | Texto cortado ("Post Pro", "In Produ") y vacíos (12) | 106136, 138122; vacío: 103751 | Reparar al valor completo o `None` | `normalizarStatus` |
| overview | Vacío (75) y texto cortado en 747 caracteres (156 filas) | 101352, 103301; 100272, 100830 | `Left` si está vacío o truncado | `validarOverview` |
| genres, production_*, spoken_languages, belongs_to_collection, cast, crew (JSON) | JSON cortado a mitad de objeto y comillas simples estilo Python | 100089, 101006, 105833, 105077, 100042 | Verificar estructura completa | `estructuraCompleta` |
| genres, production_companies, spoken_languages, cast (JSON) | Extraer los `name` solo si el JSON está completo | 100089 (cortado) | `Try`: `Failure` si está cortado | `extraerNombres` |
| ratings (JSON) | Lista o un solo objeto suelto (503 filas); rating fuera de 0.5 a 5.0 | 100183, 100257, 100490 | Unificar a lista y validar rango | `normalizarRatings` |
| Fila completa | Registro partido en dos líneas: cantidad de columnas incorrecta | 108869, 109516, 117680 | `Left` y apartar la fila | `validarFila` |

## 2. Funciones de limpieza y validación

15 funciones, cada una para un problema distinto, todas puras (sin `println`, sin `var` y sin estado externo; las expresiones regulares y constantes se definen dentro de cada función).

| Tipo usado | Funciones |
|---|---|
| `Option` | `limpiarMonto`, `limpiarPromedioVotos`, `limpiarIdioma`, `normalizarStatus` |
| `Either` | `validarId`, `validarRuntime`, `validarImdbId`, `validarOverview`, `normalizarRatings`, `validarFila` |
| `Try` | `parsearFecha`, `extraerNombres` |
| Columnas JSON | `estructuraCompleta`, `extraerNombres`, `normalizarRatings` |

### `ReglasLimpieza.scala`

```scala
import java.time.LocalDate
import scala.util.{Failure, Success, Try}

/** Reglas de limpieza y validación para pi_movies_complete.csv (PFR-01, Parte 1).
  * Todas las funciones son puras: no imprimen, no usan var y no dependen de estado externo.
  * Reciben el texto crudo de una celda (String) y devuelven un resultado.
  */
object ReglasLimpieza {

  // ---------------------------------------------------------------------------
  // R1. Todas las columnas: espacios de relleno
  // ---------------------------------------------------------------------------
  def limpiarEspacios(texto: String): String =
    Option(texto).map(_.trim).getOrElse("")

  // ---------------------------------------------------------------------------
  // R2. id: debe ser numérico (Either)
  // ---------------------------------------------------------------------------
  def validarId(id: String): Either[String, Long] = {
    val limpio = limpiarEspacios(id)
    if (limpio.isEmpty) Left("id vacío")
    else if (!limpio.forall(_.isDigit)) Left(s"id no numérico: '${limpio.take(30)}'")
    else limpio.toLongOption.toRight("id demasiado grande")
  }

  // ---------------------------------------------------------------------------
  // R3. id repetidos: conserva solo la primera aparición de cada id
  // ---------------------------------------------------------------------------
  def eliminarDuplicados[A](filas: List[A])(idDe: A => String): List[A] =
    filas
      .foldLeft((List.empty[A], Set.empty[String])) { case ((acumuladas, vistos), fila) =>
        val id = limpiarEspacios(idDe(fila))
        if (vistos.contains(id)) (acumuladas, vistos)
        else (fila :: acumuladas, vistos + id)
      }
      ._1
      .reverse

  // ---------------------------------------------------------------------------
  // R4. budget / revenue: 0, vacío o menor a 1000 significa dato faltante (Option)
  // ---------------------------------------------------------------------------
  def limpiarMonto(texto: String): Option[Long] =
    limpiarEspacios(texto).toLongOption.filter(_ >= 1000L)

  // ---------------------------------------------------------------------------
  // R5. runtime: 0 = faltante, y rango válido de 1 a 300 minutos (Either)
  // ---------------------------------------------------------------------------
  def validarRuntime(texto: String): Either[String, Int] =
    limpiarEspacios(texto).toIntOption match {
      case None                  => Left(s"runtime vacío o no numérico: '${limpiarEspacios(texto)}'")
      case Some(0)               => Left("runtime 0 (dato faltante)")
      case Some(m) if m < 0      => Left(s"runtime negativo: $m")
      case Some(m) if m > 300    => Left(s"runtime fuera de rango (máx. 300): $m")
      case Some(m)               => Right(m)
    }

  // ---------------------------------------------------------------------------
  // R6. vote_average: si no hay votos, el 0 no es una calificación real (Option)
  // ---------------------------------------------------------------------------
  def limpiarPromedioVotos(promedio: String, cantidadVotos: String): Option[Double] =
    for {
      n <- limpiarEspacios(cantidadVotos).toIntOption if n > 0
      p <- limpiarEspacios(promedio).toDoubleOption if p >= 0.0 && p <= 10.0
    } yield p

  // ---------------------------------------------------------------------------
  // R7. release_date: formato yyyy-MM-dd y año razonable (Try)
  // ---------------------------------------------------------------------------
  def parsearFecha(texto: String): Try[LocalDate] =
    Try(LocalDate.parse(limpiarEspacios(texto))).filter(_.getYear >= 1888)

  // ---------------------------------------------------------------------------
  // R8. imdb_id: formato tt + 7 u 8 dígitos (Either)
  // ---------------------------------------------------------------------------
  def validarImdbId(texto: String): Either[String, String] = {
    val limpio = limpiarEspacios(texto)
    if (limpio.matches("tt\\d{7,8}")) Right(limpio)
    else Left(s"imdb_id inválido o vacío: '$limpio'")
  }

  // ---------------------------------------------------------------------------
  // R9. original_language: código ISO 639-1 de 2 letras minúsculas (Option)
  // ---------------------------------------------------------------------------
  def limpiarIdioma(texto: String): Option[String] =
    Some(limpiarEspacios(texto)).filter(_.matches("[a-z]{2}"))

  // ---------------------------------------------------------------------------
  // R10. status: repara valores cortados ("Post Pro", "In Produ") (Option)
  // ---------------------------------------------------------------------------
  def normalizarStatus(texto: String): Option[String] =
    limpiarEspacios(texto) match {
      case "Released"                    => Some("Released")
      case "Rumored"                     => Some("Rumored")
      case "Planned"                     => Some("Planned")
      case "Canceled"                    => Some("Canceled")
      case "Post Pro" | "Post Production" => Some("Post Production")
      case "In Produ" | "In Production"   => Some("In Production")
      case _                             => None
    }

  // ---------------------------------------------------------------------------
  // R11. overview: vacío o texto cortado (747 caracteres sin cierre de frase) (Either)
  // ---------------------------------------------------------------------------
  def validarOverview(texto: String): Either[String, String] = {
    val limpio = limpiarEspacios(texto)
    val cierres = Set('.', '!', '?', '"', '\'', ')', '…', '”', '’')
    if (limpio.isEmpty) Left("overview vacío")
    else if (limpio.length >= 747 && !cierres.contains(limpio.last))
      Left("overview posiblemente truncado")
    else Right(limpio)
  }

  // ---------------------------------------------------------------------------
  // R12. Columnas JSON: ¿la estructura está completa? (JSON cortado a mitad de objeto)
  // Recorre el texto contando [ { y ] }, e ignorando lo que está entre comillas
  // simples o dobles (las columnas usan comillas simples estilo Python).
  // ---------------------------------------------------------------------------
  def estructuraCompleta(texto: String): Boolean = {
    val limpio = limpiarEspacios(texto)
    // Estado: (profundidad, comilla abierta, escape pendiente, sigue válido)
    val (profundidad, comilla, _, valido) =
      limpio.foldLeft((0, Option.empty[Char], false, true)) {
        case ((prof, abierta, escape, bien), c) =>
          abierta match {
            case Some(_) if escape            => (prof, abierta, false, bien)
            case Some(_) if c == '\\'         => (prof, abierta, true, bien)
            case Some(cierre) if c == cierre  => (prof, None, false, bien)
            case Some(_)                      => (prof, abierta, false, bien)
            case None if c == '\'' || c == '"' => (prof, Some(c), false, bien)
            case None if c == '[' || c == '{' => (prof + 1, None, false, bien)
            case None if c == ']' || c == '}' => (prof - 1, None, false, bien && prof - 1 >= 0)
            case None                         => (prof, None, false, bien)
          }
      }
    limpio.nonEmpty && valido && profundidad == 0 && comilla.isEmpty
  }

  // ---------------------------------------------------------------------------
  // R13. JSON (genres, production_companies, spoken_languages, cast, ...):
  // extrae los 'name' si la estructura está completa (Try)
  // ---------------------------------------------------------------------------
  def extraerNombres(json: String): Try[List[String]] = {
    val limpio = limpiarEspacios(json)
    if (!estructuraCompleta(limpio))
      Failure(new IllegalArgumentException("JSON vacío, cortado o mal formado"))
    else {
      val patron = """['"]name['"]\s*:\s*(?:'([^']*)'|"([^"]*)")""".r
      Success(
        patron
          .findAllMatchIn(limpio)
          .map(m => Option(m.group(1)).getOrElse(m.group(2)))
          .toList
      )
    }
  }

  // ---------------------------------------------------------------------------
  // R14. JSON de ratings: unifica "lista" y "objeto suelto" en una lista de
  // calificaciones y valida el rango 0.5 a 5.0 (Either)
  // ---------------------------------------------------------------------------
  def normalizarRatings(json: String): Either[String, List[Double]] = {
    val limpio = limpiarEspacios(json)
    if (limpio.isEmpty) Left("ratings vacío")
    else if (!estructuraCompleta(limpio)) Left("ratings cortado o mal formado")
    else {
      val valores = "\"rating\"\\s*:\\s*([0-9]+(?:\\.[0-9]+)?)".r
        .findAllMatchIn(limpio)
        .map(_.group(1).toDouble)
        .toList
      if (valores.isEmpty) Left("ratings sin calificaciones")
      else if (valores.exists(v => v < 0.5 || v > 5.0)) Left("rating fuera de rango 0.5 a 5.0")
      else Right(valores)
    }
  }

  // ---------------------------------------------------------------------------
  // R15. Fila completa: cantidad de columnas correcta e id numérico (Either).
  // Detecta registros partidos en dos líneas (campos desalineados).
  // ---------------------------------------------------------------------------
  def validarFila(campos: List[String], columnasEsperadas: Int): Either[String, List[String]] =
    if (campos.length != columnasEsperadas)
      Left(s"fila con ${campos.length} columnas, se esperaban $columnasEsperadas")
    else
      campos.lift(5) match { // la columna id es la sexta (índice 5)
        case None     => Left("fila sin columna id")
        case Some(id) => validarId(id).map(_ => campos.map(limpiarEspacios))
      }
}
```

## 3. Pruebas (entrada válida e inválida por función)

Los `println` están solo en el objeto de pruebas, no en las funciones de reglas.

### `PruebasReglas.scala`

```scala
import ReglasLimpieza._
import java.time.LocalDate

/** Pruebas: cada función con una entrada válida y una inválida.
  * Los ejemplos inválidos vienen de ids reales del dataset.
  */
object PruebasReglas {

  def main(args: Array[String]): Unit = {
    val filaOk  = List("False", "", "0", "[]", "", "100", "tt0120735", "en", "T", "O", "1", "p", "[]", "[]",
                       "1998-03-05", "0", "105", "[]", "Released", "", "T", "False", "7.5", "10", "[]", "[]", "[]", "[]")
    val filaMal = List("It turns out that Julian...", "0.925414", "/tZHAOsHoE8GymqT7FF1yA29NYiS.jpg")

    val pruebas: List[(String, Boolean)] = List(
      // R1
      ("R1 válida   limpiarEspacios('  100  ')", limpiarEspacios("  100  ") == "100"),
      ("R1 inválida limpiarEspacios(null)",      limpiarEspacios(null) == ""),
      // R2
      ("R2 válida   validarId('100')",           validarId("  100  ") == Right(100L)),
      ("R2 inválida validarId('1963-07-31')",    validarId("1963-07-31").isLeft),
      // R3
      ("R3 válida   sin duplicados se mantiene",
        eliminarDuplicados(List(("1", "A"), ("2", "B")))(_._1) == List(("1", "A"), ("2", "B"))),
      ("R3 inválida id 102051 repetido",
        eliminarDuplicados(List(("102051", "Unicorn City"), ("102051", "Unicorn City")))(_._1).length == 1),
      // R4
      ("R4 válida   limpiarMonto('1350000')",   limpiarMonto("1350000") == Some(1350000L)),
      ("R4 inválida limpiarMonto('0') id 100010", limpiarMonto("0").isEmpty),
      ("R4 inválida limpiarMonto('250') id 114922", limpiarMonto("250").isEmpty),
      // R5
      ("R5 válida   validarRuntime('105')",      validarRuntime("105") == Right(105)),
      ("R5 inválida validarRuntime('360') id 100490", validarRuntime("360").isLeft),
      ("R5 inválida validarRuntime('0') id 100287",   validarRuntime("0").isLeft),
      // R6
      ("R6 válida   limpiarPromedioVotos('7.5','1671')", limpiarPromedioVotos("7.5", "1671") == Some(7.5)),
      ("R6 inválida limpiarPromedioVotos('0','0') id 100287", limpiarPromedioVotos("0", "0").isEmpty),
      // R7
      ("R7 válida   parsearFecha('1998-03-05')", parsearFecha("1998-03-05").toOption.contains(LocalDate.of(1998, 3, 5))),
      ("R7 inválida parsearFecha('') id 118013", parsearFecha("").isFailure),
      ("R7 inválida parsearFecha('05/03/1998')", parsearFecha("05/03/1998").isFailure),
      // R8
      ("R8 válida   validarImdbId('tt0120735')", validarImdbId("tt0120735") == Right("tt0120735")),
      ("R8 inválida validarImdbId('') id 118013", validarImdbId("").isLeft),
      // R9
      ("R9 válida   limpiarIdioma('en')",        limpiarIdioma("en") == Some("en")),
      ("R9 inválida limpiarIdioma('') id 144410", limpiarIdioma("").isEmpty),
      // R10
      ("R10 válida   normalizarStatus('Released')", normalizarStatus("Released") == Some("Released")),
      ("R10 válida   normalizarStatus('Post Pro') id 106136", normalizarStatus("Post Pro") == Some("Post Production")),
      ("R10 inválida normalizarStatus('')",       normalizarStatus("").isEmpty),
      // R11
      ("R11 válida   validarOverview(texto completo)", validarOverview("Una película corta.") == Right("Una película corta.")),
      ("R11 inválida validarOverview('') id 101352",   validarOverview("").isLeft),
      ("R11 inválida validarOverview(747 chars sin cierre) id 100272",
        validarOverview("a" * 747).isLeft),
      // R12
      ("R12 válida   estructuraCompleta(genres completo)",
        estructuraCompleta("[{'id': 35, 'name': 'Comedy'}, {'id': 80, 'name': 'Crime'}]")),
      ("R12 válida   comilla doble con apóstrofe",
        estructuraCompleta("""[{'iso_3166_1': 'CI', 'name': "Cote d'Ivoire"}]""")),
      ("R12 inválida estructuraCompleta(genres cortado) id 100089",
        !estructuraCompleta("[{'id': 12, 'name': 'Adventure'}, {'id': 27, 'name")),
      // R13
      ("R13 válida   extraerNombres(genres)",
        extraerNombres("[{'id': 35, 'name': 'Comedy'}, {'id': 80, 'name': 'Crime'}]").toOption == Some(List("Comedy", "Crime"))),
      ("R13 válida   extraerNombres('[]') lista vacía",
        extraerNombres("[]").toOption == Some(Nil)),
      ("R13 inválida extraerNombres(cortado) id 105833",
        extraerNombres("[{'iso_639_1': 'pt', 'name': 'Português'}, {'iso_639_1': 'ja', 'name': '").isFailure),
      // R14
      ("R14 válida   normalizarRatings(lista)",
        normalizarRatings("""[{"userId":92908,"rating":2.0,"timestamp":900874462},{"userId":1,"rating":4.5,"timestamp":1}]""") == Right(List(2.0, 4.5))),
      ("R14 válida   normalizarRatings(objeto suelto) id 100183",
        normalizarRatings("""{"userId":47253,"rating":3.0,"timestamp":1377982568}""") == Right(List(3.0))),
      ("R14 inválida normalizarRatings(rating 9.0)",
        normalizarRatings("""[{"userId":1,"rating":9.0,"timestamp":1}]""").isLeft),
      ("R14 inválida normalizarRatings('')", normalizarRatings("").isLeft),
      // R15
      ("R15 válida   validarFila(28 columnas, id numérico)", validarFila(filaOk, 28).isRight),
      ("R15 inválida validarFila(registro partido) id 108869", validarFila(filaMal, 28).isLeft)
    )

    pruebas.foreach { case (nombre, ok) => println(s"${if (ok) "OK   " else "FALLA"} | $nombre") }
    val fallas = pruebas.count(!_._2)
    println(s"\nTotal: ${pruebas.length} pruebas, $fallas fallas")
  }
}
```

## 4. Cómo ejecutarlo

`build.sbt`:

```scala
name := "pfr01-reglas"
version := "0.1"
scalaVersion := "3.3.4"
```

Estructura: `ReglasLimpieza.scala` y `PruebasReglas.scala` dentro de `src/main/scala/`. Luego:

```bash
sbt "runMain PruebasReglas"
```

Salida esperada (última línea):

```text
Total: 39 pruebas, 0 fallas
```
