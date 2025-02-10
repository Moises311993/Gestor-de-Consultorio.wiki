
# Diagrama de flujo
![image](https://github.com/user-attachments/assets/6d8b1a9f-f748-43e2-a0ea-596faf7ea8db)


# Diagrama de clases
![image](https://github.com/user-attachments/assets/0354cdc7-a48e-4569-bf85-6df39a45e6e7)

## Explicación de las clases incluidas
### `Usuario` (Clase Abstracta)
Clase base para los distintos usuarios del sistema, proporcionando atributos comunes

### `Doctor` (Extiende `Usuario`)
Representa a los doctores dentro del sistema. Añade la especialidad como atributo de clase

### `Paciente` (Extiende `Usuario`)
Representa los pacientes registrados del sistema

### `Administrador`
Clase que representa a un administrador del sistema con credenciales de autenticación.
- `autenticar(String usuario, String contraseña)`: Verifica las credenciales de autenticación.

### `Cita`
Representa una cit amédica dentro del sistema con fecha, doctor y paciente relacionados

### `GestorCitas`
- `Clase encargada de la administración de citas dentro del sistema
- `registrarCita(Cita cita)`: Registra una nueva cita.
- `eliminarCita(String id)`: Elimina una cita según su identificador.
- `listarCitas()`: Retorna la lista de citas registradas.
- `buscarCita(String id)`: Busca una cita específica por su identificador.
- `existeCita(String id)`: Verifica si una cita con el identificador existe.
- `guardarEnArchivo(String archivo, T objeto)`: Guarda la información en un archivo JSON.
- `cargarDesdeArchivo(String archivo, Class<T> tipo)`: Carga datos desde un archivo JSON.

### `ListaUsuarios`
Estructura que almacena una lista de usuarios en el sistema. Necesaria para la serialización a JSON

### `GestorUsuarios`
Clase encargada de la administracion de usuarios dentro del sistema
  - `agregarUsuario(Usuario usuario)`: Agrega un nuevo usuario.  
  - `getUsuarios()`: Retorna la lista de usuarios.  
  - `getAdministrador()`: Retorna la instancia del administrador.  
  - `setAdministrador(Administrador administrador)`: Asigna un administrador.  
  - `eliminarUsuario(String id)`: Elimina un usuario por su identificador.  
  - `listarUsuarios()`: Devuelve la lista de usuarios.  
  - `buscarUsuario(String id)`: Busca un usuario por su identificador.  
  - `existeUsuario(String id)`: Verifica si un usuario existe.  
  - `guardarEnArchivo(String archivo, T objeto)`: Guarda los datos en JSON.  
  - `cargarDesdeArchivo(String archivo, Class<T> tipo)`: Carga datos desde JSON. 

### **`Menu (MAIN)`**  
Clase principal del sistema, encargada de la interacción con el usuario.  

  - `main(String[] args)`: Método principal del programa.  
  - `mostrarMenuPublico()`: Muestra el menú de opciones para usuarios no autenticados.  
  - `mostrarMenuAdministrador()`: Muestra el menú de opciones para administradores.  
  - `registrarDoctor()`: Permite registrar un nuevo doctor.  
  - `registrarPaciente()`: Permite registrar un nuevo paciente.  
  - `crearCita()`: Crea una nueva cita médica.  
  - `eliminarCita()`: Elimina una cita existente.  
  - `eliminarUsuario()`: Elimina un usuario registrado.  
  - `listarCitas()`: Muestra todas las citas programadas.  
  - `autenticarUsuario()`: Permite autenticarse en el sistema.  

---

### **`Serializador` (Interfaz)**  
Define métodos genéricos para guardar y cargar datos desde archivos.  
  - `guardarEnArchivo(String archivo, Object objeto)`: Guarda un objeto en un archivo.  
  - `cargarDesdeArchivo(String archivo, Class<T> tipo)`: Carga datos desde un archivo y los convierte en el tipo especificado.