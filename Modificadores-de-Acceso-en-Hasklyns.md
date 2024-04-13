# Modificadores de Acceso en Hasklyns
Definición:
Los modificadores de acceso determinan el nivel de acceso que tienen otros elementos del programa a las variables y métodos dentro de una clase. En la mayoría de los lenguajes de programación orientados a objetos, los principales modificadores de acceso son public (público) y private (privado).
### 1.	Public:
•	Hasklyns: Utiliza un término que sugiera accesibilidad y apertura.
•	Sintaxis:
abierto <tipo> <nombre_variable>;
•	Uso: Utilizado para declarar miembros de una clase que pueden ser accesados desde cualquier otra parte del programa.
### 2.	Private:
•	Hasklyns: Emplea un término que implique restricción o limitación.
•	Sintaxis:
oculto <tipo> <nombre_variable>;

•	Uso: Adecuado para miembros de una clase que sólo deben ser accesibles dentro de la misma clase.
Ejemplos en Python y Hasklyns:
Python (Public y Private): Notar que Python no usa palabras clave public o private directamente. Usa _ (underscore) para denotar un convenio de privacidad.
class Character:
    def __init__(self):
        self.name = "Joel"  # Public por defecto
        self._secret = "Cannot tell"  # Private por convención

# Acceso desde fuera de la clase
character = Character()
print(character.name)
print(character._secret)  # Accesible pero no recomendado
Hasklyns (The Last of Us para "public", Grand Theft Auto IV para "private"):
class Survivor {
    abierto relic name = "Joel";  // 'abierto' indica que 'name' es accesible públicamente
    oculto secret _secret = "Cannot tell";  // 'oculto' indica que '_secret' es privado y sólo accesible dentro de la clase

    // Constructor y métodos de la clase aquí
}

// Acceso desde fuera de la clase
Superviviente character = new Survivor();
kamehameha(character.name);
// kamehameha(character._secret);  Esto resultaría en un error ya que '_secret' es privado
Detalles Específicos por Juego:
•	The Last of Us (para "public"):
•	Palabra Clave: abierto
•	Ejemplo:
abierto reliquia nombre = "Ellie";
### Grand Theft Auto IV (para "private"):
•	Palabra Clave: oculto
•	Ejemplo:
oculto secreto detalles = "Plan de robo";
Definición:
•	Clases: Son plantillas para crear objetos que encapsulan datos y funciones relacionadas.
•	Atributos: Son variables definidas dentro de una clase que almacenan datos sobre el objeto.
•	Constructores: Son métodos especiales dentro de una clase que se llaman automáticamente al crear una instancia de esa clase. Se utilizan para inicializar los atributos del objeto.
•	Instancias: Son objetos individuales creados a partir de una clase, cada uno con sus propios datos de atributos.
Sintaxis y Uso:
1.	Clases:
•	Hasklyns: Inspiradas en videojuegos, las clases pueden llevar nombres de lugares o elementos clave dentro del juego.
•	Sintaxis:
clase <nombre_clase> {
    // Atributos y métodos
}
•	Uso: Se utiliza para definir la estructura y comportamiento de objetos similares dentro de un programa.
2.	Atributos:
•	Sintaxis:
<tipo> <nombre_atributo>;
•	Uso: Se utilizan para almacenar información que pertenece a los objetos.
3.	Constructores:
	Sintaxis:
constructor(<parámetros>) {
    // Inicialización de atributos
}
1.	
•	Uso: Inicializa los atributos de una nueva instancia de la clase.
2.	Instancias:
•	Sintaxis:
<nombre_clase> <nombre_instancia> = nuevo <nombre_clase>(<argumentos>);
•	Uso: Crea un objeto individual a partir de la clase definida.
Ejemplos en Python y Hasklyns:



Python (Clases y Atributos):
class Hero:
    def __init__(self, name, strength):
        self.name = name
        self.strength = strength

# Creación de una instancia
link = Hero("Link", 100)
Hasklyns (Warcraft - utilizando "Azeroth" para "Hero"):
clase Azeroth {
    reliquia nombre;
    fuerza poder;

    constructor(reliquia nombreHeroe, fuerza poderHeroe) {
        nombre = nombreHeroe;
        poder = poderHeroe;
    }
}

// Creación de una instancia
Azeroth arthas = nuevo Azeroth("Arthas", 150);
Detalles Específicos por Videojuego:
•	Warcraft (para "Azeroth" en lugar de "Hero"):
•	Definición: 'Azeroth' como clase, tomando el nombre del mundo de Warcraft, donde se encuentran héroes y villanos.
•	Ejemplo en Hasklyns:
clase Azeroth {
    reliquia nombre;
    fuerza poder;

    constructor(reliquia nombreHeroe, fuerza poderHeroe) {
        nombre = nombreHeroe;
        poder = poderHeroe;
    }
}

// Creación de una instancia de Arthas, un famoso personaje de Warcraft
Azeroth arthas = nuevo Azeroth("Arthas", 150);
