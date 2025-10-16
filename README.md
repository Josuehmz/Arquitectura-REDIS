# Redis Publish-Subscribe con Spring Boot
## Autor: Josué Hernandez
## Descripción

Este proyecto implementa el patrón Publish-Subscribe utilizando Redis como message broker y Spring Boot como framework de aplicación. Se trata de una demostración práctica donde un productor envía mensajes a un canal de Redis y múltiples listeners reciben estos mensajes de manera asíncrona y simultánea.

## Arquitectura

La arquitectura implementada sigue el siguiente diseño:

```
Listeners  ───┐
              │
Listeners  ───┤──→ ListenerContainer ──→ Connection ──→ Redis
              │                                          /Topic
Listeners  ───┘

Producer ──→ Template ──→ Connection ──→ Redis
                                         /Topic
```

En esta arquitectura:
- Múltiples **Listeners** se suscriben a un tópico específico a través de un contenedor centralizado
- El **ListenerContainer** gestiona las suscripciones y distribuye los mensajes de forma asíncrona
- El **Producer** publica mensajes usando un template de Redis
- Todos los componentes se conectan a Redis a través de una **Connection** única y multiplexada
- La comunicación se realiza sobre un **Topic** denominado "PSChannel"

## Estructura del Proyecto

### Configuración Maven (pom.xml)

El proyecto utiliza Maven como gestor de dependencias con las siguientes librerías principales:

- **spring-boot-starter-data-redis (2.3.1.RELEASE)**: Proporciona integración completa con Redis
- **javax.inject (1)**: Permite inyección de dependencias mediante anotación `@Inject`
- **Java 8**: Versión del compilador

### Componentes Principales

#### PSRedisPrimerAppStarter
Clase principal de la aplicación marcada con `@SpringBootApplication`. Inicia el contexto de Spring Boot y arranca todos los componentes necesarios.

**Ubicación**: `co.edu.escuelaing.redispubsubprimer`

#### PSRedisConnectionConfiguration
Clase de configuración que establece la conexión con el servidor Redis. Lee las propiedades de configuración desde `application.properties` y crea un bean `LettuceConnectionFactory` que maneja el pool de conexiones.

**Características**:
- Utiliza `@Configuration` para definir beans de Spring
- Lee propiedades con `@PropertySource` y `@Value`
- Configura host y puerto del broker Redis

**Ubicación**: `co.edu.escuelaing.redispubsubprimer.connection`

#### PSRedisListenerContainer
Componente que extiende `RedisMessageListenerContainer`. Proporciona un contenedor para gestionar múltiples listeners de manera eficiente.

**Ventajas del contenedor**:
- Comportamiento asíncrono para la recepción de mensajes
- Gestión automática del ciclo de vida de las conexiones
- Multiplexación: usa una sola conexión para todos los listeners (más eficiente que Redis nativo)
- Distribución de mensajes a través de un executor de tareas

**Ubicación**: `co.edu.escuelaing.redispubsubprimer.connection`

#### PSRedisTemplate
Extiende `StringRedisTemplate` para simplificar las operaciones de publicación y suscripción con mensajes de tipo String. Este template maneja automáticamente la serialización y deserialización de datos.

**Ubicación**: `co.edu.escuelaing.redispubsubprimer.connection`

#### Receiver
Clase receptora que extiende `MessageListenerAdapter`. Cada instancia representa un listener independiente que recibe mensajes del canal.

**Características importantes**:
- Scope `SCOPE_PROTOTYPE`: permite crear múltiples instancias independientes
- Contador atómico (`AtomicInteger`): garantiza thread-safety al contar mensajes
- Método `receiveMessage(String message)`: callback que se invoca al recibir un mensaje
- Cada instancia mantiene su propio estado y contador

**Ubicación**: `co.edu.escuelaing.redispubsubprimer.receiver`

#### Producer
Implementa `CommandLineRunner` para ejecutarse automáticamente al iniciar la aplicación.

**Flujo de ejecución**:
1. Obtiene 7 instancias de `Receiver` del `ApplicationContext`
2. Registra cada receiver en el contenedor para escuchar el tópico "PSChannel"
3. Espera 500ms para que los listeners se inicialicen
4. Envía 6 mensajes secuenciales usando `template.convertAndSend()`
5. Finaliza la aplicación con `System.exit(0)`

**Ubicación**: `co.edu.escuelaing.redispubsubprimer.producer`

### Configuración (application.properties)

Archivo ubicado en `src/main/resources/application.properties`:

```properties
redis.broker.hostname=localhost
redis.broker.port=45000
```

**Nota**: El puerto por defecto de Redis es 6379, pero se utiliza 45000 para el mapeo con Docker.

## Requisitos

- Java 8 o superior
- Maven 3.x
- Docker Desktop (para ejecutar Redis)

## Instalación y Ejecución

### 1. Iniciar Redis con Docker

Se debe ejecutar una instancia de Redis en un contenedor Docker:

```bash
docker run --name some-redis -p 45000:6379 -d redis
```

Desglose del comando:
- `--name some-redis`: asigna nombre al contenedor
- `-p 45000:6379`: mapea el puerto 6379 (Redis) al puerto 45000 (host)
- `-d`: ejecuta en modo daemon (background)
- `redis`: imagen oficial de Redis

**Importante**: Docker Desktop debe estar ejecutándose antes de correr este comando.

### 2. Compilar el Proyecto

```bash
mvn clean compile
```

### 3. Ejecutar la Aplicación

Opción 1 - Usando Maven:
```bash
mvn spring-boot:run
```

Opción 2 - Ejecutando el JAR:
```bash
mvn clean package
java -jar target/RedisPubSubPrimer-1.0-SNAPSHOT.jar
```

### Salida Esperada

La aplicación mostrará en consola la publicación y recepción de mensajes:

```
Sending message... 1
Sending message... 2
<hashcode>. Received <Hello from Redis! Message 1>
<hashcode>. Received <Hello from Redis! Message 1>
<hashcode>. Received <Hello from Redis! Message 2>
...
```

Cada mensaje publicado es recibido por los 7 listeners, demostrando el patrón fan-out del modelo Pub/Sub.

## Gestión del Contenedor Redis

Detener el contenedor:
```bash
docker stop some-redis
```

Eliminar el contenedor:
```bash
docker rm some-redis
```

Verificar contenedores en ejecución:
```bash
docker ps
```

## Conceptos Clave

### Patrón Publish-Subscribe
Modelo de mensajería donde los emisores (publishers) publican mensajes sin conocer a los receptores, y los suscriptores (subscribers) reciben mensajes de canales de interés sin conocer a los emisores.

**Ventajas**:
- Desacoplamiento entre productores y consumidores
- Escalabilidad horizontal (agregar/quitar subscribers dinámicamente)
- Comunicación asíncrona y no bloqueante

### Redis como Message Broker
Redis actúa como intermediario gestionando canales de comunicación. Cuando un mensaje se publica en un canal, Redis lo replica a todos los suscriptores activos de ese canal.

### Conexión Multiplexada
A diferencia del cliente Redis nativo (que requiere una conexión por suscripción), Spring Data Redis utiliza `RedisMessageListenerContainer` que mantiene una única conexión compartida entre todos los listeners, optimizando recursos.

### Thread Safety
El uso de `AtomicInteger` en la clase `Receiver` garantiza operaciones atómicas de incremento sin necesidad de sincronización explícita, crucial en entornos multi-threaded.

### Scope Prototype
El scope `SCOPE_PROTOTYPE` indica a Spring que debe crear una nueva instancia del bean cada vez que se solicita, en contraste con el scope singleton por defecto. Esto permite que cada listener mantenga su propio estado independiente.

## Casos de Uso

Este patrón es útil en:
- Sistemas de notificaciones en tiempo real
- Arquitecturas de microservicios (eventos de dominio)
- Actualización de cachés distribuidas
- Sincronización de datos entre servicios
- Broadcasting de eventos del sistema
- Chat y mensajería instantánea

## Tecnologías

- **Java 8**: Lenguaje de programación
- **Spring Boot 2.3.1.RELEASE**: Framework de aplicación
- **Spring Data Redis**: Abstracción sobre clientes Redis
- **Lettuce**: Cliente Redis reactivo (incluido en Spring Data Redis)
- **SLF4J**: Fachada de logging
- **Docker**: Containerización de Redis
- **Maven**: Gestión de dependencias y build

