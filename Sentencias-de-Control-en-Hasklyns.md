# Sentencias de Control en Hasklyns
Definición:
Las sentencias de control son estructuras en programación que alteran el flujo de ejecución del código basándose en condiciones dadas o permiten la selección entre múltiples flujos de ejecución. Son cruciales para implementar la lógica de decisión en los programas.
### Sintaxis y Uso:
### 1.	Condicional if y else:
•	Hasklyns: Utiliza nombres de personajes que representan fuerza o decisión.
•	Sintaxis:
<nombre_personaje>(condición) {
    // Código a ejecutar si la condición es verdadera
} <nombre_personaje_secundario> {
    // Código a ejecutar si la condición es falsa
}
###Uso: 
Usado para ejecutar bloques de código dependiendo de si una condición específica es verdadera o falsa.
### 2.	Estructura de control switch:
•	Hasklyns: Emplea términos que implican selección o cambio.
•	Sintaxis:
switch(<expresión>) {
    case <valor1>:
        // Código a ejecutar para valor1
        break;
    case <valor2>:
        // Código a ejecutar para valor2
        break;
    default:
        // Código a ejecutar si no se cumplen los casos anteriores
}


### Uso: 
Permite la ejecución de diferentes partes de código basadas en el valor de una variable. Útil para múltiples rutas de decisión basadas en una sola variable.
### Ejemplos en Python y Hasklyns:
Python (If-Else):
if health > 50:
    print("Keep fighting!")
else:
    print("Need healing!")
Hasklyns (God of War - Kratos para "if", Atreus para "else"):
kratos (salud > 50) {
    kamehameha("¡Continúa la lucha!");
} atreus {
    kamehameha("Necesitas curarte");
}
Python (Switch):
weapon = "sword"
if weapon == "sword":
    print("Sword selected")
elif weapon == "bow":
    print("Bow selected")
else:
    print("No weapon selected")
Hasklyns (World of Warcraft - "switch" usando el concepto de selección de arsenal):

seleccionar(arma) {
    caso "espada":
        kamehameha("Espada seleccionada");
        romper;
    caso "arco":
        kamehameha("Arco seleccionado");
        romper;
    porDefecto:
        kamehameha("Ninguna arma seleccionada");
}
