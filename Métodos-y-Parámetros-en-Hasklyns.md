# Métodos y Parámetros en Hasklyns
Definición:
•	Métodos: Funciones definidas dentro de una clase que describen las acciones o comportamientos que los objetos de esa clase pueden realizar.
•	Parámetros: Son variables especificadas en la definición de un método que aceptan valores cuando el método es llamado. Los parámetros permiten que los métodos actúen en datos específicos y sean más flexibles y reutilizables.
Sintaxis y Uso:
### 1.	Definición de Métodos:
•	Hasklyns: Emplea nombres relacionados con acciones o habilidades de personajes de videojuegos.
•	Sintaxis:
funcion <nombre_metodo>(<tipo> <parametro1>, <tipo> <parametro2>, ...) {
    // Código del método
}
•	Uso: Se utilizan para encapsular lógicas que operan sobre los datos de los objetos, ofreciendo funcionalidades específicas como calcular valores, modificar atributos o interactuar con otros objetos.
### 2.	Parámetros de Métodos:
•	Sintaxis:
<tipo> <nombre_parametro>
•	Uso: Permiten que los métodos reciban datos externos o configuraciones cuando son invocados, haciendo los métodos más dinámicos y versátiles.
Ejemplos en Python y Hasklyns:
Python (Métodos y Parámetros):
class Player:
    def __init__(self, name, level):
        self.name = name
        self.level = level

    def attack(self, target):
        print(f"{self.name} attacks {target} at level {self.level}")
Hasklyns (Usando personajes de Warcraft y Grand Theft Auto IV):
clase Jugador {
    reliquia nombre;
    nivel poder;

    constructor(reliquia nombreJugador, nivel nivelJugador) {
        nombre = nombreJugador;
        poder = nivelJugador;
    }

    accion atacar(reliquia objetivo) {
        kamehameha (nombre + " ataca a " + objetivo + " con poder de " + poder);
    }
}
### Detalles Específicos por Videojuego:
•	Warcraft (para "acción"):
•	Definición: 'acción' para definir métodos que involucran ejecución de habilidades o poderes.
•	Ejemplo en Hasklyns:
accion atacar(reliquia objetivo) {
    anunciar(nombre + " ataca a " + objetivo + " con poder de " + poder);
}
Grand Theft Auto IV (para "constructor"):
•	Definición: 'constructor' para definir el método especial que configura nuevas instancias de la clase.
•	Ejemplo en Hasklyns:
constructor(reliquia nombreJugador, nivel nivelJugador) {
    nombre = nombreJugador;
    poder = nivelJugador;
}
