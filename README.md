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
        print(f"[{i}]  | {recurso[0]:<15} | {recurso[1]:<3} | {recurso[2]:<3} | {recurso[3]:<3} | {recurso[4]:<3} | {recurso[5]:<3}")

# Módulo: Calcular total y clasificar la jornada de forma más precisa
def procesar_jornada_laboral(registro_recurso):
    nombre = registro_recurso[0]
    total_horas = sum(registro_recurso[1:])
    
    # Clasificación mejorada de 3 niveles
    if total_horas > 40:
        clasificacion = "Sobretiempo"
    elif total_horas == 40:
        clasificacion = "Horario Estándar"
    else:
        clasificacion = "Horario Incompleto"
        
    return nombre, total_horas, clasificacion

# Módulo: Generar el reporte final 
def generar_reporte():
    print(f"\n{'Recurso':<15} | {'Total Horas':<12} | {'Estado'}")
    print("-" * 45)
    for recurso in matriz_asistencia:
        nombre, total, estado = procesar_jornada_laboral(recurso)
        print(f"{nombre:<15} | {total:<12} | {estado}")

# Función auxiliar para validar que las horas estén entre 0 y 24
def solicitar_horas_validas(mensaje):
    while True:
        try:
            horas = int(input(mensaje))
            if 0 <= horas <= 24:
                return horas
            print("❌ Error: Las horas diarias deben estar entre 0 y 24.")
        except ValueError:
            print("❌ Error: Ingrese solo números enteros.")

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
            nuevo_nombre = input("Ingrese el nuevo nombre: ").strip()
            if nuevo_nombre:
                matriz_asistencia[idx][0] = nuevo_nombre
                print("✅ Nombre actualizado con éxito.")
            else:
                print("❌ El nombre no puede estar vacío.")
            
        elif opcion_edit == "2":
            dias = ["Lunes", "Martes", "Miércoles", "Jueves", "Viernes"]
            print("\nSeleccione el día a modificar:")
            for d_idx, dia in enumerate(dias):
                print(f"{d_idx + 1}. {dia}")
            
            dia_sel = int(input("Opción: "))
            if 1 <= dia_sel <= 5:
                # Usa la nueva función de validación
                nuevas_horas = solicitar_horas_validas(f"Ingrese las nuevas horas para el {dias[dia_sel-1]}: ")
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
    nombre = input("Ingrese el nombre del nuevo empleado: ").strip()
    if not nombre:
        print("❌ El nombre no puede estar vacío. Registro cancelado.")
        return
    
    nuevo_registro = [nombre]
    dias = ["Lunes", "Martes", "Miércoles", "Jueves", "Viernes"]
    
    # Pedimos las horas de cada día usando validación activa
    for dia in dias:
        horas = solicitar_horas_validas(f"Ingrese horas para el {dia}: ")
        nuevo_registro.append(horas)
    
    matriz_asistencia.append(nuevo_registro)
    print(f"✅ {nombre} ha sido registrado con éxito.")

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

