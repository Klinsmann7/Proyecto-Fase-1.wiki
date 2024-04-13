# Alcances de Variables en Hasklyns
Definición:
El alcance de una variable define la región del código donde una variable es accesible. En programación, los alcances típicos son local, donde la variable es accesible sólo dentro de un bloque de código o función específica, y global, donde la variable es accesible desde cualquier parte del programa.
Sintaxis y Uso:
### 1.	Variables Locales:
•	Hasklyns: Utilizamos términos que sugieren una limitación o un contexto específico.
•	Sintaxis:
// Dentro de una función o bloque de código
<tipo> <nombre_variable> = <valor_inicial>;
•	Uso: Usadas para operaciones dentro de una función o bloque específico, no accesibles fuera de este.
### 2.	Variables Globales:
•	Hasklyns: Empleamos palabras que indican amplitud o universalidad.
•	Sintaxis:
global <tipo> <nombre_variable> = <valor_inicial>;
•	Uso: Declaradas fuera de cualquier función o bloque, accesibles desde cualquier parte del programa.
### Ejemplos en Python y Hasklyns:

Python (Variables Locales y Globales):
global_var = "Available everywhere"

def function():
    local_var = "Available only here"
    print(global_var)
    print(local_var)

function()
print(global_var)
print(local_var) # This would raise an error because local_var is not accessible here.
Hasklyns (Usando el universo de Warcraft y Grand Theft Auto IV):
global reliquia mundo = "Azeroth"; // 'reliquia' para una variable global del tipo string

funcion batalla() {
    local arma espada = "Excalibur"; // 'arma' como tipo local para una variable dentro de una función
    kamehameha (mundo); // Accede a la variable global
    kamehameha (espada); // Accede a la variable local
}

batalla();
kamehameha (mundo); // Funciona bien
// kamehameha (espada); // Esto generaría un error, 'espada' no es accesible aquí.

Detalles Específicos por Videojuego:
•	Warcraft (para "global" y "local"):
•	Definición de 'global': 'reliquia' para indicar variables que son tesoros accesibles universalmente.
•	Definición de 'local': 'arma' para denotar objetos que solo son útiles en contextos específicos de batalla.
•	Ejemplo en Hasklyns:
global reliquia mundo = "Azeroth"; // Accesible universalmente

funcion batalla() {
    local arma espada = "Excalibur"; // Solo accesible dentro de 'batalla'
    anunciar(mundo);
    anunciar(espada);
}
