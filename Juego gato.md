
class Tablero:
    def __init__(self):
        self.__matriz = [
            [" ", " ", " "],
            [" ", " ", " "],
            [" ", " ", " "]
        ]

    def mostrar(self):
        print("\n   1   2   3")
        for fila in range(3):
            print(
                str(fila + 1) + "  "
                + self.__matriz[fila][0] + " | "
                + self.__matriz[fila][1] + " | "
                + self.__matriz[fila][2]
            )
            if fila < 2:
                print("  ---+---+---")

    def casilla_libre(self, fila, col):
        return self.__matriz[fila][col] == " "

    def poner_ficha(self, fila, col, ficha):
        self.__matriz[fila][col] = ficha

    def hay_ganador(self):
        for i in range(3):
            if self.__matriz[i][0] != " " and self.__matriz[i][0] == self.__matriz[i][1] == self.__matriz[i][2]:
                return self.__matriz[i][0]
            if self.__matriz[0][i] != " " and self.__matriz[0][i] == self.__matriz[1][i] == self.__matriz[2][i]:
                return self.__matriz[0][i]

        if self.__matriz[0][0] != " " and self.__matriz[0][0] == self.__matriz[1][1] == self.__matriz[2][2]:
            return self.__matriz[0][0]

        if self.__matriz[0][2] != " " and self.__matriz[0][2] == self.__matriz[1][1] == self.__matriz[2][0]:
            return self.__matriz[0][2]

        return ""

    def esta_lleno(self):
        for fila in range(3):
            for col in range(3):
                if self.__matriz[fila][col] == " ":
                    return False
        return True


def jugar_gato():
    tablero = Tablero()
    turno = "X"
    ganador = ""

    while True:
        tablero.mostrar()
        print("\nTurno de " + turno)

        fila_txt = input("Fila (1-3): ").strip()
        col_txt = input("Columna (1-3): ").strip()

        if not (fila_txt.isdigit() and col_txt.isdigit()):
            print("Ingresa solo números del 1 al 3.")
            continue

        fila = int(fila_txt) - 1
        col = int(col_txt) - 1

        if fila < 0 or fila > 2 or col < 0 or col > 2:
            print("Número fuera de rango (1-3).")
            continue

        if not tablero.casilla_libre(fila, col):
            print("Esa casilla ya está ocupada.")
            continue

        tablero.poner_ficha(fila, col, turno)
        ganador = tablero.hay_ganador()

        if ganador != "":
            tablero.mostrar()
            print("\n¡Ganó el jugador " + ganador + "!")
            break

        if tablero.esta_lleno():
            tablero.mostrar()
            print("\n¡Empate!")
            break

        if turno == "X":
            turno = "O"
        else:
            turno = "X"


jugar_gato()
