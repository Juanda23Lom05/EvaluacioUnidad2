val participantes = mutableListOf<String>()
val puntos = mutableListOf<MutableList<Int>>()

fun main() {
    var continuar = true
    while (continuar) {
        mostrarMenu()
        val opcion = readlnOrNull()?.trim() ?: ""

        when (opcion) {
            "1" -> registrarParticipante()
            "2" -> registrarPuntos()
            "3" -> consultarParticipante()
            "4" -> {}
            "5" -> {
                println("\nFinalizando el sistema del torneo.")
                continuar = false
            }
            else -> println("\nOpción no válida. Por favor, seleccione una opción del 1 al 5.")
        }
    }
}

fun mostrarMenu() {
    println("""
        
        --- MENÚ DEL TORNEO ---
        1. Registrar Participante
        2. Registrar Puntos
        3. Consultar Participante
        4. Mostrar Estadísticas del torneo 
        5. Salir
        Elige una opción: 
    """.trimIndent())
}

fun registrarParticipante() {
    print("\nNombre del participante: ")
    val nombre = readlnOrNull()?.trim() ?: ""

    if (nombre.isEmpty()) {
        println("Error: El nombre no puede estar vacío.")
    } else if (existeParticipante(nombre)) {
        println("Error: El participante '$nombre' ya está registrado.")
    } else {
        participantes.add(nombre)
        puntos.add(mutableListOf())
        println("Participante '$nombre' registrado con éxito.")
    }
}

fun registrarPuntos() {
    if (participantes.isEmpty()) {
        println("\nNo hay participantes registrados.")
        return
    }

    println("\nParticipantes Registrados")
    for (participante in participantes) {
        println("- $participante")
    }

    print("\nIngrese el nombre del participante al que desea agregar puntos: ")
    val nombre = readlnOrNull()?.trim() ?: ""
    val indice = obtenerParticipante(nombre)

    if (indice == -1) {
        println("Error: El participante no existe.")
        return
    }

    print("Ingrese la cantidad de puntos a registrar: ")
    val puntosNuevos = readlnOrNull()?.toIntOrNull() ?: 0

    if (puntosNuevos > 0) {
        puntos[indice].add(puntosNuevos)
        println("Se agregaron $puntosNuevos puntos al participante '${participantes[indice]}'.")
    } else {
        println("Error: Los puntos deben ser un número mayor a cero.")
    }
}

fun consultarParticipante() {
    if (participantes.isEmpty()) {
        println("\nNo hay participantes registrados.")
        return
    }

    print("\nIngrese el nombre del participante a consultar: ")
    val nombre = readlnOrNull()?.trim() ?: ""
    val indice = obtenerParticipante(nombre)

    if (indice != -1) {
        val puntosDelParticipante = puntos[indice]
        var totalPuntos = 0

        for (punto in puntosDelParticipante) {
            totalPuntos += punto
        }

        val categoriaObtenida = obtenerCategoria(totalPuntos)

        println("\n--- Información del Participante ---")
        println("Nombre: ${participantes[indice]}")
        println("Total de puntos acumulados: $totalPuntos")
        println("Categoría obtenida: $categoriaObtenida")
    } else {
        println("Error: El participante no existe.")
    }
}

fun existeParticipante(nombre: String): Boolean {
    for (participante in participantes) {
        if (participante.equals(nombre, ignoreCase = true)) {
            return true
        }
    }
    return false
}

fun obtenerParticipante(nombre: String): Int {
    for (i in 0 until participantes.size) {
        if (participantes[i].equals(nombre, ignoreCase = true)) {
            return i
        }
    }
    return -1
}

fun obtenerCategoria(totalPuntos: Int): String {
    return when {
        totalPuntos >= 1000 -> "Leyenda"
        totalPuntos in 500..999 -> "Experto"
        totalPuntos in 200..499 -> "Competidor"
        else -> "Novato"
    }
}
