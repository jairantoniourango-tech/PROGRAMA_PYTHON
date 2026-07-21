# PROGRAMA_PYTHON
CODIGO EJERCICIO PYTHON
# 1. Matriz inicial con 4 recursos (se expande automáticamente)
matriz_asistencia = [
    ["Ana Gómez", 8, 9, 8, 9, 8],
    ["Carlos Pérez", 8, 8, 8, 8, 8],
    ["María López", 9, 10, 9, 9, 8],
    ["Juan Torres", 6, 7, 8, 6, 6]
]

# Módulo: Muestra la tabla de datos actuales con sus índices
def mostrar_matriz():
    print(f"\n{' ID':<4} | {'Recurso':<15} | Lun | Mar | Mié | Jue | Vie")
    print("-" * 50)
    for i, recurso in enumerate(matriz_asistencia):
        print(f"[{i}]  | {recurso[0]:<15} | {recurso[1]}   | {recurso[2]}   | {recurso[3]}   | {recurso[4]}   | {recurso[5]}")

# Módulo: Calcular total y clasificar la jornada
def procesar_jornada_laboral(registro_recurso):
    nombre = registro_recurso[0]
    total_horas = sum(registro_recurso[1:])  # Slicing: toma desde el índice 1 en adelante
    clasificacion = "Sobretiempo" if total_horas > 40 else "Horario Estándar"
    return nombre, total_horas, clasificacion

# Módulo: Generar el reporte final 
def generar_reporte():
    print(f"\n{'Recurso':<15} | {'Total Horas':<12} | {'Estado'}")
    print("-" * 45)
    for recurso in matriz_asistencia:
        nombre, total, estado = procesar_jornada_laboral(recurso)
        print(f"{nombre:<15} | {total:<12} | {estado}")

# Módulo: Lógica para editar nombres y horas
def editar_recurso():
    mostrar_matriz()
    try:
        idx = int(input("\nIngrese el ID del recurso que desea editar: "))
        if idx < 0 or idx >= len(matriz_asistencia):
            print("❌ ID no válido.")
            return
        
        print("\n--- Opciones de Edición ---")
        print("1. Editar Nombre")
        print("2. Editar Horas de un día")
        opcion_edit = input("Seleccione una opción: ")
        
        if opcion_edit == "1":
            nuevo_nombre = input("Ingrese el nuevo nombre: ")
            matriz_asistencia[idx][0] = nuevo_nombre
            print("✅ Nombre actualizado con éxito.")
            
        elif opcion_edit == "2":
            dias = ["Lunes", "Martes", "Miércoles", "Jueves", "Viernes"]
            print("\nSeleccione el día a modificar:")
            for d_idx, dia in enumerate(dias):
                print(f"{d_idx + 1}. {dia}")
            
            dia_sel = int(input("Opción: "))
            if 1 <= dia_sel <= 5:
                nuevas_horas = int(input(f"Ingrese las nuevas horas para el {dias[dia_sel-1]}: "))
                matriz_asistencia[idx][dia_sel] = nuevas_horas
                print("✅ Horas actualizadas con éxito.")
            else:
                print("❌ Día no válido.")
        else:
            print("❌ Opción inválida.")
    except ValueError:
        print("❌ Error: Ingrese solo números válidos.")

# Módulo: Agregar un nuevo recurso a la matriz
def agregar_recurso():
    print("\n--- Registrar Nuevo Recurso ---")
    nombre = input("Ingrese el nombre del nuevo empleado: ")
    
    # Creamos la lista inicial solo con el nombre (posición 0)
    nuevo_registro = [nombre]
    dias = ["Lunes", "Martes", "Miércoles", "Jueves", "Viernes"]
    
    try:
        # Pedimos las horas de cada día usando un bucle
        for dia in dias:
            horas = int(input(f"Ingrese horas para el {dia}: "))
            nuevo_registro.append(horas)
        
        # Agregamos la sublista completa del nuevo empleado a la matriz principal
        matriz_asistencia.append(nuevo_registro)
        print(f"✅ {nombre} ha sido registrado con éxito.")
        
    except ValueError:
        print("❌ Error: Ingrese solo números válidos para las horas. Registro cancelado.")

# --- MENÚ PRINCIPAL ---
while True:
    print("\n=================================")
    print("      SISTEMA DE ASISTENCIA      ")
    print("=================================")
    print("1. Mostrar recursos y horas actuales")
    print("2. Editar nombre o cantidad de horas")
    print("3. Calcular totales y generar reporte")
    print("4. Agregar nuevo empleado")
    print("5. Salir")
    
    opcion = input("Seleccione una opción (1-5): ")
    
    if opcion == "1":
        mostrar_matriz()
    elif opcion == "2":
        editar_recurso()
    elif opcion == "3":
        generar_reporte()
    elif opcion == "4":
        agregar_recurso()
    elif opcion == "5":
        print("¡Sistema cerrado!")
        break
    else:
        print("❌ Opción no válida. Intente de nuevo.")
