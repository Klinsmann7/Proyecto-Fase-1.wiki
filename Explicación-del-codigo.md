# Explicación del codigo
Los códigos tanto en Python como en Hasklyns son ejemplos de cómo se podría implementar un sistema de inventario básico en un programa. Aquí está la explicación detallada de lo que hace cada parte del código y cómo funcionan en conjunto:
Funcionalidades del Código
1.	Clase de Inventario (Inventory en Python, Almacen en Hasklyns):
•	Constructor (__init__ en Python, constructor en Hasklyns):
•	Este método inicializa la clase creando un diccionario vacío (items en Python, objetos en Hasklyns) para almacenar los objetos del inventario.
•	Establece el total_value o valorTotal a cero, que representará el valor monetario total de todos los ítems en el inventario.
2.	Método para Agregar Ítems (add_item en Python, agregarObjeto en Hasklyns):
•	Este método acepta tres parámetros: el nombre del ítem (item o objeto), la cantidad del ítem (quantity o cantidad), y el precio por unidad del ítem (price o precio).
•	Funcionamiento:
•	Si el ítem ya existe en el inventario (verificado por item in self.items en Python y objeto en objetos en Hasklyns), simplemente incrementa la cantidad existente del ítem en el inventario.
•	Si el ítem no existe, crea una nueva entrada en el diccionario del inventario para ese ítem con la cantidad y precio proporcionados.
•	Independientemente de si el ítem es nuevo o ya existente, el método actualiza el total_value o valorTotal agregando el valor del ítem añadido (cantidad multiplicada por el precio).
3.	Método para Mostrar el Inventario (display_inventory en Python, mostrarAlmacen en Hasklyns):
•	Este método no toma parámetros y se utiliza para imprimir todos los ítems en el inventario junto con sus detalles (cantidad y precio por unidad).
•	Funcionamiento:
•	Itera sobre cada ítem en el diccionario del inventario.
•	Utiliza la función print en Python o kamehameha en Hasklyns para mostrar cada ítem con su cantidad y precio.
•	Finalmente, muestra el valor total del inventario.
Ejecución de Métodos en la Instancia de la Clase
•	Se crea una instancia de la clase Inventory o Almacen.
•	Se utilizan los métodos de esta instancia para:
•	Agregar varios ítems al inventario, como espadas y escudos, con cantidades y precios específicos.
•	Mostrar todo el inventario después de las adiciones para verificar los detalles y el valor total acumulado.
