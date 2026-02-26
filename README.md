# Prompt utilizado para generar el código

Desarrolla una implementación completa del algoritmo QuickSort en Java donde el pivote se seleccione en la posición media del arreglo o subarreglo actual, utilizando la expresión:

pivot = arr[(low + high) / 2]

El programa debe cumplir con los siguientes requisitos:

1. Implementar QuickSort de forma recursiva.
2. Utilizar partición con pivote en la posición media.
3. Medir el tiempo de ejecución utilizando System.nanoTime().
4. Contar el número de comparaciones realizadas durante la ejecución.
5. Evaluar tres escenarios:
   - Arreglo aleatorio (caso promedio)
   - Arreglo ya ordenado (caso potencialmente problemático en la versión original)
   - Arreglo ordenado en forma inversa
6. Probar diferentes tamaños de entrada: 1000, 2000, 5000 y 10000 elementos.
7. Imprimir los resultados en formato CSV con la siguiente estructura:
   Escenario,Tamaño,Tiempo(ns),Comparaciones
8. Mantener el código estructurado y modular, incluyendo una clase interna para almacenar los resultados.

El objetivo es analizar empíricamente el comportamiento del algoritmo y comparar su rendimiento con la versión original que utiliza el último elemento como pivote, determinando si existe una diferencia significativa en los casos ordenado e inverso.
