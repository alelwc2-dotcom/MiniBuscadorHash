# 🔍 Mini-Buscador de Productos con Duelo de Búsquedas en Java

**Proyecto Integrador en Clase (Cierre de Curso)**  
**Asignatura:** Estructuras de Datos — Ingeniería en Sistemas Computacionales (Modalidad Sabatina)  
**Institución:** Instituto Tecnológico Superior de Xalapa (ITSX)  
**Autor:** Alexis Alejandro Pedraza Martínez  
**Lenguaje:** Java (Consola)

---

## 📋 Descripción del Proyecto

Sistema de consola desarrollado en Java sobre arreglos tradicionales (`Producto[]`) que compara en tiempo real (medido en nanosegundos mediante `System.nanoTime()`) el rendimiento de tres algoritmos de búsqueda al consultar un catálogo de **10,000 productos**:

1. **Búsqueda Secuencial** — Complejidad $O(n)$
2. **Búsqueda Binaria** — Complejidad $O(\log n)$
3. **Tabla Hash con Exploración Lineal** — Complejidad promedio $O(1)$

> **Regla de implementación:** El proyecto utiliza exclusivamente arreglos estáticos y lógica propia para la función hash y la resolución de colisiones por exploración lineal, sin emplear `HashMap`, `Hashtable` ni librerías integradas de búsqueda.

---

## 📁 Estructura del Repositorio

```text
MiniBuscadorHash/
├── src/
│   ├── Producto.java      # Modelo de datos del producto (código, nombre, precio)
│   ├── TablaHash.java     # Implementación de Tabla Hash modular y Exploración Lineal
│   └── Main.java          # Menú interactivo, Búsqueda Secuencial, Binaria y Duelo de Velocidad
└── README.md              # Documentación e instrucciones de ejecución
---

## ⚙️ Bloques Implementados (`// TODO`)

* **`TablaHash.java`:**
  * `funcionHash(int codigo)`: Cálculo de índice modular mediante `Math.abs(codigo) % TAM`.
  * `insertar(Producto p)`: Resolución de colisiones mediante Exploración Lineal circular `(indice + 1) % TAM` y conteo de colisiones (`totalColisiones`).
  * `buscar(int codigo)`: Búsqueda lineal controlada por `tabla[indice] != null && intentos < TAM` para evitar ciclos infinitos.
* **`Main.java`:**
  * `busquedaSecuencial(Producto[] arr, int codigo)`: Recorrido lineal de inicio a fin sobre el arreglo.
  * `busquedaBinaria(Producto[] arr, int codigo)`: Búsqueda por mitades (`inicio`, `fin`, `medio`) aprovechando que los códigos generados son estrictamente crecientes.
  * **Duelo de Velocidad (Opción 3):** Medición exacta en nanosegundos con `System.nanoTime()` para los tres métodos.

---

## 🚀 Instrucciones de Compilación y Ejecución

### Opción 1: Desde Terminal / Consola (CMD, PowerShell o Bash)

1. Clona o descarga este repositorio y entra a la carpeta `src`:
   ```bash
   cd MiniBuscadorHash/src
