# Cresia

Aplicación de escritorio Java Swing para registrar clientes y evaluar solicitudes de préstamo según su promedio salarial.

## Estructura

El proyecto sigue la convención Maven: el código fuente Java vive bajo `src/main/java` y conserva sus paquetes:

```text
src/main/java/
├── app/Main.java
├── controlador/AppController.java
├── repositorio/ClienteRepository.java
├── servicios/{AuthService,PrestamoService,ValidacionService}.java
├── util/Estilos.java
└── vista/{DatePickerDialog,LoginView,MainView}.java
```

La capa `vista` solo presenta información y emite eventos; `controlador` coordina las acciones; `servicios` contiene validaciones y reglas del préstamo; `repositorio` administra los clientes en memoria; `util` reúne estilos visuales. Los requisitos están documentados en [`docs/requisitos.md`](docs/requisitos.md).

## Requisitos previos y ejecución

- JDK 8 o posterior.
- Maven 3.6 o posterior.

```bash
mvn package
java -jar target/cresia-1.0.0.jar
```

Credenciales de demostraci��n actuales: usuario `Admin1`, contraseña `Empresa1`. La aplicación almacena los datos en memoria; se pierden al cerrarla.
