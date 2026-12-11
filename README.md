[readme_talleres_3_y_4_individual.md](https://github.com/user-attachments/files/36190859/readme_talleres_3_y_4_individual.md)
# Sistema de Gestión Café & Aroma

## 1. Descripción del Sistema
Aplicación de escritorio desarrollada en Java bajo el paradigma de Programación Orientada a Objetos (POO) para la gestión integral de las operaciones de la cafetería **Café & Aroma**. El sistema permite administrar el catálogo de productos (bebidas y alimentos), gestionar movimientos de inventario, registrar y procesar pedidos con sus detalles, concretar ventas con distintos métodos de pago y consultar una bitácora de auditoría mediante ventanas emergentes (`JOptionPane`).

Esta versión incorpora:
* **Taller N.º 3 (Robustez y Control de Errores):** Manejo explícito y estructurado de excepciones del sistema y excepciones personalizadas aplicadas a las reglas de negocio.
* **Taller N.º 4 (Persistencia de Datos):** Serialización binaria de objetos en archivos `.DAT` para conservar toda la información entre ejecuciones.

---

## 2. Persistencia de Datos (Archivos `.DAT`)
La persistencia se gestiona mediante la serialización de objetos (`java.io.Serializable`) centralizada en la clase `proyecto_cafeteria_g12.persistencia.Persistencia` y coordinada desde `Contexto.java`.

### Archivos generados y contenido
* **`inventario.dat` (Catálogo e Inventario):** Almacena los objetos serializados de tipo `Producto` (subclases `Bebida` y `Alimento`) junto con el registro de sus movimientos (`MovimientoInventario` y `TipoMovimiento`).
* **`ventas.dat` (Pedidos y Ventas):** Almacena el historial de objetos `Pedido` (incluyendo sus colecciones de `DetallePedido` y `EstadoPedido`) y las transacciones de `Venta` (`MetodoPago`).
* **`bitacora.dat` (Auditoría):** Conserva los eventos y acciones registradas por el sistema mediante la clase `Bitacora`.

### Funcionamiento del ciclo de persistencia
1. **Carga automática al iniciar:** Al arrancar la aplicación, `Contexto` invoca a `Persistencia` para leer los archivos `.DAT` y restaurar el estado previo en memoria. Si es la primera ejecución y los archivos aún no existen (`FileNotFoundException`), el sistema inicia normalmente sin generar fallos.
2. **Actualización en tiempo real:** Cada operación CRUD que altera el estado del sistema (registrar un producto, editar precio/stock, eliminar un registro, procesar un pedido o confirmar una venta) actualiza automáticamente los archivos `.DAT` correspondientes.

---

## 3. Manejo de Excepciones
El sistema cuenta con una jerarquía de excepciones personalizadas en el paquete `proyecto_cafeteria_g12.excepciones`, apoyada por la interfaz `ConSugerencia`, lo que permite informar al usuario mediante cuadros de diálogo **qué ocurrió** y **qué acción realizar para corregirlo**, evitando cierres abruptos.

* **`CafeteriaException`:** Clase base de la jerarquía de excepciones propias del dominio del negocio.
* **`DatoInvalidoException`:** Se utiliza en `Input.java` y `Formulario.java` al validar entradas del usuario (campos vacíos, valores negativos o errores de conversión numérica al capturar `NumberFormatException`).
* **`StockInsuficienteException`:** Se utiliza en `Inventario.java` y `GestorVentas.java` cuando se intenta agregar a un pedido una cantidad de unidades superior al stock disponible.
* **`EntidadNoEncontradaException`:** Se utiliza en los flujos de búsqueda, edición y eliminación (`MenuProductos.java`, `MenuPedidos.java`) cuando el código o identificador ingresado no existe.
* **`OperacionNoPermitidaException`:** Se utiliza en `GestorVentas.java` y `MenuPedidos.java` para bloquear acciones incompatibles con el estado actual de un pedido (por ejemplo, modificar o cancelar un pedido ya pagado o entregado).
* **`PersistenciaException`:** Se utiliza en `Persistencia.java` para encapsular y controlar fallos de entrada/salida o deserialización (`IOException`, `ClassNotFoundException`), asegurando el cierre correcto de flujos mediante bloques `finally` / *try-with-resources*.

---

## 4. Estructura del Proyecto
```text
src/
└── proyecto_cafeteria_g12/
    ├── Proyecto_Cafeteria_G12.java      # Clase principal (punto de entrada main)
    ├── modelo/                          # Entidades del dominio (Serializable)
    │   ├── Producto.java                # Clase abstracta base
    │   ├── Bebida.java                  # Subclase de Producto
    │   ├── Alimento.java                # Subclase de Producto
    │   ├── Servicio.java                # Interfaz de preparación
    │   ├── Pedido.java                  # Gestión de órdenes
    │   ├── DetallePedido.java           # Líneas de detalle del pedido
    │   ├── EstadoPedido.java            # Enumeración de estados
    │   ├── Venta.java                   # Registro de venta concretada
    │   ├── MetodoPago.java              # Enumeración de métodos de pago
    │   ├── MovimientoInventario.java    # Historial de cambios de stock
    │   └── TipoMovimiento.java          # Enumeración de tipos de movimiento
    ├── gestion/                         # Lógica de negocio y coordinación
    │   ├── Contexto.java                # Inicialización y sincronización con persistencia
    │   ├── Inventario.java              # Administración de catálogo y stock
    │   ├── GestorVentas.java            # Procesamiento de pedidos y ventas
    │   └── Bitacora.java                # Registro de auditoría del sistema
    ├── persistencia/                    # Capa de almacenamiento en archivos .DAT
    │   └── Persistencia.java            # Serialización y deserialización de objetos
    ├── excepciones/                     # Jerarquía de excepciones personalizadas
    │   ├── CafeteriaException.java
    │   ├── ConSugerencia.java
    │   ├── DatoInvalidoException.java
    │   ├── EntidadNoEncontradaException.java
    │   ├── OperacionNoPermitidaException.java
    │   ├── PersistenciaException.java
    │   └── StockInsuficienteException.java
    ├── ui/                              # Interfaz gráfica de usuario (JOptionPane)
    │   ├── MenuProductos.java
    │   ├── MenuPedidos.java
    │   ├── MenuVentas.java
    │   ├── Vistas.java
    │   └── Edicion.java
    └── util/                            # Utilidades de entrada, formato y mensajes
        ├── Input.java
        ├── Formulario.java
        ├── Campos.java
        ├── Formato.java
        ├── Mensajes.java
        └── Pantalla.java
```

---

## 5. Requisitos e Instrucciones de Ejecución
1. **Requisitos:** Java Development Kit (**JDK 17 o superior**) y **Apache NetBeans IDE**.
2. **Apertura:** Abrir la carpeta raíz del proyecto desde Apache NetBeans (`File > Open Project`).
3. **Ejecución:** Compilar y ejecutar la clase principal `proyecto_cafeteria_g12.Proyecto_Cafeteria_G12`.
