Welcome to the Evidencia1-Computacion-en-Java wiki!

# ACRERCA DE:
      * La aplicación consiste en un sistema para administrar citas médicas. Permite registrar doctor, paciente y agendar consultas


# PROYECTO:
      ## (Diagrama de flujo de la entrega uno y descripción de cada una de las clases incluidas, su propósito y descripción de sus métodos y variables.)

![image](https://github.com/user-attachments/assets/b724713a-bb17-4ae3-ad3a-fd3d4d813c9f)


## Clase _Doctor_
Propósito: Representa a un doctor en el sistema.

### Variables:

id: Identificador único del doctor.
nombre: Nombre completo del doctor.
especialidad: Especialidad del doctor.

### Métodos:

Doctor(String id, String nombre, String especialidad): Constructor para inicializar un doctor con sus datos.
getId(): Devuelve el ID del doctor.
getNombre(): Devuelve el nombre del doctor.
getEspecialidad(): Devuelve la especialidad del doctor.
toString(): Devuelve una representación en texto del doctor.

## Clase _Paciente_
Propósito: Representa a un paciente en el sistema.

### Variables:

id: Identificador único del paciente.
nombre: Nombre completo del paciente.

### Métodos:

Paciente(String id, String nombre): Constructor para inicializar un paciente con sus datos.
getId(): Devuelve el ID del paciente.
getNombre(): Devuelve el nombre del paciente.
toString(): Devuelve una representación en texto del paciente.

## Clase _Cita_
Propósito: Representa una cita médica entre un doctor y un paciente.

### Variables:

id: Identificador único de la cita.
fechaHora: Fecha y hora de la cita en formato YYYY-MM-DD HH:MM.
motivo: Motivo de la cita.
doctor: Referencia al doctor asignado a la cita.
paciente: Referencia al paciente de la cita.

### Métodos:

Cita(String id, String fechaHora, String motivo, Doctor doctor, Paciente paciente): Constructor que crea una cita con todos sus datos.
toString(): Devuelve una representación en texto de la cita, incluyendo la información del doctor y el paciente.

## Clase _SistemaCitas_
Propósito: Administra el registro de doctores, pacientes y la creación de citas.

### Variables:

doctor: Almacena el doctor registrado en el sistema.
paciente: Almacena el paciente registrado en el sistema.
cita: Almacena la cita creada.

### Métodos:

registrarDoctor(String id, String nombre, String especialidad): Registra un doctor en el sistema.
registrarPaciente(String id, String nombre): Registra un paciente en el sistema.
crearCita(String id, String fechaHora, String motivo): Crea una cita si hay un doctor y un paciente registrados.
mostrarInformacion(): Muestra la información del doctor, paciente y cita registrados.

## Clase _Main_
Propósito: Controla el flujo principal del programa e interactúa con el usuario.

### Métodos:

main(String[] args): Inicia el programa, solicita datos al usuario y llama a los métodos del SistemaCitas para registrar información y crear citas.
Esta estructura permite gestionar de manera sencilla un consultorio con un solo doctor y paciente, asegurando que la información esté bien organizada y accesible.# # 



# GUIA
      ## pasos para configurar, ejecutar el programa, y crear un JAR ejecutable desde el código almacenado en el repositorio
       ## Requisitos
    1. Java Development Kit (JDK) 8 o superior. / IntelliJ Comunnity
    2. Git (para clonar y gestionar el repositorio).
    3. Terminal o línea de comandos (para ejecutar comandos).
    
    ---
   
    ## Pasos para Clonar, Compilar y Ejecutar
    
    1. **Clonar el Repositorio:**
       - Abre una terminal y ejecuta:
         ```
         git clone https://github.com/al02710854IRM/Evidencia1-Computacion-en-Java.git
         cd Evidencia1-Computacion-en-Java
         ```
    
    2. **Compilar el Proyecto:**
       - Navega al directorio del proyecto y compila los archivos Java:
         ```
         javac *.java
         ```
    
    3. **Ejecutar el Programa:**
       - Ejecuta la clase principal (`Main`):
         ```
         java Main
         ```



## Como crear un ejecutable JAR
    El codigo ya se encuentra compilado para poder crear el ejecutable, simplemente abre el proyecto en tu IDE, ve a File > Proyect Structure > Artifacts > ADD > JAR > From modules with dependencies > Aparecera una ventana nueva, navega en el buscador para seleccionar la clase main > Click "Ok" > "Click "Ok" > ahora la ventana se debio haber cerrado automaticamente > Ve a "Build" > Build Artefacts > Selecciona el Artifact recien creado > Despues de unos segundos se creara un archivo Java dentro de la carpeta "out" dentro de "Artifacts"
