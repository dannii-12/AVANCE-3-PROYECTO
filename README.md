# AVANCE-3-PROYECTO
CODIGO ACTUALIZADO

==================== LISTAS ====================

lista_cursos = ["Algoritmos", "Precalculo", "Contabilidad 2,", "Algebra Lineal", "Matematica Discreta"]
lista_notas  = [70,62,88,74,97]

==================== MENÚ ====================

def mostrar_menu():
    print(
==================== MENÚ ====================
        1. Agregar curso
        2. Mostrar cursos
        3. Mostrar notas
        4. calcular promedio de cursos
        5. Mostrar total de cursos aprobados y reprobados
        6. Buscar curso 
        7. Asignar nota nueva
        8. Eliminar curso 
        9. Mostrar cambios realizados
        10. salir 

    )

==================== FUNCIONES ====================
    
    def registrar_lista_cursos():
        try:
            n = int(input("ingrese la cantidad de cursos"))
            print ("ingrese una nota valida")
            return
        
        for i in range (1, n+1):
            while true:
                curso = imput("ingrese el nombre del curso")
                if not curso:
                     print("No debe estar vacio")
                     continue
                if curso in cursos_lista:
                    print(f"El curso '{curso}' ya está registrado.")
                    continue
                break
            while true:
                try:
                    nota = float(input(f"Ingrese una nota para {curso}: "))
                if 0 <= nota <= 100:
                    break
                else:
                    print("La nota debe ser entre 0 y 100")
            except ValueError:
        print("Nota incorrecta, intente de nuevo")

        print("\nCursos y notas registradas:")
    for i in range(len(cursos_lista)):
        print(f"{cursos_lista[i]}: {notas_lista[i]}")

def mostrar_lista_cursos():
    if not cursos_lista:
       print("No hay cursos registrados aún")
       return
    print("\nLista de cursos y notas:")
    for i in range(len(cursos_lista)):
        print(f"{lista_cursos [i]}: {lista_notas [i]}")


    
def promedio():
    if not cursos_lista:
        print("No hay cursos registrados")
        return
    print("\nCursos y notas actuales:")
    for i in range(len(lista_cursos)):
        print(f"{cursos_lista[i]}: {lista_notas [i]}")
    prom = sum(lista_notas)/len(lista_notas)
    print(f"\nEl promedio de las notas es: {prom:.2f}")



def cursos_aprobados_y_reprobados():
    if not lista_cursos:
        print("no existen cursos registrados")
        return
    cursos_aprobados_y_reprobados  
    for i in range (len(lista_cursos)):
        if lista_notas >= 61:
            aprobados.append((lista_cursos[i], lista_notas[i]))
        else:
            reprobados.append((lista_cursos[i], lista_notas[i]))
    print("\nCursos Aprobados:")
    if aprobados:
        for c,n in aprobados:
            print(f"{c}: {n}")
    else:
        print("Ninguno")
    print("\nCursos Reprobados:")
    if reprobados:
        for c,n in reprobados:
            print(f"{c}: {n}")
    else:
        print("Ninguno")


def buscar_curso():
    if not lilsta_cursos:
        print("No hay cursos registrados")
        return
    nombre = input("Ingrese el nombre del curso: ").strip()
    if nombre in lista_cursos:
        idx = lista_cursos.index(nombre)
        nota = lista_cursos[idx]
        print(f"\nCurso encontrado: {nombre}")
        print(f"Nota: {nota}")
        print("Aprobado" if nota>= 61 else "El alumno está Reprobado")
    else:
        print(f"El curso '{nombre_curso}' no está registrado.")



def actualizar_nota():
    if not lista_cursos:
        print("No hay cursos registrados")
        return
    nombre = input("Ingrese el nombre del curso a actualizar: ").strip()
    if nombre in lista_cursos:
        idx = .index(lista_cursos)
        nota_anterior = lista_cursos[idx]
        print(f"Nota actual {nombre}: {nota_anterior}")
        while True:
            try:
                nueva = float(input("Ingrese una nota nueva: "))
                if 0 <= nueva <= 100:
                    break
                else:
                    print("La nota debe estar entre 0 y 100")
            except ValueError:
                print("Ingrese una nota válida")
        notas_lista[idx] = nueva
        print(f"Nota actualizada: {nombre} - {nueva}")
        # Guardar en historial
        historial_cambios.append(f"Curso: {nombre} | Nota anterior: {nota_anterior} | Nueva nota: {nueva}")
    else:
        print(f"Curso '{nombre}' no registrado.")

