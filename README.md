# Fase_5_Evaluaci-n_Final_Valentina_Escalante
# Nombre: Valentina Escalante Ante
# Grupo: 213022A_2204 643
# Programa: Ingeniería en Inteligencia Artificial y Ciencias De Datos
# Código Fuente: autoría propia


"""Problema 3: control de inventario y reabastecimiento.
 
Calcula cuánto pedir para que cada artículo alcance su stock mínimo.
El usuario puede consultar/agregar artículos desde un menú.
"""
 
# ============================================================
# 1. CONSTANTES: posiciones de los datos dentro de cada fila
# ============================================================
POS_CODIGO = 0
POS_NOMBRE = 1
POS_STOCK_ACTUAL = 2
POS_STOCK_MINIMO = 3
CANTIDAD_CERO = 0
LINEA = "=" * 50
 
# ============================================================
# 2. MATRIZ INICIAL: cada fila es un artículo
# Formato: [código, nombre, stock actual, stock mínimo]
# ============================================================
inventario = [
    ["A001", "Cuaderno", 10, 25],
    ["A002", "Lapicero", 50, 40],
    ["A003", "Borrador", 5, 15],
    ["A004", "Regla", 30, 30],
    ["A005", "Marcador", 8, 20],
]
 
 
def leer_texto(mensaje):
    """Pide texto y repite la pregunta si el dato está vacío."""
    while True:
        texto = input(mensaje).strip()
        if texto != "":
            return texto
        print("Error: este dato no puede quedar vacío.")
 
 
def leer_entero(mensaje):
    """Pide un número entero igual o mayor que cero."""
    while True:
        dato = input(mensaje).strip()
        try:
            numero = int(dato)
            if numero >= 0:
                return numero
            print("Error: escribe un número entero de 0 en adelante.")
        except ValueError:
            print("Error: escribe un número entero de 0 en adelante.")
 
 
def calcular_cantidad_a_pedir(stock_actual, stock_minimo):
    """Devuelve las unidades faltantes, o cero si el stock es suficiente."""
    if stock_actual < stock_minimo:
        cantidad = stock_minimo - stock_actual
    else:
        cantidad = CANTIDAD_CERO
    return cantidad
 
 
def codigo_existe(lista_inventario, codigo):
    """Indica si el código ya está registrado (sin distinguir mayúsculas)."""
    for articulo in lista_inventario:
        if articulo[POS_CODIGO].upper() == codigo.upper():
            return True
    return False
 
 
def agregar_articulo(lista_inventario):
    """Solicita los datos de un artículo y lo añade a la matriz."""
    print("\nAGREGAR ARTÍCULO")
    while True:
        codigo = leer_texto("Código: ").upper()
        if not codigo_existe(lista_inventario, codigo):
            break
        print("Ese código ya existe. Ingresa uno diferente.")
 
    nombre = leer_texto("Nombre: ")
    stock_actual = leer_entero("Stock actual: ")
    stock_minimo = leer_entero("Stock mínimo requerido: ")
 
    nuevo_articulo = [codigo, nombre, stock_actual, stock_minimo]
    lista_inventario.append(nuevo_articulo)
    print("Artículo agregado correctamente.")
 
 
def mostrar_inventario(lista_inventario):
    """Muestra todos los artículos registrados."""
    print("\nINVENTARIO ACTUAL")
    print(LINEA)
    print(f"{'Código':<12}{'Artículo':<22}{'Stock':>8}{'Mínimo':>8}")
    print(LINEA)
    for articulo in lista_inventario:
        codigo = articulo[POS_CODIGO]
        nombre = articulo[POS_NOMBRE]
        stock_actual = articulo[POS_STOCK_ACTUAL]
        stock_minimo = articulo[POS_STOCK_MINIMO]
        print(f"{codigo:<12}{nombre:<22}{stock_actual:>8}{stock_minimo:>8}")
 
 
def mostrar_reporte(lista_inventario):
    """Calcula y muestra el pedido sugerido y sus totales."""
    total_unidades = 0
    articulos_a_pedir = 0
 
    print("\nREPORTE DE REABASTECIMIENTO")
    print(LINEA)
    print(f"{'Artículo':<25}{'Cantidad a pedir':>20}")
    print(LINEA)
 
    for articulo in lista_inventario:
        nombre = articulo[POS_NOMBRE]
        stock_actual = articulo[POS_STOCK_ACTUAL]
        stock_minimo = articulo[POS_STOCK_MINIMO]
        cantidad_pedir = calcular_cantidad_a_pedir(
            stock_actual, stock_minimo
        )
        print(f"{nombre:<25}{cantidad_pedir:>20}")
        total_unidades = total_unidades + cantidad_pedir
        if cantidad_pedir > CANTIDAD_CERO:
            articulos_a_pedir = articulos_a_pedir + 1
 
    print(LINEA)
    print("Artículos a reabastecer:", articulos_a_pedir)
    print("Total de unidades a solicitar:", total_unidades)
 
 
def mostrar_menu():
    """Muestra las opciones disponibles."""
    print("\nMENÚ DE INVENTARIO")
    print("1. Agregar artículo")
    print("2. Mostrar inventario")
    print("3. Mostrar reporte de reabastecimiento")
    print("4. Salir")
 
 
def main():
    """Controla el menú hasta que el usuario elige salir."""
    opcion = ""
    while opcion != "4":
        mostrar_menu()
        opcion = input("Elige una opción (1 a 4): ").strip()
 
        if opcion == "1":
            agregar_articulo(inventario)
        elif opcion == "2":
            mostrar_inventario(inventario)
        elif opcion == "3":
            mostrar_reporte(inventario)
        elif opcion == "4":
            print("Programa finalizado.")
        else:
            print("Opción no válida. Elige 1, 2, 3 o 4.")
 
 
# Esta condición permite importar las funciones sin iniciar el menú.
if __name__ == "__main__":
    main()
