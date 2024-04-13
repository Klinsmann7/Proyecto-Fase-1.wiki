# Enumeraciones en Hasklyns
### Definición:
Una enumeración es un tipo de datos especial que consiste en un conjunto de constantes nombradas. En la programación, las enumeraciones son utilizadas para definir variables que pueden tener un conjunto restringido de valores posibles, lo que ayuda a mejorar la legibilidad del código y a reducir errores relacionados con valores inválidos.
### Sintaxis y Uso:
•	Hasklyns:
•	Sintaxis:
enumeracion <nombre_enumeracion> {
    <opcion1>,
    <opcion2>,
    <opcion3>,
    ...
}
•	
### Uso: 
Las enumeraciones se utilizan para definir un tipo que puede tomar uno de los varios posibles valores predefinidos. Son útiles para manejar opciones fijas, como estados, configuraciones, tipos de ítems en un juego, etc.
Ejemplos en Python y Hasklyns:
Python (Enumeraciones):
from enum import Enum

class WeaponType(Enum):
    SWORD = 1
    SHIELD = 2
    BOW = 3

# Uso de la enumeración
weapon = WeaponType.SWORD
print("Selected weapon:", weapon.name)
Hasklyns (Usando el universo de "The Elder Scrolls" para la inspiración):

enumeracion TipoArma {
    ESPADA,
    ESCUDO,
    ARCO
}

// Creación de una variable de tipo enumerado
TipoArma arma = TipoArma.ESPADA;
anunciar("Arma seleccionada: " + arma);
Ejemplo Detallado en Hasklyns:
Imaginemos que estamos trabajando en un RPG donde los jugadores pueden elegir entre diferentes tipos de armas, y queremos utilizar enumeraciones para manejar estas opciones.
Contexto de Juego: "The Elder Scrolls"
•	Definición de Enumeración:
•	Palabra Clave: enumeracion
•	Ejemplo en Hasklyns:
enumeracion TipoArma {
    ESPADA,   // Ideal para combate cuerpo a cuerpo
    ESCUDO,   // Ofrece defensa adicional
    ARCO      // Perfecto para ataques a distancia
}
Uso de la Enumeración:
•	### Cómo usarlo: Las enumeraciones son ideales para definir tipos que representan colecciones de constantes relacionadas y para asegurar que las variables solo contengan valores válidos dentro de esas constantes.
•	### Ejemplo en Hasklyns:
TipoArma armaSeleccionada = TipoArma.ARCO;
anunciar("Arma seleccionada: " + armaSeleccionada);
