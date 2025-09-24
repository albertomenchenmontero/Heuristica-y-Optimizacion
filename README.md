# 🧩 Proyecto de Heurística
  
El objetivo global fue aplicar diferentes técnicas de **resolución de problemas combinatorios** mediante **optimización, programación con restricciones y algoritmos de búsqueda informada**.

Cada práctica aborda un problema distinto pero complementario:  
- **Parte 1** → Optimización con modelos matemáticos (GLPK/MathProg).  
- **Parte 2** → Resolución con heurísticas mediante CSP y A*.

---

## 📍 Parte 1 – Optimización con Programación Matemática

### 🎯 Planteamiento
Se modela un **problema de asignación de slots de aterrizaje y gestión de billetes** en una compañía aérea.  
El desafío consiste en **maximizar el beneficio neto** teniendo en cuenta:

- **Ingreso por venta de billetes** de diferentes tarifas.  
- **Costes de retraso** al aterrizar fuera de la hora programada.  
- **Restricciones operativas** de asientos, peso de equipaje, mezcla mínima de tarifas, y disponibilidad de pistas/slots en el aeropuerto.

### ⚙️ Implementación
- El problema se formuló en **MathProg (GLPK)** con:
  - Variables enteras para nº de billetes vendidos.  
  - Variables binarias para asignación de slots/pistas de aterrizaje.  
- La **función objetivo** combina los ingresos por billetes con las penalizaciones de retraso.  
- Se definieron múltiples restricciones:
  - Capacidad de asientos y equipaje por avión.  
  - Cuotas mínimas de billetes de cada tipo.  
  - Uso exclusivo de pistas y slots disponibles.  
  - Ventanas temporales de llegada (programada y límite).  

### 📌 Resultado
El modelo devuelve el **plan de ventas y aterrizajes óptimo**, equilibrando beneficio y factibilidad operativa.  
La práctica incluyó:
- **Archivos `.mod` y `.dat`** con el modelo y los datos.  
- **Ejecuciones en GLPK** (`glpsol`) con salida en `.txt`.  
- **Memoria en PDF** y hojas `.ods` para justificar y analizar resultados.

---

## 📍 Parte 2 – Programación con Restricciones y Búsqueda A*

### 🎯 Planteamiento
Se plantean **dos problemas distintos** relacionados con la gestión de aeronaves:

1. **Planificación de mantenimiento (CSP)**  
   - Distribuir aeronaves en talleres estándar, especiales o parking a lo largo de franjas temporales.  
   - Cumplir restricciones de capacidad, seguridad (adyacencia), compatibilidad de tareas y tipo de avión.  
   - Generar **todas las soluciones posibles** o comprobar factibilidad.

2. **Rodaje de aviones (A*)**  
   - Calcular rutas factibles de rodaje (taxi) en una rejilla con obstáculos.  
   - Múltiples aviones con posiciones iniciales y objetivos distintos.  
   - Minimizar el **makespan** (tiempo total hasta que todos alcanzan destino).  
   - Comparar heurísticas (distancia Manhattan, variantes).

### ⚙️ Implementación
- **Parte CSP (Mantenimiento):**
  - Desarrollada en **Python** usando la librería `python-constraint`.  
  - Restricciones implementadas:  
    - Máximo de aviones por taller y franja.  
    - Restricción especial para Jumbos (1 por taller).  
    - Compatibilidad de tareas con talleres especiales.  
    - No adyacencia de aviones en la rejilla.  
  - Se procesan archivos de entrada `.txt` y se generan salidas `.csv` con todas las soluciones.

- **Parte A* (Rodaje):**
  - Implementada en **Python** con un motor de búsqueda A*.  
  - Incluye módulos para heurísticas, validación de movimientos y generación de sucesores.  
  - Entrada en `.csv` con mapa del aeropuerto y pares origen→destino.  
  - Salidas:  
    - `.output` con las rutas calculadas para cada avión.  
    - `.stat` con métricas (tiempo, nodos expandidos, makespan).  
  - Scripts `.sh` automatizan la ejecución de todos los casos de prueba.

### 📌 Resultado
- **Parte CSP**: permite planificar de forma válida la ocupación de talleres en función de recursos, tiempos y compatibilidades.  
- **Parte A***: obtiene rutas seguras y eficientes de rodaje para múltiples aeronaves, comparando heurísticas y analizando la eficiencia de la búsqueda.

---

## ✨ Conclusión

Este proyecto de Heurística integró **modelos matemáticos exactos** (Parte 1) y **algoritmos de búsqueda/heurísticos** (Parte 2) para resolver problemas reales de gestión aeroportuaria.  
El trabajo permitió practicar:
- **Formulación matemática y resolución con solvers (GLPK)**.  
- **Programación con restricciones (CSP)** en Python.  
- **Algoritmos de búsqueda informada (A*)** con distintas heurísticas.  
- **Análisis de resultados** con salidas tabuladas, estadísticas y memorias explicativas.
