# Política de Commits

Para gestionar el proyecto se establecerá una política de commits que facilitará la comprensión de la funcionalidad de cada commit, su aporte al proyecto y el estado de la issue a la que se aplica.

El formato a seguir es:

Estado Sprint#issue versión


## 📌 Estructura del Commit

### 🔹 Estado  
Es una palabra concreta que indica lo que se ha realizado o el estado de la issue involucrada. Las palabras principales son:  
- **Fix** → Si es un arreglo de un bug.  
- **Closed** → Si la issue está considerada como terminada en cuanto a código.  
- **Updated** → Si se ha realizado una actualización.  
- **Unfinished** → Si la issue no está completa todavía, pero se considera pertinente subir los avances.  
- **Doc** → Si la issue está relacionada con la subida de documentos.  

### 🔹 Sprint  
Es el identificador del sprint al que pertenece la issue en desarrollo.  
**Ejemplo:** `S1`  

### 🔹 Issue  
Es el número asociado a la issue que trabajamos en el tablero de GitHub.  
**Ejemplo:** `S1#12`  

### 🔹 Versión  
Es un número de orden que diferencia distintos commits que tratan la misma issue con el mismo estado.  
Si no se especifica el número de versión, se considera que es la `1`.  
**Ejemplo:** `S1#12 2`  

## ✅ Ejemplo Final  

Closed S1#12 Fix S2#8 3 Updated S3#5 Unfinished S1#10 2 Doc S4#1

Este formato facilitará la trazabilidad y claridad en el historial de commits.

