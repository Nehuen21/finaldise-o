# Análisis de Patrones de Diseño del Proyecto

Este documento detalla los patrones de diseño arquitectónicos y de software identificados en los diferentes directorios del proyecto FastAPI.

---

## 1. Directorio `controllers/`

Basado en el análisis del directorio `controllers/`, estos son los patrones de diseño utilizados:

### Template Method Pattern (vía Herencia)
Es el patrón más prominente. Permite definir el esqueleto de una operación en una clase base mientras se deja que las subclases redefinan ciertos pasos sin cambiar la estructura general.
* **Abstract Class (`BaseController`):** Define la interfaz base.
* **Concrete Template (`BaseControllerImpl`):** Implementa el "algoritmo" (el registro de rutas CRUD). Define cómo se manejan las solicitudes `GET`, `POST`, `PUT` y `DELETE` de manera genérica.
* **Concrete Implementations (`ClientController`, `ProductController`, etc.):** Proporcionan los detalles específicos (qué Schema y qué Service usar) pasándolos al constructor de la clase base.

### Factory Method Pattern (Enfoque funcional)
Los controladores usan un "Service Factory" para gestionar la creación de objetos de lógica de negocio.
* **Creator:** La clase `BaseControllerImpl`, que necesita un servicio para manejar las solicitudes.
* **Factory:** Un ejecutable (generalmente una función `lambda`) que se pasa al constructor del controlador. Permite crear una instancia fresca para cada solicitud, inyectando la sesión de la base de datos actual.

### Dependency Injection (DI)
La arquitectura depende en gran medida de la Inyección de Dependencias.
* **Constructor Injection:** Pasando el `schema` y `service_factory` al controlador cuando se inicializa.
* **Parameter Injection:** Usando el sistema `Depends()` de FastAPI para inyectar la sesión de la base de datos en los manejadores de rutas.

### Layered Architecture Pattern
Dicta el diseño de cada archivo en este directorio.
* **Presentation Layer (Controllers):** Maneja solicitudes HTTP, parseo y códigos de estado.
* **Service Layer:** Contiene la lógica de negocio.
* **Data Access Layer (Repositories):** Maneja consultas a la base de datos.
*(Los controladores solo hablan con la capa de Servicio, nunca con la base de datos directamente).*

---

## 2. Directorio `config/`

El directorio `config/` sirve como el "cerebro" de la infraestructura de la aplicación.

### Singleton Pattern (La regla de "Solo Uno")
Usado en `redis_config.py` para asegurar que la aplicación no abra cientos de conexiones innecesarias a Redis. Un método `__new__` intercepta la creación del objeto para devolver la instancia existente.

### Module-Level Singleton (El Módulo "Contenedor")
Usado en `database.py`. En Python, los módulos solo se ejecutan una vez cuando se importan por primera vez. Esto se aprovecha para crear un `engine` de base de datos global.

### Namespace Pattern (Constantes Organizadas)
Encontrado en `constants.py`. Agrupa "números mágicos" o cadenas de configuración relacionadas en clases estáticas que no están destinadas a ser instanciadas, mejorando el mantenimiento.

### Configuration Dictionary Pattern (Diseño impulsado por metadatos)
Usado en `logging_config.py`. En lugar de escribir código de configuración línea por línea, el estado del logger se define en un gran diccionario (`LOGGING_CONFIG`), el cual se pasa a una función de arranque (`setup_logging()`).

### Resource Provider Pattern (DI basado en Generadores)
Encontrado en `database.py` vía la función `get_db()`. Utiliza `yield` en lugar de `return` y un bloque `finally` para asegurar que cada solicitud a la API obtenga su propia transacción de base de datos que se cierra garantizadamente al terminar.

---

## 3. Directorio `middleware/`

Actúa como un "sistema de filtrado" para la API, interceptando solicitudes entrantes y respuestas salientes.

### Chain of Responsibility Pattern
En lugar de tener una función gigante para seguridad, logs y rate limiting, la lógica se divide en eslabones. Cada middleware hace su trabajo y luego llama a `call_next(request)` para pasar el control al siguiente eslabón, o corta la cadena si hay un error (ej. Rate Limiter devuelve 429).

### Decorator Pattern
Usado en `endpoint_rate_limiter.py`. Mientras que el middleware global protege toda la aplicación, los decoradores (ej. `@order_rate_limit`) se usan para proteger funciones específicas antes de que se ejecute su código original.

### Interceptor / Filter Pattern
Usado en `request_id_middleware.py`. Inyecta preocupaciones transversales (datos que deben estar en todas partes). Adjunta un ID único a `request.state`, lo registra en los logs y lo añade a las cabeceras HTTP de salida.

### Strategy Pattern (Detección de IP)
Dentro de `rate_limiter.py`. El middleware verifica múltiples cabeceras (`X-Forwarded-For`, `X-Real-IP`, host directo) en un orden de preferencia para determinar la IP del cliente según el entorno.

### Atomic Transaction / Pipeline Pattern
Usado en las interacciones con Redis dentro de `rate_limiter.py`. Agrupa múltiples comandos (ej. `incr` y `expire`) en un solo "lote" atómico para evitar condiciones de carrera (race conditions).

---

## 4. Directorio `models/`

Construido utilizando SQLAlchemy, maneja principalmente el patrón Data Mapper.

### Data Mapper Pattern (vía Declarative Base)
Los modelos son clases puras de Python que definen la estructura de los datos. SQLAlchemy maneja la traducción entre el objeto y la base de datos (separando la lógica de guardado, que recae en los Repositorios).

### Layer Supertype Pattern (vía `BaseModel`)
Una clase abstracta base (`BaseModel`) define campos comunes (como `id_key`). Otras clases heredan de ella para garantizar un sistema de "identidad" consistente.

### Enum Object Pattern
En `enums.py`. Reemplaza "números/cadenas mágicas" con valores constantes y legibles por humanos (ej. `Status.PENDING`), centralizando los estados posibles en un solo lugar.

### Association / Relationship Pattern
Los modelos definen cómo se conectan los datos usando `relationship` y `ForeignKey` de SQLAlchemy, permitiendo acceder a objetos relacionados en Python (ej. `product.category.name`) y manejando eliminaciones en cascada.

### Constraint / Specification Pattern
El proyecto usa restricciones a nivel de base de datos (`CheckConstraint`), como `stock >= 0`, asegurando las reglas de negocio lo más cerca posible de los datos para proteger su integridad.

---

## 5. Directorio `repositories/`

Desacopla la lógica de negocio de la tecnología de base de datos específica.

### Repository Pattern
Proporciona una interfaz similar a una colección para acceder a objetos de dominio. En lugar de escribir SQL en los servicios, se llama a métodos abstractos como `repository.save(model)`.

### Template Method Pattern
Al igual que los controladores, se usa la herencia (`BaseRepositoryImpl`) para manejar las operaciones CRUD estándar, mientras que los repositorios específicos (ej. `ClientRepository`) solo proveen el Modelo y el Schema.

### Strategy Pattern (Paginación y Seguridad)
El método `find_all` usa una estrategia de `offset` y `limit`. El método `update` implementa una estrategia de "Lista blanca", validando campos contra el modelo para prevenir Vulnerabilidades de Asignación Masiva.

### Unit of Work Pattern (Integración)
Gestionado por el `Session` de SQLAlchemy. El repositorio no es dueño de la conexión, utiliza `session.commit()` y `session.rollback()` para garantizar que si un servicio actualiza múltiples repositorios, todo se maneje en una única transacción.

### Abstract Factory Pattern (Implícito)
Los métodos del repositorio actúan como una fábrica, usando `self.schema.model_validate(model)` para transformar los datos en un objeto Pydantic seguro y validado antes de que abandone la capa.

---

## 6. Directorio `schemas/`

Usa **Pydantic v2** para crear una estricta "capa de validación" entre la base de datos cruda y los endpoints de la API.

### Data Transfer Object (DTO) Pattern
Los schemas actúan como DTOs, transportando datos entre la capa HTTP y la capa de Servicio sin exponer estructuras internas de la base de datos.

### Layer Supertype Pattern (vía `BaseSchema`)
`BaseSchema` centraliza la configuración compartida (como `from_attributes = True`) para que todos los schemas hijos hereden automáticamente la capacidad de leer atributos del modelo ORM.

### Specification / Validation Pattern
Las definiciones de campo de Pydantic actúan como especificaciones formales (ej. `gt=0`, `min_length=1`). Implementan una estrategia de "falla rápido" rechazando datos inválidos antes de llegar al controlador.

### Adapter / Anti-Corruption Layer Pattern
Sirven como un "adaptador" que traduce entre el mundo ORM (SQLAlchemy) y el mundo API (JSON), convirtiendo modelos complejos en objetos serializables y limpios.

### Dependency Inversion Principle (Solid D)
Los schemas definen la "forma" de los datos sin depender de la capa de base de datos. Usan enums, pero no importan modelos ORM.

### Association Pattern (Forward References)
Utiliza la guardia `TYPE_CHECKING` y referencias de cadena (anotaciones con comillas) para manejar relaciones circulares entre schemas sin causar bucles de importación.

---

## 7. Directorio `services/`

Es la **capa de lógica de negocio**. Se sitúa entre los Controladores y los Repositorios.

### Facade Pattern (Rol Principal)
Cada servicio actúa como una fachada que oculta la complejidad de los repositorios subyacentes, las sesiones de base de datos y la lógica de validación.

### Template Method Pattern (vía Herencia)
`BaseServiceImpl` implementa el flujo genérico. Servicios como `OrderService` anulan métodos específicos (como `save()`) para inyectar lógica de negocio antes de llamar a `super().save()`.

### Transaction Script Pattern
Organiza la lógica de negocio como una serie de procedimientos. Por ejemplo, en `OrderDetailService.save()`, toda la lógica para "comprar un producto" (validar, bloquear fila, chequear stock, deducir, crear) está en un método claro.

### Decorator / Wrapper Pattern (Capa de Caché)
Servicios como `ProductService` "envuelven" el comportamiento predeterminado de `get_all` con lógica de caché (Redis) sin modificar la clase base de forma transparente para el llamador.

### Singleton Pattern y Proxy Pattern (Cache Service)
`cache_service = CacheService()` actúa como un Singleton global importado por los servicios, funcionando como un proxy hacia Redis.

### Distributed Lock Pattern (Protección contra "Stampede")
`CacheService.get_or_set()` utiliza bloqueos distribuidos de Redis para resolver el problema de la "estampida" (thundering herd), asegurando que si un caché expira, solo un worker recalcule el valor mientras los demás esperan.

---

## 8. Directorio `utils/`

Aunque pequeño, contiene patrones transversales críticos para la aplicación.

### Decorator / Proxy Pattern (vía `SanitizedLogger`)
Envuelve el `logging.Logger` estándar para interceptar y sanear (redactar información sensible) cada mensaje antes de que llegue a los logs.

### Strategy Pattern (Redacción por Regex)
La lógica de redacción utiliza múltiples "estrategias" intercambiables (tuplas de patrón regex y reemplazo) para detectar diferentes tipos de datos sensibles (contraseñas, tarjetas, etc.).

### Error Identification / Correlation Pattern
Cada error genera un UUID trazable que conecta el error orientado al usuario con los logs internos. Al usuario se le muestra el ID corto, mientras que los detalles técnicos quedan en los logs.

### Facade / Convenience Pattern (`log_repository_error`)
Simplifica el registro de errores en repositorios proporcionando una llamada única de 4 parámetros en lugar de armar configuraciones complejas en cada captura de error.

### Factory Method Pattern (`get_sanitized_logger`)
Una función de fábrica que crea instancias de `SanitizedLogger` preconfiguradas, asegurando que todos los módulos tengan sanitización automática.

---

## 9. Archivo `main.py`

Es el punto de entrada de la aplicación y el **compositor** que conecta todo el sistema.

### Builder / Configuration Pattern (`create_fastapi_app`)
Una función dedicada construye y configura la aplicación FastAPI paso a paso, en lugar de hacerlo de manera global, permitiendo múltiples configuraciones (ej. pruebas vs. producción).

### Composite Pattern (Registro de Rutas)
Los controladores actúan como "hojas" que se componen en el "árbol" de la aplicación principal mediante `fastapi_app.include_router()`.

### Chain of Responsibility / Middleware Stack
Los middlewares se añaden en orden LIFO. Una solicitud pasa secuencialmente por el `RateLimiter`, luego `CORS`, luego `RequestID`, antes de llegar al controlador.

### Observer / Event Lifecycle Pattern
Ganchos (`hooks`) como `@fastapi_app.on_event` para observar el ciclo de vida, manejando conexiones de bases de datos y Redis limpiamente al inicio y apagado.

### Strategy / Adapter Pattern (Exception Handler)
Se registran manejadores personalizados que "atrapan" excepciones específicas globalmente (ej. `InstanceNotFoundError` se convierte a un JSON 404), evitando redundancia en los controladores.

### Mediator Pattern (Conexión indirecta)
`main.py` actúa como mediador central. Conecta controladores, middleware y base de datos sin que estos se conozcan entre sí, minimizando el acoplamiento.

---

## 10. Patrones de Manejo de Excepciones (Global)

### The Custom Exception (`InstanceNotFoundError`)
Clase personalizada simple para señalar que un registro no se encontró en la base de datos. Se usa en repositorios y servicios.

### The Global Catch-All (Handler Registration)
Ubicado en `main.py`. Atrapa cualquier `InstanceNotFoundError` en el ciclo de vida de la solicitud y lo convierte en una respuesta JSON `404` limpia.

### The Propagation Chain (Re-raise escalonado)
* Repositorio: Lanza la excepción.
* Servicio: La atrapa, agrega contexto en el log y la *vuelve a lanzar*.
* Controlador: Deja que suba.
* Handler Global: La convierte en HTTP 404.

### The "Fail Open" Safety Strategy
En middleware. Si la verificación de Redis falla (ej. Rate Limiter), el sistema deja pasar la solicitud en lugar de bloquear a todo el mundo (falla de forma segura/abierta).

### The Rollback Rescue Pattern
En repositorios, cada operación de escritura envuelve la base de datos en un `try/except`. Si hay un fallo, se ejecuta `session.rollback()` para deshacer cambios parciales e inconsistentes.
