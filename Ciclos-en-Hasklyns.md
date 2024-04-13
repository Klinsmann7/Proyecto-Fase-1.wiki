# Ciclos en Hasklyns
Definición:
Los ciclos o bucles permiten repetir una sección de código múltiples veces, ya sea mientras se cumpla una condición (while, do while) o un número determinado de veces (for). Son fundamentales en cualquier lenguaje de programación para realizar tareas repetitivas de manera eficiente.
### Sintaxis y Uso:
### 1.	Ciclo while:
•	Hasklyns: Utiliza personajes conocidos por su resistencia o persistencia.
•	Sintaxis:
<nombre_personaje>(condición) {
    // Código a repetir mientras la condición sea verdadera
}
### Uso: Utilizado cuando se necesita repetir un bloque de código mientras una condición específica sea verdadera.
### 2.	Ciclo do while:
•	Hasklyns: Emplea personajes que simbolizan un esfuerzo continuo, incluso después de un evento.
•	Sintaxis:
hacer {
    // Código a ejecutar al menos una vez y repetir mientras la condición sea verdadera
} mientras(<nombre_personaje>(condición));
•	Uso: Adecuado cuando el bloque de código necesita ejecutarse al menos una vez antes de verificar la condición.
### 3.	Ciclo for:
•	Hasklyns: Inspirado en personajes que emprenden viajes o misiones con etapas claras.
•	Sintaxis:
<nombre_personaje>(inicialización; condición; incremento) {
    // Código a repetir mientras la condición se cumpla
}
### Uso: Ideal para ciclos donde el número de iteraciones es conocido de antemano.
### Ejemplos en Python y Hasklyns:
Python (While Loop):
while health > 0:
    fight()
Hasklyns (God of War - " thor " para "while"):

thor (salud > 0) {
    combatir();
}
Python (Do While Loop): Notar que Python no tiene una estructura de do while nativa, por lo que se simula con un ciclo while.

while True:
    fight()
    if not condition:
        break
Hasklyns (Naruto - "Naruto" para "do while"):
hacer {
    combatir();
} mientras(naruto(condición));
Python (For Loop):
for i in range(10):
    print(i)
Hasklyns (Mario Bros - "Mario" para "for"):
mario (int i = 0; i < 10; i++) {
    kamehameha(i);
