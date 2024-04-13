# Ejemplo de Codigo Python
class Inventory:
    # Constructor de la clase
    def __init__(self):
        self.items = {}  # Diccionario para almacenar ítems
        self.total_value = 0  # Valor total del inventario

    # Método para añadir ítems al inventario
    def add_item(self, item, quantity, price):
        if item in self.items:
            self.items[item]['quantity'] += quantity  # Añade a la cantidad existente
        else:
            self.items[item] = {'quantity': quantity, 'price': price}  # Crea nuevo ítem
        self.total_value += quantity * price  # Actualiza el valor total

    # Método para remover ítems del inventario
    def remove_item(self, item, quantity):
        if item in self.items and self.items[item]['quantity'] >= quantity:
            self.items[item]['quantity'] -= quantity  # Reduce la cantidad
            self.total_value -= quantity * self.items[item]['price']  # Ajusta el valor total
            if self.items[item]['quantity'] == 0:
                del self.items[item]  # Elimina ítem si la cantidad es 0

    # Método para mostrar el inventario
    def display_inventory(self):
        for item, details in self.items.items():
            print(f"{item}: {details['quantity']} units, ${details['price']} each")
        print(f"Total Inventory Value: ${self.total_value}")

# Creación de la instancia y uso de métodos
inventory = Inventory()
inventory.add_item("Sword", 2, 150)
inventory.add_item("Shield", 1, 100)
inventory.remove_item("Sword", 1)
inventory.display_inventory()
