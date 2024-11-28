- **Operaciones básicas**: concatenación, repetición.
- **Métodos comunes**: `upper()`, `lower()`, `strip()`, `split()`, `join()`
- **Uso de índices y slicing**: acceder a partes de la cadena

## **1. Operaciones básicas**
### a) **Concatenación**
Unir varias cadenas usando el operador `+`.
```python
nombre = "Unai"
saludo = "Hola, " + nombre + "!"
print(saludo)  # Salida: Hola, Unai!
```

### b) **Repetición**
Repetir una cadena un número de veces usando el operador `*`.
```python
mensaje = "¡Hola! " * 3
print(mensaje)  # Salida: ¡Hola! ¡Hola! ¡Hola! 
```

---

## **2. Métodos comunes**
Los métodos son funciones que actúan sobre cadenas.

### a) **`upper()` y `lower()`**
Convierte una cadena a mayúsculas o minúsculas.
```python
texto = "Python es la hostia"
print(texto.upper())  # Salida: PYTHON ES LA HOSTIA
print(texto.lower())  # Salida: python es la hostia
```

### b) **`strip()`**
Elimina espacios en blanco al inicio y al final de la cadena.
```python
texto = "   hola   "
print(texto.strip())  # Salida: hola
```

### c) **`split()`**
Divide una cadena en una lista de palabras usando un delimitador (por defecto, los espacios).
```python
frase = "Hola mundo, Python es la hostia"
palabras = frase.split()
print(palabras)  # Salida: ['Hola', 'mundo,', 'Python', 'es', 'genial']
```

### d) **`join()`**
Une una lista de cadenas en una sola, usando un delimitador.
```python
palabras = ['Hola', 'mundo', 'Python']
frase = " ".join(palabras)
print(frase)  # Salida: Hola mundo Python
```

---

## **3. Uso de índices y slicing**
Las cadenas son como listas de caracteres, y puedes acceder a partes de ellas usando índices.

### a) **Acceder a un carácter por índice**
```python
texto = "Python"
print(texto[0])  # Salida: P (primer carácter)
print(texto[-1])  # Salida: n (último carácter)
```

### b) **Slicing (rebanado)**
Extraer partes de una cadena con el operador `:`.
```python
texto = "Python"
print(texto[0:3])  # Salida: Pyt (caracteres desde el índice 0 hasta el 2)
print(texto[3:])  # Salida: hon (desde el índice 3 hasta el final)
print(texto[:3])  # Salida: Pyt (desde el inicio hasta el índice 2)
```