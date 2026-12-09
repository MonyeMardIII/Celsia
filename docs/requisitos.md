# Requisitos del sistema Cresia

**Versión:** 1.0  
**Producto:** Aplicación de escritorio para gestión de clientes y evaluación preliminar de préstamos.  
**Convención de etiquetas:** `RF` funcional, `RNF` no funcional, `RD` dominio y `RI` interfaz. Los identificadores son únicos dentro de cada categoría y sirven para trazabilidad y pruebas.

## 1. Requisitos funcionales

| Etiqueta | Requisito | Criterio de aceptación |
|---|---|---|
| `RF-01` | El sistema permitirá iniciar sesión con credenciales válidas. | `Admin1` y `Empresa1` permiten ingresar; credenciales distintas muestran un mensaje de error y no abren el panel. |
| `RF-02` | El usuario autenticado podrá cerrar sesión y regresar al inicio de sesión. | Al cerrar sesión se oculta el panel, se limpia el formulario de acceso y vuelve a mostrarse el login. |
| `RF-03` | El usuario podrá registrar un cliente indicando primer nombre, fecha de nacimiento, profesión y tres salarios mensuales. | Si los campos son válidos, el cliente se agrega al listado con su promedio calculado. |
| `RF-04` | El sistema validará los datos del cliente antes de guardarlos. | Cada dato inválido presenta un mensaje asociado al campo y bloquea el registro. |
| `RF-05` | El usuario podrá consultar los clientes registrados y sus datos. | El listado presenta índice, nombre, nacimiento, profesión, promedio y elegibilidad. |
| `RF-06` | El sistema mostrará los cuatro vectores de datos usados por el repositorio. | Nombres, fechas, profesiones y promedios se muestran en el orden de registro y con igual cantidad de elementos. |
| `RF-07` | El usuario podrá seleccionar un cliente y solicitar un préstamo indicando un monto. | Para un cliente elegible y monto válido, se muestra una confirmación con el valor solicitado. |
| `RF-08` | El sistema determinará la elegibilidad según el promedio salarial del cliente. | Promedio estrictamente mayor a COP 3.000.000: elegible; igual o menor: no elegible. |
| `RF-09` | El sistema ofrecerá un selector de fecha de nacimiento y una acción para abrir el video corporativo. | El selector no permite fechas futuras; el enlace se abre en el navegador predeterminado si está disponible. |
| `RF-10` | El sistema limitará el registro a la capacidad del repositorio. | Al alcanzar 100 clientes, informa que no hay espacio y no altera los datos existentes. |

## 2. Requisitos no funcionales

| Etiqueta | Requisito | Criterio de aceptación |
|---|---|---|
| `RNF-01` | La aplicación estará implementada en Java y utilizará Swing para la interfaz de escritorio. | El proyecto compila con JDK 8 o posterior y puede iniciarse como aplicación Java. |
| `RNF-02` | La interfaz Swing se actualizará en el Event Dispatch Thread. | La inicialización de ventanas y las acciones visuales se ejecutan mediante el hilo de eventos de Swing. |
| `RNF-03` | El código mantendrá separación entre presentación, coordinación, reglas de negocio y almacenamiento. | Las vistas no calculan reglas del préstamo; servicios no dependen de ventanas; el controlador conecta capas. |
| `RNF-04` | Los datos se conservarán solo durante la ejecución, salvo que se incorpore posteriormente persistencia. | Al reiniciar la aplicación, la lista comienza vacía. |
| `RNF-05` | Los mensajes de validación y operación se presentarán en español y la moneda se expresará en pesos colombianos (COP). | Fechas con formato `dd/MM/yyyy`; importes presentados con configuración regional `es-CO`. |
| `RNF-06` | El sistema deberá gestionar fallos al abrir recursos externos sin terminar la aplicación. | Si no se puede abrir el navegador/video, se muestra una advertencia al usuario. |

## 3. Requisitos de dominio

| Etiqueta | Regla de dominio | Implicación verificable |
|---|---|---|
| `RD-01` | Un cliente se representa con nombre, fecha de nacimiento, profesión y promedio salarial. | Los cuatro datos se almacenan en la misma posición lógica del repositorio. |
| `RD-02` | El nombre solicitado es un único primer nombre compuesto únicamente por letras Unicode. | Se rechazan espacios, dígitos y signos; el campo no puede estar vacío. |
| `RD-03` | El cliente debe ser mayor de edad y su fecha de nacimiento no puede ser futura. | Se calcula la edad con la fecha actual; edad menor de 18 o fecha futura es inválida. |
| `RD-04` | La profesión es obligatoria. | Una profesión vacía no permite registrar al cliente. |
| `RD-05` | Cada uno de los tres salarios debe ser un valor entero positivo en COP. | Se aceptan separadores/prefijos de formato admitidos por la entrada; el valor numérico debe ser mayor que cero. |
| `RD-06` | El promedio salarial es la suma de los tres salarios dividida entre tres. | El sistema calcula y conserva el promedio del cliente registrado. |
| `RD-07` | La elegibilidad requiere un promedio estrictamente superior a COP 3.000.000. | Un promedio exactamente igual a COP 3.000.000 se rechaza. |
| `RD-08` | El monto solicitado debe ser estrictamente superior a COP 1.000.000. | El mínimo exacto no es válido; cualquier monto aceptado debe ser mayor. |
| `RD-09` | La capacidad máxima de almacenamiento en memoria es de 100 clientes. | El cliente 101 no se registra. |

## 4. Requisitos de interfaz

| Etiqueta | Requisito de interfaz | Criterio de aceptación |
|---|---|---|
| `RI-01` | La aplicación presentará una pantalla de inicio de sesión antes del panel de gestión. | El panel principal solo se muestra después de autenticación correcta. |
| `RI-02` | El panel principal organizará la información mediante pestañas de presentación institucional, registro de clientes y cierre de sesión. | Cada pestaña queda identificada con un título visible y coherente con su función. |
| `RI-03` | Los campos del formulario tendrán etiquetas descriptivas y errores próximos al campo correspondiente. | El usuario puede identificar qué entrada debe corregir. |
| `RI-04` | El formulario permitirá elegir fecha mediante calendario y mostrará la fecha como `dd/MM/yyyy`. | La fecha seleccionada se refleja en el control de fecha. |
| `RI-05` | La tabla de clientes mostrará estado de elegibilidad y permitirá seleccionar un registro para solicitar préstamo. | La selección actualiza la información del cliente y habilita la solicitud solo si es elegible. |
| `RI-06` | El sistema diferenciará visualmente resultados correctos, errores y estados de elegibilidad. | Aprobaciones y rechazos se distinguen mediante texto y colores; los mensajes siguen siendo comprensibles sin depender exclusivamente del color. |
| `RI-07` | Los controles interactivos indicarán su función y tendrán estados habilitado/deshabilitado acordes al flujo. | No se puede solicitar un préstamo sin seleccionar un cliente elegible. |
| `RI-08` | La interfaz mantendrá una identidad visual consistente y permitirá desplazamiento en el formulario/listado cuando el contenido exceda el área visible. | Los componentes comparten paleta y tipografía; el área de registro puede desplazarse. |

## 5. Etiquetas para seguimiento

Usar las etiquetas literales en documentación, pruebas y seguimiento: **`RF-xx`** (funcional), **`RNF-xx`** (no funcional), **`RD-xx`** (dominio) y **`RI-xx`** (interfaz). Para una prueba, incluir el ID del requisito validado en su nombre o descripción, por ejemplo `Prueba RD-07: rechazar promedio igual al límite`.

## 6. Supuestos y observaciones

- Las credenciales incluidas son únicamente de demostración; no son adecuadas para producción.
- El repositorio actual usa arreglos en memoria, por lo que no ofrece persistencia ni concurrencia entre usuarios.
- La aprobación mostrada es una evaluación preliminar según las reglas descritas, no una aprobación financiera real.
- La URL del video corporativo debe reemplazarse por el recurso oficial cuando esté disponible.
