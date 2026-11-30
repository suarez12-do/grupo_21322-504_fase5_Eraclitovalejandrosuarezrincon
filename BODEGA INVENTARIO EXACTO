# #NOMBRE:ERACLITO ALEJANDRO SUAREZ RINCON 
#CODIGO:213022_504
#PROGRAMA:JUGUETERIA MUNDO MAGICO 
#CODIGO:AUTORIA PROPIA 
# BODEGA INVENTARIO EXACTO 
inventario = [
    [101, "Arroz", 10, 20],
    [102, "Azucar", 15, 15],
    [103, "Aceite", 5, 12],
    [104, "Leche", 8, 10],
    [105, "Cafe", 20, 25]
]

# Funcion para calcular la cantidad a pedir
def calcular_reabastecimiento(stock_actual, stock_minimo):
    if stock_actual < stock_minimo:
        cantidad_pedir = stock_minimo - stock_actual
    else:
        cantidad_pedir = 0

    return cantidad_pedir


# Mostrar los articulos que necesitan reabastecimiento
print("LISTA DE REABASTECIMIENTO")
print("------------------------")

for articulo in inventario:
    codigo = articulo[0]
    nombre = articulo[1]
    stock_actual = articulo[2]
    stock_minimo = articulo[3]

    cantidad = calcular_reabastecimiento(
        stock_actual, stock_minimo
    )

    if cantidad > 0:
        print(nombre, "- Cantidad a pedir:", cantidad)
