# B2 - Proyecto Integrador Avance 1: Reglas y funciones de limpieza y validación
# PFR-01 – Parte 1: Reglas de limpieza y validación

Dataset: `pi_movies_complete.csv` (separador `;`, 28 columnas). El archivo tiene 3,499 líneas de datos; un lector CSV que respeta las comillas lo lee como **3,497 filas**, porque 2 overviews (ids 110671 y 2805) contienen un salto de línea entre comillas. De esas 3,497 filas, **3,480 están completas** (28 columnas) y **17 son líneas de 7 registros partidos** (cada uno quedó en 2 o 3 líneas).
Lenguaje: Scala 3.3.x (compilado y probado con 3.3.4: 49 pruebas, 0 fallas). Entorno: Scala 3.3.8, sbt 1.12.15, JDK Temurin, IntelliJ IDEA.

> No abrir el archivo completo en Excel: algunas celdas superan el límite de caracteres y se cortan, lo que daría problemas falsos.

## 1. Problemas de calidad (BD-03, Tabla 7)

### 1.1 Problemas identificados por el equipo

Las cifras son aproximadas y se contrastaron con el CSV. Se calcularon sobre las 3,497 filas (por eso los porcentajes usan 3,497 como base). En el problema 5, las filas con `adult` distinto de True/False son 10: las 10 líneas sueltas de los registros partidos. Donde el resultado cambia según se incluyan o no las 17 líneas partidas, se indica también el valor en las 3,480 filas completas:

| Dato | Todas las filas (3,497) | Solo filas completas (3,480) |
|---|---|---|
| `belongs_to_collection` vacío | 3,085 | 3,075 |
| `homepage` vacío | 2,941 | 2,929 |
| `tagline` vacío | 1,885 | 1,868 |
| `cast` vacío o ausente | 189 | 172 |

| N.º | Atributo | Tipo de problema | Ejemplo | N.º aprox. de registros | Tratamiento propuesto | Función |
|---|---|---|---|---|---|---|
| 1 | belongs_to_collection | Alta proporción de valores vacíos/nulos | `[]`, `""`, `None` | 3,085 (88.2%) | Validar con `Option`; `[]` o `""` se mapean a `None` | `textoOpcional` |
| 2 | ratings | Violación de la 1FN | `[{"userId":68664,"rating":2.5,"timestamp":...}, ...]` | 3,480 (99.5% de filas con datos) | `flatMap`: 1 fila del CSV se transforma en N filas de calificaciones | `aplanarRatings`, `aplanarTodas` |
| 3 | cast / crew | Nulos anidados dentro del JSON | `"profile_path": None`, `"gender": 0` | `cast`: ~189 registros son `[]`/`None` o no existen (172 en filas completas); `crew`: 42 vacíos en filas completas; muchos objetos con campos faltantes | Filtrar objetos sin `id` válido y usar `"desconocido"` si falta el nombre | `extraerPersonas` |
| 4 | homepage / tagline | Datos faltantes masivos | `""` | homepage: 2,941 (84.1%); tagline: 1,885 (53.9%) | No es un error: `None` y no fallar | `textoOpcional` |
| 5 | adult (y otras) | Desplazamiento de columnas | `True`, `False`, `A mansion perched on a Cycladic rock.` | 10 registros | Si `adult` no es `True` o `False`, fila corrupta (`Either`) | `validarAdult`, `validarFila` |

### 1.2 Problemas adicionales encontrados al revisar el dataset

Ids de ejemplo verificados contra el CSV.

| Columna | Problema | Ejemplo real (id) | Tratamiento propuesto | Función |
|---|---|---|---|---|
| Todas | Espacios de relleno (el `id` ocupa un campo de 100 caracteres) | 100 | `trim` en cada campo | `limpiarEspacios` |
| id | Ids no numéricos: 7 registros partidos en 2 o 3 líneas (17 líneas en total); en la columna `id` de la segunda línea aparece una fecha | `1963-07-31`, `2012-06-12`, `1986-04-27` (registros 108869, 109516, 117680) | Rechazar con `Left` | `validarId`, `validarFila` |
| id | Ids repetidos: 78 filas duplicadas (62 ids distintos) | 102051, 103851, 104041 | Conservar la primera aparición | `eliminarDuplicados` |
| budget / revenue | 0 o vacío = dato faltante (budget 2638 filas, revenue 2685); valores menores a 1000 sospechosos (11 en budget y 12 en revenue) | 100010, 100017; budget 250 (114922); revenue 15 (106417) | `None` si es menor a 1000 | `limpiarMonto` |
| runtime | 0 (104 filas), vacío (9 filas completas; 16 contando las 7 líneas cortadas) y más de 300 min (10 filas) | 100287, 101352; 100490 (360), 138394 (464) | `Left` si está fuera de 1 a 300 | `validarRuntime` |
| vote_average | 0 en 257 filas: 246 sin votos y 11 con un solo voto | 100287, 101281, 101289 (sin votos); 111570 (1 voto) | `None` si `vote_count` = 0 (las 11 filas con un voto conservan el 0.0) | `limpiarPromedioVotos` |
| release_date | Vacía: 6 filas completas (13 contando las 7 líneas cortadas); no hay fechas con formato incorrecto | 118013, 126140, 139909 | `Try` de `LocalDate.parse` | `parsearFecha` |
| imdb_id | Vacío (1 fila) | 118013 | Regex `tt` + 7 u 8 dígitos | `validarImdbId` |
| original_language | Vacío (1 fila) | 144410 | `None` si no cumple `[a-z]{2}` | `limpiarIdioma` |
| status | Texto cortado: "Post Pro" (5), "In Produ" (1); vacíos (5 filas completas; 12 contando las 7 líneas cortadas) | 106136, 138122; vacío: 103751 | Reparar al valor completo o `None` | `normalizarStatus` |
| overview | Vacío (75 filas) y cortado: 138 filas miden exactamente 747 caracteres (156 con 740 o más) | 101352, 103301; 100272, 100830 | `Left` si está vacío o truncado | `validarOverview` |
| genres, production_*, spoken_languages, belongs_to_collection, cast, crew, keywords | JSON cortado a mitad de objeto (29, 1, 35, 43, 73, 37, 3 y 1 filas respectivamente) y comillas simples estilo Python | 100089 (genres), 101006 (production_countries), 105833 (spoken_languages), 105077 (belongs_to_collection), 100042 (cast) | Verificar estructura completa antes de leer | `estructuraCompleta`, `extraerNombres` |
| ratings | Una lista o un solo objeto suelto (503 filas); ausentes en las 7 líneas cortadas (0 vacíos en filas completas) | 100183, 100257, 100490 | Unificar y validar rango 0.5 a 5.0 | `normalizarRatings` |

## 2. Funciones de limpieza y validación

19 funciones (más `aplanarTodas`, auxiliar), cada una para un problema distinto, todas puras: sin `println`, sin `var` y sin estado externo. Las expresiones regulares y constantes se definen dentro de cada función.

| Tipo usado | Funciones |
|---|---|
| `Option` | `limpiarMonto`, `limpiarPromedioVotos`, `limpiarIdioma`, `normalizarStatus`, `textoOpcional` |
| `Either` | `validarId`, `validarRuntime`, `validarImdbId`, `validarOverview`, `normalizarRatings`, `validarFila`, `validarAdult`, `aplanarRatings` |
| `Try` | `parsearFecha`, `extraerNombres`, `extraerPersonas` |
| Columnas JSON | `estructuraCompleta`, `extraerNombres`, `normalizarRatings`, `aplanarRatings`, `extraerPersonas` |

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

  // ---------------------------------------------------------------------------
  // R16. belongs_to_collection / homepage / tagline: vacíos masivos (Option).
  // "", "[]" o "None" significan "sin dato": se mapean a None y no es un error.
  // ---------------------------------------------------------------------------
  def textoOpcional(texto: String): Option[String] =
    Some(limpiarEspacios(texto)).filterNot(valor => Set("", "[]", "None").contains(valor))

  // ---------------------------------------------------------------------------
  // R17. adult: solo "True" o "False"; cualquier otro texto indica desplazamiento
  // de columnas y la fila se marca como corrupta (Either)
  // ---------------------------------------------------------------------------
  def validarAdult(texto: String): Either[String, Boolean] =
    limpiarEspacios(texto) match {
      case "True"  => Right(true)
      case "False" => Right(false)
      case otro    => Left(s"adult inválido (posible desplazamiento de columnas): '${otro.take(30)}'")
    }

  // ---------------------------------------------------------------------------
  // R18. ratings (1FN): una fila con N calificaciones se convierte en N filas.
  // Usa flatMap para que cada objeto del JSON sea una fila de la tabla de calificaciones.
  // ---------------------------------------------------------------------------
  case class Calificacion(idPelicula: Long, userId: Long, rating: Double, timestamp: Long)

  def aplanarRatings(idPelicula: String, json: String): Either[String, List[Calificacion]] = {
    val limpio = limpiarEspacios(json)
    if (limpio.isEmpty) Left("ratings vacío")
    else if (!estructuraCompleta(limpio)) Left("ratings cortado o mal formado")
    else
      validarId(idPelicula).map { idPeli =>
        def campo(objeto: String, nombre: String): Option[String] =
          ("\"" + nombre + "\"\\s*:\\s*([0-9.]+)").r.findFirstMatchIn(objeto).map(_.group(1))
        """\{[^{}]*\}""".r.findAllIn(limpio).toList.flatMap { objeto =>
          for {
            usuario <- campo(objeto, "userId").flatMap(_.toLongOption)
            nota    <- campo(objeto, "rating").flatMap(_.toDoubleOption)
            tiempo  <- campo(objeto, "timestamp").flatMap(_.toLongOption)
          } yield Calificacion(idPeli, usuario, nota, tiempo)
        }
      }
  }

  // Aplica aplanarRatings a varias filas (idPelicula, ratings) y junta todo en una sola lista
  def aplanarTodas(filas: List[(String, String)]): List[Calificacion] =
    filas.flatMap { case (id, json) => aplanarRatings(id, json).getOrElse(Nil) }

  // ---------------------------------------------------------------------------
  // R19. cast / crew: objetos con campos faltantes (profile_path None, gender 0, ...).
  // Descarta los objetos sin id válido y usa "desconocido" si falta el nombre (Try)
  // ---------------------------------------------------------------------------
  case class Persona(id: Long, nombre: String)

  def extraerPersonas(json: String): Try[List[Persona]] = {
    val limpio = limpiarEspacios(json)
    if (!estructuraCompleta(limpio))
      Failure(new IllegalArgumentException("JSON vacío, cortado o mal formado"))
    else {
      val idRx     = """'id'\s*:\s*(\d+)""".r
      val nombreRx = """'name'\s*:\s*(?:'([^']*)'|"([^"]*)")""".r
      Success(
        """\{[^{}]*\}""".r.findAllIn(limpio).toList.flatMap { objeto =>
          idRx.findFirstMatchIn(objeto).flatMap(m => m.group(1).toLongOption).map { id =>
            val nombre = nombreRx
              .findFirstMatchIn(objeto)
              .flatMap(m => Option(m.group(1)).orElse(Option(m.group(2))))
              .map(_.trim)
              .filter(_.nonEmpty)
              .getOrElse("desconocido")
            Persona(id, nombre)
          }
        }
      )
    }
  }
}
```

## 3. Pruebas (entrada válida e inválida por función)

Todas las entradas son celdas copiadas de `pi_movies_complete.csv` (con el id de la película en el nombre de cada prueba), sin valores inventados. Los `println` están solo en el objeto de pruebas, no en las funciones de reglas.

### `PruebasReglas.scala`

```scala
import ReglasLimpieza._
import java.time.LocalDate

/** Pruebas: cada función con una entrada válida y una inválida.
  * Las entradas son celdas reales de pi_movies_complete.csv.
  */
object PruebasReglas {

  def main(args: Array[String]): Unit = {
    // Los valores de entrada son celdas copiadas del CSV (sin el relleno de espacios,
    // salvo R1 y R2, que usan el valor crudo con relleno). Hay una por cada función
    // válida e inválida; el id de la película va en el nombre de la prueba.
    val idMalo = """1963-07-31""" // id del registro partido (en realidad es una fecha)
    val filaValida = List(
      """False""",
      """""",
      """0""",
      """[]""",
      """""",
      """173341""",
      """tt0079763""",
      """en""",
      """Punk in London""",
      """A contemporary documentary covering the Great British punk rock explosion of 1977.""",
      """0.118539""",
      """/qPsfqJfBemO7W2f2sX91TuqRob6.jpg""",
      """[]""",
      """[]""",
      """1977-12-02""",
      """0""",
      """111""",
      """[]""",
      """Released""",
      """""",
      """Punk in London""",
      """False""",
      """7.5""",
      """2""",
      """[]""",
      """[]""",
      """[]""",
      """[{"userId":248894,"rating":3.5,"timestamp":1498503193},{"userId":48706,"rating":2.0,"timestamp":1495995491}]"""
    ) // fila completa de la película 173341 (28 columnas)
    val filaPartida = List(
      """It turns out that Julian pulled off a real estate scam and took off with the money. Carrie is obsessed with her brother. Her jealousy of Lily pushes her to discover the shady land deal for herself and she does everything she can to wreck their marriage.""",
      """0.925414""",
      """/tZHAOsHoE8GymqT7FF1yA29NYiS.jpg""",
      """[{'name': 'The Mirisch Corporation', 'id': 219}, {'name': 'Meadway-Claude Productions Company', 'id': 13993}]""",
      """[{'iso_3166_1': 'US', 'name': 'United States of America'}]""",
      """1963-07-31""",
      """0""",
      """90""",
      """[{'iso_639_1': 'en', 'name': 'English'}]""",
      """Released""",
      """Toys in the Attic Plays With Fire!""",
      """Toys in the Attic""",
      """False""",
      """7.5""",
      """2""",
      """[]""",
      """[{'cast_id': 4, 'character': 'Julian Berniers', 'credit_id': '52fe4aa5c3a36847f81da2df', 'gender': 2, 'id': 4299, 'name': 'Dean Martin', 'order': 0, 'profile_path': '/jSKT0dtqCaCFccga7bweuwYXQI8.jpg'}, {'cast_id': 5, 'character': 'Carrie Berniers', 'credit_id': '52fe4aa5c3a36847f81da2e3', 'gender': 1, 'id': 41283, 'name': 'Geraldine Page', 'order': 1, 'profile_path': '/zyGpaCsHZUJRUyFUJNlTQ6dBs6F.jpg'}, {'cast_id': 6, 'character': 'Lily Prine Berniers', 'credit_id': '52fe4aa5c3a36847f81da2e7', 'gender': 1, 'id': 21876, 'name': 'Yvette Mimieux', 'order': 2, 'profile_path': '/si2xHsf2wwHsT7OQXXm6AGrdDJ9.jpg'}, {'cast_id': 7, 'character': 'Anna Berniers', 'credit_id': '52fe4aa5c3a36847f81da2eb', 'gender': 1, 'id': 13325, 'name': 'Wendy Hiller', 'order': 3, 'profile_path': '/tJoIGdsqvjx01Cz3akTr7kaETa5.jpg'}, {'cast_id': 8, 'character': 'Albertine Prine', 'credit_id': '52fe4aa5c3a36847f81da2ef', 'gender': 1, 'id': 20124, 'name': 'Gene Tierney', 'order': 4, 'profile_path': '/vaIZ0zvgf9yru5etvxlDwkcpUdf.jpg'}, {'cast_id': 9, 'character': 'Charlotte Warkins', 'credit_id': '52fe4aa5c3a36847f81da2f3', 'gender': 1, 'id': 87039, 'name': 'Nan Martin', 'order': 5, 'profile_path': '/cN7wHsog96Vv3vihOplo4xYRxnH.jpg'}, {'cast_id': 10, 'character': 'Cyrus Warkins', 'credit_id': '52fe4aa5c3a36847f81da2f7', 'gender': 2, 'id': 3640, 'name': 'Larry Gates', 'order': 6, 'profile_path': '/ldSjOmthzI5gl1cgSXzUMSTsVEN.jpg'}, {'cast_id': 11, 'character': 'Henry Simpson', 'credit_id': '52fe4aa5c3a36847f81da2fb', 'gender': 2, 'id': 19217, 'name': 'Frank Silvera', 'order': 7, 'profile_path': '/d44sP5M05M1NGsLrtha0X1xs6LU.jpg'}, {'cast_id': 12, 'character': 'Gus, Handyman', 'credit_id': '52fe4aa5c3a36847f81da2ff', 'gender': 2, 'id': 140584, 'name': 'Charles Lampkin', 'order': 8, 'profile_path': None}]""",
      """[{'credit_id': '55c76b9b92514105d200240b', 'department': 'Production', 'gender': 2, 'id': 1263, 'job': 'Casting', 'name': 'Lynn Stalmaster', 'profile_path': '/rhyzo2qgsGAXIpGTN5OabbZU95U.jpg'}, {'credit_id': '52fe4aa5c3a36847f81da2db', 'department': 'Writing', 'gender': 2, 'id': 3638, 'job': 'Writer', 'name': 'James Poe', 'profile_path': None}, {'credit_id': '52fe4aa5c3a36847f81da2cf', 'department': 'Directing', 'gender': 2, 'id': 9577, 'job': 'Director', 'name': 'George Roy Hill', 'profile_path': '/p2CQkWZo3AXFPQ9gussyEC3BEPh.jpg'}, {'credit_id': '55c76b7792514105cc0023a8', 'department': 'Camera', 'gender': 2, 'id': 14431, 'job': 'Director of Photography', 'name': 'Joseph F. Biroc', 'profile_path': None}, {'credit_id': '55c76b5492514105c60024ba', 'department': 'Production', 'gender': 2, 'id': 14523, 'job': 'Producer', 'name': 'Walter Mirisch', 'profile_path': '/vo1wXRoFhrD9qtarvvchZkcOKyX.jpg'}, {'credit_id': '55c76b66c3a3682496002509', 'department': 'Sound', 'gender': 2, 'id': 16748, 'job': 'Music', 'name': 'George Duning', 'profile_path': None}, {'credit_id': '55c76b89c3a368249600250d', 'department': 'Editing', 'gender': 2, 'id': 30259, 'job': 'Editor', 'name': 'Stuart Gilmore', 'profile_path': None}, {'credit_id': '52fe4aa5c3a36847f81da2d5', 'department': 'Writing', 'gender': 1, 'id': 85692, 'job': 'Theatre Play', 'name': 'Lillian Hellman', 'profile_path': None}]""",
      """[{"userId":251197,"rating":1.0,"timestamp":1391675766},{"userId":128539,"rating":4.5,"timestamp":1452359571},{"userId":65876,"rating":1.0,"timestamp":1393122005}]"""
    ) // línea suelta del registro partido (película 108869)

    val pruebas: List[(String, Boolean)] = List(
      // R1
      ("R1 válida   limpiarEspacios(id 100 con relleno)", limpiarEspacios("""100                                                                                                 """) == "100"),
      ("R1 inválida limpiarEspacios(celda vacía con relleno)", limpiarEspacios("""                                                                                                                                                               """) == ""),
      // R2
      ("R2 válida   validarId(id 100)", validarId("""100                                                                                                 """) == Right(100L)),
      ("R2 inválida validarId(id del registro partido)", validarId(idMalo).isLeft),
      // R3
      ("R3 válida   ids distintos (100 y 100010) se mantienen",
        eliminarDuplicados(List(("100", "Lock, Stock and Two Smoking Barrels"), ("100010", "Flight Command")))(_._1).length == 2),
      ("R3 inválida id 102051 repetido",
        eliminarDuplicados(List(("102051", "Unicorn City"), ("102051", "Unicorn City")))(_._1).length == 1),
      // R4
      ("R4 válida   limpiarMonto(budget id 100)", limpiarMonto("""1350000""") == Some(1350000L)),
      ("R4 inválida limpiarMonto(budget 0, id 100010)", limpiarMonto("""0""").isEmpty),
      ("R4 inválida limpiarMonto(budget 250, id 114922)", limpiarMonto("""250""").isEmpty),
      // R5
      ("R5 válida   validarRuntime(id 100)", validarRuntime("""105""") == Right(105)),
      ("R5 inválida validarRuntime(id 100490, 360 min)", validarRuntime("""360""").isLeft),
      ("R5 inválida validarRuntime(id 100287, 0 min)", validarRuntime("""0""").isLeft),
      // R6
      ("R6 válida   limpiarPromedioVotos(id 100)", limpiarPromedioVotos("""7.5""", """1671""") == Some(7.5)),
      ("R6 inválida limpiarPromedioVotos(id 100287, sin votos)", limpiarPromedioVotos("""0""", """0""").isEmpty),
      // R7
      ("R7 válida   parsearFecha(id 100)", parsearFecha("""1998-03-05""").toOption.contains(LocalDate.of(1998, 3, 5))),
      ("R7 inválida parsearFecha(id 118013, vacía)", parsearFecha("""""").isFailure),
      // R8
      ("R8 válida   validarImdbId(id 100)", validarImdbId("""tt0120735""") == Right("""tt0120735""")),
      ("R8 inválida validarImdbId(id 118013, vacío)", validarImdbId("""""").isLeft),
      // R9
      ("R9 válida   limpiarIdioma(id 100)", limpiarIdioma("""en""") == Some("""en""")),
      ("R9 inválida limpiarIdioma(id 144410, vacío)", limpiarIdioma("""""").isEmpty),
      // R10
      ("R10 válida   normalizarStatus(id 100)", normalizarStatus("""Released""") == Some("""Released""")),
      ("R10 válida   normalizarStatus(id 106136, cortado)", normalizarStatus("""Post Pro""") == Some("Post Production")),
      ("R10 inválida normalizarStatus(id 103751, vacío)", normalizarStatus("""""").isEmpty),
      // R11
      ("R11 válida   validarOverview(id 100)", validarOverview("""A card sharp and his unwillingly-enlisted friends need to make a lot of cash quick after losing a sketchy poker match. To do this they decide to pull a heist on a small-time gang who happen to be operating out of the flat next door.""") == Right("""A card sharp and his unwillingly-enlisted friends need to make a lot of cash quick after losing a sketchy poker match. To do this they decide to pull a heist on a small-time gang who happen to be operating out of the flat next door.""")),
      ("R11 inválida validarOverview(id 101352, vacío)", validarOverview("""""").isLeft),
      ("R11 inválida validarOverview(id 100272, cortado)", validarOverview("""Lonely pensioner, Harold Gimble, has become the first man to suffer from a new neurological disease that is slowly turning him into a zombie-like state. Harold’s hermit-like existence is shaken up when a vivacious nurse, Penny Rudge, is sent along to alleviate his stiffness. Her ‘special’ massage techniques work a treat on Harold and they become close friends.  Harold agrees to trial a possible cure for the disease at a private institute, and the initial results are excellent. But the following day he’s in an even worse state than before, and after Penny accidentally overhears the doctor’s dire prognosis for Harold she decides to sneak him away the next morning.  Word soon gets out, and before long a small group of bloodthirsty thugs are""").isLeft),
      // R12
      ("R12 válida   estructuraCompleta(genres id 100)", estructuraCompleta("""[{'id': 35, 'name': 'Comedy'}, {'id': 80, 'name': 'Crime'}]""")),
      ("R12 válida   estructuraCompleta(production_countries id 168742)", estructuraCompleta("""[{'iso_3166_1': 'AU', 'name': 'Australia'}, {'iso_3166_1': 'LA', 'name': "Lao People's Democratic Republic"}, {'iso_3166_1': 'TH', 'name': 'Thailand'}]""")),
      ("R12 inválida estructuraCompleta(genres id 100089, cortado)", !estructuraCompleta("""[{'id': 12, 'name': 'Adventure'}, {'id': 27, 'name': 'Horror'}, {'id': 28, 'name': 'Action'}, {'id': 53, 'name': 'Thriller'}, {'id': 878, 'name': 'Science Fiction'}""")),
      // R13
      ("R13 válida   extraerNombres(genres id 100)", extraerNombres("""[{'id': 35, 'name': 'Comedy'}, {'id': 80, 'name': 'Crime'}]""").toOption == Some(List("Comedy", "Crime"))),
      ("R13 válida   extraerNombres(genres id 100085, '[]')", extraerNombres("""[]""").toOption == Some(Nil)),
      ("R13 inválida extraerNombres(spoken_languages id 105833, cortado)", extraerNombres("""[{'iso_639_1': 'pt', 'name': 'Português'}, {'iso_639_1': 'en', 'name': 'English'}, {'iso_639_1': 'ja', 'name': '日本語'}, {'iso_639_1': 'es', 'name': 'Español'}, {'""").isFailure),
      // R14
      ("R14 válida   normalizarRatings(lista, id 110447)", normalizarRatings("""[{"userId":741,"rating":4.0,"timestamp":1397236262},{"userId":45811,"rating":3.5,"timestamp":1455251735}]""") == Right(List(4.0, 3.5))),
      ("R14 válida   normalizarRatings(objeto suelto, id 100183)", normalizarRatings("""{"userId":47253,"rating":3.0,"timestamp":1377982568}""") == Right(List(3.0))),
      ("R14 inválida normalizarRatings(id 108869, vacío)", normalizarRatings("""""").isLeft),
      // R15
      ("R15 válida   validarFila(película 173341, 28 columnas)", validarFila(filaValida, 28).isRight),
      ("R15 inválida validarFila(registro partido, película 108869)", validarFila(filaPartida, 28).isLeft),
      // R16
      ("R16 válida   textoOpcional(belongs_to_collection id 100042)", textoOpcional("""{'id': 96665, 'name': 'Dumb and Dumber Collection', 'poster_path': '/fdB86tl7SKIBWZzm0CbrYjOdE1K.jpg', 'backdrop_path': '/saUnj5K6buVafDfLfTozDH2eqdC.jpg'}""") == Some("""{'id': 96665, 'name': 'Dumb and Dumber Collection', 'poster_path': '/fdB86tl7SKIBWZzm0CbrYjOdE1K.jpg', 'backdrop_path': '/saUnj5K6buVafDfLfTozDH2eqdC.jpg'}""")),
      ("R16 válida   textoOpcional(homepage id 100)", textoOpcional("""http://www.universalstudiosentertainment.com/lock-stock""") == Some("""http://www.universalstudiosentertainment.com/lock-stock""")),
      ("R16 inválida textoOpcional(belongs_to_collection id 100, vacío)", textoOpcional("""""").isEmpty),
      ("R16 inválida textoOpcional(tagline id 100017, vacío)", textoOpcional("""""").isEmpty),
      // R17
      ("R17 válida   validarAdult(id 100, False)", validarAdult("""False""") == Right(false)),
      ("R17 válida   validarAdult(id 169158, True)", validarAdult("""True""") == Right(true)),
      ("R17 inválida validarAdult(registro partido, película 108869)", validarAdult("""It turns out that Julian pulled off a real estate scam and took off with the money. Carrie is obsessed with her brother. Her jealousy of Lily pushes her to discover the shady land deal for herself and she does everything she can to wreck their marriage.""").isLeft),
      // R18
      ("R18 válida   aplanarRatings(id 110447, 2 calificaciones)",
        aplanarRatings("""110447""", """[{"userId":741,"rating":4.0,"timestamp":1397236262},{"userId":45811,"rating":3.5,"timestamp":1455251735}]""") == Right(List(Calificacion(110447L, 741L, 4.0, 1397236262L), Calificacion(110447L, 45811L, 3.5, 1455251735L))) ),
      ("R18 válida   aplanarTodas(ids 110447 y 108869) junta las filas válidas",
        aplanarTodas(List(("""110447""", """[{"userId":741,"rating":4.0,"timestamp":1397236262},{"userId":45811,"rating":3.5,"timestamp":1455251735}]"""), ("""108869""", """"""))).length == 2),
      ("R18 inválida aplanarRatings(id 108869, vacío)", aplanarRatings("""108869""", """""").isLeft),
      // R19
      ("R19 válida   extraerPersonas(cast id 173433, profile_path None y gender 0)",
        extraerPersonas("""[{'cast_id': 1, 'character': '', 'credit_id': '52fe4d32c3a36847f82540a1', 'gender': 0, 'id': 1156681, 'name': 'Jack Beers', 'order': 0, 'profile_path': None}]""").toOption == Some(List(Persona(1156681L, "Jack Beers")))),
      ("R19 inválida extraerPersonas(cast id 108869, vacío)", extraerPersonas("""""").isFailure)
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
scalaVersion := "3.3.8"
```

`project/build.properties`:

```properties
sbt.version=1.12.15
```

Estructura: `ReglasLimpieza.scala` y `PruebasReglas.scala` dentro de `src/main/scala/`.

En IntelliJ: abrir la carpeta del proyecto como proyecto sbt, esperar a que cargue, abrir `PruebasReglas.scala` y pulsar el triángulo verde junto a `main`. También se puede desde la terminal:

```bash
sbt "runMain PruebasReglas"
```

Salida esperada (última línea):

```text
Total: 49 pruebas, 0 fallas
```
