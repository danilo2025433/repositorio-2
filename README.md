# repositorio-2
 Versión Orientada a Objetos 
 # mini_turtle_oo/tortuga.py

class Tortuga:
    def __init__(self):
        # Estado encapsulado: cada tortuga tiene su propia posición
        self.posicion_x = 0

    def adelante(self, n):
        """Avanza n casillas hacia adelante y dibuja la línea."""
        self.posicion_x += n
        print("-" * self.posicion_x)

    def abajo(self, n):
        """Avanza n casillas hacia abajo y dibuja la columna."""
        for i in range(n):
            print(" " * (self.posicion_x - 1) + "|")

    def reiniciar(self):
        """Reinicia la posición en X a 0."""
        self.posicion_x = 0
        print("Posición reiniciada a 0")

        Interfaz 

        # mini_turtle_oo/__init__.py

from .tortuga import Tortuga

__all__ = ["Tortuga"]

Script de Prueba (main.py)
# main.py

from mini_turtle_oo import Tortuga

# Crear dos tortugas independientes
t1 = Tortuga()
t2 = Tortuga()

print("Tortuga 1 dibuja una escalera:")
t1.adelante(5)
t1.abajo(3)

print("\nReiniciamos Tortuga 1:")
t1.reiniciar()
t1.adelante(2)
t1.abajo(2)

print("\nTortuga 2 dibuja otra figura:")
t2.adelante(3)
t2.abajo(4)
 Resultado esperado
- Tortuga 1 dibuja una escalera, se reinicia y dibuja otra figura.
- Tortuga 2 dibuja su propia figura sin afectar a la primera.
- Cada objeto mantiene su estado independiente gracias al atributo self.posicion_x.


        


        
        
