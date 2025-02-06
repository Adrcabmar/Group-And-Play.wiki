# Política de Ramas

Para la estructura y organización del repositorio se aplicará una política de ramas que permitirá un ritmo ágil de trabajo manteniendo el orden. Se trabajará siguiendo **GitFlow**, una metodología que define distintos tipos de ramas.

## 📌 Tipos de Ramas  

### 🔹 Main  
- Rama principal del repositorio.  
- Contiene una versión **estable** del producto.  
- Es **autosuficiente** para su funcionamiento.  

### 🔹 Develop  
- Rama de desarrollo.  
- A partir de esta rama se crean las **ramas de funcionalidades (Feature/***) para luego integrarlas aquí.  
- Aquí se **prueban las funcionalidades** en su conjunto antes de pasarlas a producción.  

### 🔹 Feature/\*  
- Rama de soporte de `Develop`.  
- Su propósito es **desarrollar una nueva funcionalidad concreta correspondiente a una Issue**.  
- Una vez terminada, la funcionalidad se integra en `Develop`.  
- **Cuando la issue correspondiente pase a "Hecho", esta rama será eliminada.**  

**📌 Formato del nombre de la rama Feature:**  

Feature/Sprint#-Nombre-Funcionalidad

**Ejemplo:**  
Feature/S1-Create-groups


### 🔹 Hotfix/\*  
- Rama de soporte de `Develop` y `Main`.  
- Su propósito es **arreglar un fallo crítico**.  
- Una vez solucionado, los cambios se integran en `Develop` y `Main`.  
- **Cuando en el siguiente Sprint Review el Product Owner apruebe la solución, esta rama será eliminada.**  

**📌 Formato del nombre de la rama Hotfix:**  
Hotfix/Sprint#-Descripción-Fallo

**Ejemplo:**  
Hotfix/S1-Create-user

