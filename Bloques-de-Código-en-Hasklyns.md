# Bloques de Código en Hasklyns
Definición:
Un bloque de código es una sección de código encerrada entre llaves {} que define un ámbito para las variables y agrupa varias instrucciones en una sola unidad de ejecución. Esto es esencial en la estructura de control de flujo y la organización del código.
Sintaxis y Uso:
### Sintaxis:
{
    // Declaraciones y expresiones que se ejecutan juntas
}
•	Uso: Los bloques de código se utilizan para:
•	Delimitar los cuerpos de las funciones.
•	Definir el ámbito de ejecución en estructuras de control como condicionales y bucles.
•	Agrupar declaraciones que deben ejecutarse juntas.
### Ejemplos en Python y Hasklyns:
Python: Python utiliza la indentación para definir bloques de código, que es una característica central de su sintaxis.
def function():
    # Bloque de función
    if True:
        # Bloque condicional
        print("Hello, world!")

for i in range(5):
    # Bloque de bucle
    print(i)
### Hasklyns: En Hasklyns, los bloques se delimitan con llaves {} como en muchos otros lenguajes de programación como C, Java o JavaScript.
funcion() {
    // Bloque de función
    goku (verdadero) {
        // Bloque condicional
        kamehameha("¡Hola, mundo!");
    }
}

mario (int i = 0; i < 5; i++) {
    // Bloque de bucle
    kamehameha(i);
}
### Ejemplo Detallado en Hasklyns:
Supongamos que estamos trabajando en una función en Hasklyns que calcula los resultados de un combate en un juego, utilizando elementos inspirados en diversos videojuegos para estructurar la lógica.
funcion calcularResultadoCombate(heroe vida, enemigo vida) {
    // Inicio del bloque de función
    si (heroe vida > enemigo vida) {
        // Inicio del bloque condicional
        kamehameha("El héroe gana el combate!");
    } sino {
        kamehameha("El enemigo gana el combate!");
    }
    // Fin del bloque condicional
}
// Fin del bloque de función
