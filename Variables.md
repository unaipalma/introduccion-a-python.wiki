Las variables son contenedores que se utilizan para almacenar datos. En Python, no es necesario declarar el tipo de variable, ya que el tipo se infiere automáticamente según el valor asignado.

---

## **1. Declaración y asignación** ✏️
Una variable se crea al asignarle un valor usando el operador `=`.

### Ejemplo básico
```python
nombre = "Unai"  # Variable tipo str
edad = 25        # Variable tipo int
pi = 3.14159     # Variable tipo float
```

---

## **2. Reasignación** 🔄
Puedes cambiar el valor de una variable en cualquier momento:
```python
x = 10  # Inicialmente, x es un entero
x = "Hola"  # Ahora x es una cadena
```

---

## **3. Reglas para nombres de variables** 📏
1. Deben comenzar con una letra o un guion bajo (`_`).
2. No pueden comenzar con un número.
3. Solo pueden contener letras, números y guiones bajos.
4. Distinguen entre mayúsculas y minúsculas (`edad` y `Edad` son diferentes).

### Ejemplos válidos
```python
mi_variable = 10
_variable = 20
variable123 = 30
```

### Ejemplos no válidos
```python
123variable = 40  # Error: no puede comenzar con un número
mi-variable = 50  # Error: el guion no está permitido
```

---

## **4. Tipos de variables** 🔢
Las variables en Python pueden almacenar diferentes tipos de datos. Aquí tienes algunos ejemplos:
```python
entero = 42            # int
decimal = 3.14         # float
texto = "Hola, mundo"  # str
verdadero = True       # bool
nulo = None            # NoneType
```

---

## **5. Buenas prácticas** 🌟
1. Usa nombres descriptivos para las variables:
   ```python
   edad_usuario = 30  # Mejor que x = 30
   ```
2. Sigue el estilo snake_case (nombres en minúsculas separados por guiones bajos).

---

### **Resumen** 📋
| Concepto                | Ejemplo                          |
|-------------------------|-----------------------------------|
| Declaración             | `x = 10`                        |
| Reasignación            | `x = "Hola"`                    |
| Nombres válidos         | `mi_variable, _variable, var123` |
| Nombres no válidos      | `123var, mi-variable`            |