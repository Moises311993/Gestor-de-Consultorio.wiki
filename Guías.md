# Guía de Instalación y Ejecución

## Requisitos Previos
Antes de ejecutar el sistema, asegúrate de tener instalados los siguientes requisitos:
- **Java 11** o superior.
- **Maven** (para la construcción del proyecto).
- Un **IDE compatible con Java** (IntelliJ IDEA, NetBeans, VS Code, etc.).

---

## Configuración del Proyecto

1. **Clonar el repositorio**  
   Abre una terminal y ejecuta:
   ```sh
   git clone https://github.com/tu-usuario/gestor-citas-medicas.git
   cd gestor-citas-medicas

2. Compilar el proyecto
Usa Maven para compilar el código fuente:
```
mvn clean compile
```
---
## Ejecución del programa
Para ejecutar el programa directamente desde el código fuente, utiliza:
```
mvn exec:java -Dexec.mainClass="Menu"
```
---
## Crear un FAT JAR
EN caso de preferir ejecutar desde un JAr, ejecutar:

```sh
mvn clean package
```

El archivo resultante estará en `target/gestor-consultorio-jar-with-dependencies.jar`. Para ejecutarlo:

```
java -jar target/gestor-consultorio-jar-with-dependencies.jar
```