# Programa: Gestión básica de estudiantes

# Lista de estudiantes con sus notas
estudiantes = [
    {"nombre": "Ana", "notas": [8, 9, 10]},
    {"nombre": "Luis", "notas": [6, 7, 5]},
    {"nombre": "María", "notas": [9, 8, 9]},
    {"nombre": "Pedro", "notas": [5, 6, 4]},
]

# Función para calcular el promedio
def calcular_promedio(notas):
    return sum(notas) / len(notas)

# Función para determinar si aprueba o reprueba
def estado_estudiante(promedio):
    if promedio >= 7:
        return "Aprobado"
    else:
        return "Reprobado"

# Mostrar información de cada estudiante
print("=== Sistema de Gestión de Estudiantes ===\n")

for estudiante in estudiantes:
    promedio = calcular_promedio(estudiante["notas"])
    estado = estado_estudiante(promedio)
    print(f"Estudiante: {estudiante['nombre']}")
    print(f"Notas: {estudiante['notas']}")
    print(f"Promedio: {promedio:.2f}")
    print(f"Estado: {estado}\n")

# Mostrar resumen general
promedios = [calcular_promedio(e["notas"]) for e in estudiantes]
promedio_general = sum(promedios) / len(promedios)
print(f"Promedio general del grupo: {promedio_general:.2f}")

# Mostrar quién tiene el mejor promedio
mejor_estudiante = max(estudiantes, key=lambda e: calcular_promedio(e["notas"]))
print(f"El mejor promedio es de {mejor_estudiante['nombre']} ({calcular_promedio(mejor_estudiante['notas']):.2f})")


