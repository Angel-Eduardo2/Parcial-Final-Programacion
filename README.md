# Parcial Tercer Corte - Programación 1
## Universidad Libre - Facultad de Ingeniería

- **Estudiante:** Salas
- **Variante asignada:** Variante 5 - Paquetería PaqueLibre
- **Patrón de diseño:** State
- **Persistencia:** SQLite vía JDBC con script `schema.sql` (2 tablas)

---

### Descripción del Proyecto

Aplicación de escritorio en Java (Swing) para la gestión integral de envíos de la empresa PaqueLibre. Cumple con los requerimientos de Programación Orientada a Objetos, persistencia relacional con JDBC sobre SQLite, manejo robusto de excepciones propias, consultas de negocio y aplicación del patrón de diseño State para la gestión del ciclo de vida de los envíos.

---

### Estructura de Paquetes

- `paquelibre.modelo`:
  - `Envio`: Clase abstracta base con atributos privados, validaciones en setters y métodos polimórficos de cálculo.
  - `EnvioEstandar`: Subclase para servicio estándar.
  - `EnvioExpress`: Subclase para servicio express (implementa `Asegurable`).
  - `EnvioInternacional`: Subclase para servicio internacional (implementa `Asegurable`).
  - `Asegurable`: Interface implementada únicamente por los tipos que admiten seguro.
  - `RegistroHistorial`: DTO para historial cronológico de cambios de estado.
  - `ResumenEstado`: DTO para la consulta de negocio de totales por estado.
- `paquelibre.excepciones`:
  - `GuiaInvalidaException`
  - `PesoInvalidoException`
  - `DimensionInvalidaException`
  - `ValorDeclaradoInvalidoException`
  - `TransicionInvalidaException`
- `paquelibre.patron`:
  - `EstadoEnvio`: Interface del patrón State.
  - `EstadoRegistrado`: Permite corregir datos y transicionar a EnRuta.
  - `EstadoEnRuta`: No permite corregir datos; permite transicionar a Entregado o Devuelto.
  - `EstadoEntregado`: Estado final; no permite modificaciones ni transiciones.
  - `EstadoDevuelto`: Estado final; no permite modificaciones ni transiciones.
  - `EstadoFactory`: Reconstrucción de estados leídos de base de datos.
- `paquelibre.persistencia`:
  - `ConexionBD`: Conexión JDBC a SQLite e inicialización automática de esquema.
  - `EnvioDAO`: Interface con operaciones CRUD y consultas de negocio.
  - `EnvioDAOImpl`: Implementación con sentencias `PreparedStatement` y `try-with-resources`.
- `paquelibre.vista`:
  - `VentanaPrincipal`: Interfaz gráfica Swing con tabla, formulario interactivo, botones de cambio de estado y diálogos de consultas de negocio.
- `paquelibre`:
  - `Main`: Punto de entrada de la aplicación.
  - `CasosPrueba`: Ejecución automatizada y validación de los 8 casos de prueba del examen.

---

### Requisitos de Evaluación

- **R1. Script SQL:** Archivo `schema.sql` con la creación de tablas `envios` e `historial_estados`.
- **R2. Conexión y DAO:** Manejo con `PreparedStatement`, control de transacciones y `try-with-resources`.
- **R3. Reconstrucción de Objetos:** Al leer de la base de datos se instancia la subclase exacta (`EnvioEstandar`, `EnvioExpress`, `EnvioInternacional`).
- **R4 / R9. Consultas de Negocio:**
  - Resumen por estado: Número de envíos y total facturado calculado polimórficamente.
  - Historial de estados: Registros ordenados cronológicamente con fecha y hora.
- **R5 - R8. Interfaz Gráfica:** Tabla de datos con cálculos en tiempo real, formulario con campos adaptables al tipo, edición controlada por el estado actual, eliminación con confirmación y manejo de excepciones en diálogos sin cerrar la ventana.
- **R10. POO:** Jerarquía con clase abstracta, atributos privados validados, polimorfismo puro sin `instanceof` ni `switch` sobre tipo, interface `Asegurable` exclusiva para tipos indicados, y excepciones propias por validación.
- **R11. Patrón State:** El comportamiento del envío se delega directamente a su estado actual sin `if` ni `switch` sobre el estado.

---

### Cómo Compilar y Ejecutar

#### Opción 1: Usando el script batch (Windows)
Doble clic en `ejecutar.bat` en la carpeta raíz del proyecto.

#### Opción 2: Desde la consola (PowerShell / CMD)
```bash
cd C:\Users\salas\Documents\PaqueLibre

# Compilar:
javac -encoding UTF-8 -cp "lib/*;src" -d bin src/paquelibre/excepciones/*.java src/paquelibre/modelo/*.java src/paquelibre/patron/*.java src/paquelibre/persistencia/*.java src/paquelibre/vista/*.java src/paquelibre/Main.java src/paquelibre/CasosPrueba.java

# Ejecutar la aplicación gráfica:
java -cp "lib/*;bin" paquelibre.Main

# O ejecutar los 8 casos de prueba automatizados:
java -cp "lib/*;bin" paquelibre.CasosPrueba
```
