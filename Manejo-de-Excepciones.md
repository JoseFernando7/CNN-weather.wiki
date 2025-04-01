# Documentación del Manejo de Excepciones

**Proyecto:** XPLORAE

**Fecha:** 30 de marzo de 2025

## Índice

1.  [Introducción](#1-introducción)
2.  [Estructura de Carpetas](#2-estructura-de-carpetas)
3.  [Tipos de Excepciones](#3-tipos-de-excepciones)

    3.1. [Personalizadas (ApiException)](#31-personalizadas-apiexception)

    3.2. [Automáticas (del Framework)](#32-automáticas-del-framework)

    3.3. [Tabla de Excepciones Personalizadas (ApiException)](#33-tabla-de-excepciones-personalizadas-apiexception)

    3.4. [Validaciones Automáticas](#34-validaciones-automáticas)
4.  [Cómo lanzar excepciones personalizadas](#4-cómo-lanzar-excepciones-personalizadas)
5.  [Respuesta de Error Estándar (ErrorResponse)](#5-respuesta-de-error-estándar-errorresponse)
6.  [Respuesta de Error Causa LOGS](#6-respuesta-de-error-causa-logs)
7.  [Excepciones Manejo Centralizado (GlobalExceptionHandler)](#7-excepciones-manejo-centralizado-globalexceptionhandler)
8.  [Ejemplos Prácticos](#8-ejemplos-prácticos)
    8.1. [Producto no encontrado](#81-producto-no-encontrado)
    8.2. [Error de validación](#82-error-de-validación)
9.  [Buenas Prácticas y Consejos](#9-buenas-prácticas-y-consejos)

---

## 1. Introducción

Este documento explica en detalle cómo funciona y cómo utilizar el sistema de manejo de excepciones en el proyecto Gestión de Productos. El objetivo es mantener la consistencia en las respuestas HTTP y facilitar la rápida identificación de errores.

## 2. Estructura de Carpetas

La estructura definida para el manejo de excepciones es la siguiente:

```
1   common/exception/
2   |-- ApiException.java
3   |-- handler
4   | |-- GlobalExceptionHandler.java
5   |-- generics
6   | |-- BadRequestException.java
7   | |-- ConflictException.java
8   | |-- ForbiddenException.java
9   | |-- InternalServerErrorException.java
10  | |-- NotFoundException.java
11  | |-- UnauthorizedException.java
12  |-- specific
13  | |-- InvalidTokenException.java
14  | |-- ResourceNotFoundException.java
15  | |-- UsernameAlreadyExistsException.java
16  |-- model
17  |-- ErrorResponse.java
```


## 3. Tipos de Excepciones

### 3.1. Personalizadas (ApiException)
Las excepciones personalizadas extienden la clase abstracta `ApiException`, que permite especificar un `HttpStatus`:

```
throw new NotFoundException("Producto no encontrado.");
```

Para excepciones externas, usar con causa:

```
throw new InternalServerErrorException("Error externo.", ex);
```

Cada excepción personalizada define un HttpStatus específico.

Ejemplo:

```
public class NotFoundException extends ApiException {
    public NotFoundException(String message) {
        super(message, HttpStatus.NOT_FOUND);
    }
}
```

### 3.2. Automáticas (del Framework)
Manejadas automáticamente por Spring y MongoDB:

| Excepción Automática                                              | Situación                                             | Código HTTP               |
|-------------------------------------------------------------------|-------------------------------------------------------|---------------------------|
| `BadCredentialsException`                                         | Credenciales inválidas (Spring Security)              | 401 Unauthorized          |
| `AccessDeniedException`                                           | Acceso prohibido (Spring Security)                    | 403 Forbidden             |
| `AuthenticationException`                                         | Problema general de autenticación (Spring Security)   | 401 Unauthorized          |
| `HttpMessageNotReadableException`                                 | JSON inválido o mal formado                           | 400 Bad Request           |
| `HttpRequestMethodNotSupportedException`                          | Método HTTP incorrecto                                | 405 Method Not Allowed    |
| `MethodArgumentNotValidException`                                 | Fallo en validación automática de campos (DTOs)       | 400 Bad Request           |
| `MethodArgumentTypeMismatchException`                             | Parámetro con tipo de dato incorrecto                 | 400 Bad Request           |
| `DuplicateKeyException (MongoDB)`                                 | Violación de clave única                              | 409 Conflict              |
| `DataAccessResourceFailureException (MongoDB)`                    | Servidor MongoDB no disponible                        | 503 Service Unavailable   |
| `BadCredentialsInvalidDataAccessApiUsageException (MongoDB)`      | Uso incorrecto o inválido de MongoDB                  | 500 Internal Server Error |


### 3.3 Tabla de Excepciones Personalizadas (ApiException)

| Excepción Personalizada                     | Situación                         | Código HTTP               |
|---------------------------------------------|-----------------------------------|---------------------------|
| `BadRequestException`                       | Solicitud mal formada o inválida  | 400 Bad Request           |
| `UnauthorizedException`                     | Autenticación requerida o fallida | 401 Unauthorized          |
| `ForbiddenException`                        | Acceso prohibido por permisos     | 403 Forbidden             |
| `NotFoundException`                         | Recurso no encontrado             | 404 Not Found             |
| `ConflictException`                         | Conflicto con recurso existente   | 409 Conflict              |
| `InternalServerErrorException`              | Error inesperado del servidor     | 500 Internal Server Error |
| `InvalidTokenException (specific)`          | Token inválido o expirado         | 400 Bad Request           |
| `ResourceNotFoundException (specific)`      | Recurso específico no encontrado  | 404 Not Found             |
| `UsernameAlreadyExistsException (specific)` | Nombre de usuario ya registrado   | 409 Conflict              |


### 3.4 Validaciones Automáticas
Usando anotaciones (@NotBlank, @Size, @Email, etc.):

| Anotación de Validación         | Explicación / Uso                                                                               |
|---------------------------------|-------------------------------------------------------------------------------------------------|
| `@NotNull`                      | El campo no debe ser null.                                                                      |
| `@NotEmpty`                     | El campo no debe ser null ni vacío (aplica a Strings, listas o arreglos).                       |
| `@NotBlank`                     | El campo tipo String no debe ser null, vacío ni espacios en blanco.                             |
| `@Size(min, max)`               | Tamaño o longitud del campo (String, listas, etc.) debe estar entre los límites especificados.  |
| `@Min(valor)`                   | Valor numérico mínimo permitido.                                                                |
| `@Max(valor)`                   | Valor numérico máximo permitido.                                                                |
| `@Positive`                     | El número debe ser estrictamente positivo.                                                      |
| `@PositiveOrZero`               | El número debe ser positivo o cero.                                                             |
| `@Negative`                     | El número debe ser estrictamente negativo.                                                      |
| `@NegativeOrZero`               | El número debe ser negativo o cero.                                                             |
| `@Email`                        | El campo debe ser un correo electrónico válido.                                                 |
| `@Pattern(regexp)`              | El campo debe coincidir con una expresión regular específica.                                   |
| `@Past`                         | Fecha/hora debe ser anterior a la actual.                                                       |
| `@Future`                       | Fecha/hora debe ser posterior a la actual.                                                      |
| `@AssertTrue`                   | El valor booleano debe ser true.                                                                |
| `@AssertFalse`                  | El valor booleano debe ser false.                                                               |
| `@Digits(integer, fraction)`    | Número con cantidad específica de dígitos enteros y decimales.                                  |

Spring lanza `MethodArgumentNotValidException` al validar anotaciones, este manejo está centralizado en el `GlobalExceptionHandler`.

```
1 @NotBlank(message = "Campo obligatorio.")
2 private String nombre;
```

## 4. ¿Cómo lanzar excepciones personalizadas?

Lanza excepciones desde los @Service, no desde controladores.

Excepción simple:

```
1 @Service
2 public class ProductoService {
3   public Producto getById(String id) {
4       return productoRepository.findById(id)
5           .orElseThrow(() -> new NotFoundException("Producto con ID: " + id + " no existe."));
6   }
7 }
```

Excepción con causa:

```
1  Service
2  public class PaymentService {
3
4       public void processPayment(PaymentRequest request) {
5           try {
6               paymentGateway.process(request);
7           } catch (GatewayTimeoutException ex) {
8               throw new ExternalServiceException("El servicio de pagos no responde, intente m s tarde.", ex);
9           }
10      }
11 }
```

## 5. Respuesta de Error Estándar (ErrorResponse)

Todas las respuestas tienen este formato JSON:

```
1 {
2   "timestamp": "2025-03-24T12:00:00",
3   "status": 404,
4   "error": "Not Found",
5   "message": "Producto con ID: 123 no existe.",
6   "path": "/api/productos/123",
7   "validationErrors": null
8 }
```

`validationErrors` solo aplica para errores de validación.

## 6. Respuesta de Error Causa LOGS

```
1 {
2   "timestamp": "2025-03-24T16:45:00",
3   "status": 500,
4   "error": "Internal Server Error",
5   "message": "No se pudo obtener el producto desde la API externa.",
6   "path": "/api/productos/externo/ABC123",
7   "validationErrors": null
8 }
```

El cliente recibe un mensaje amigable, pero en tus logs tienes toda la información detallada para depuración, gracias a que incluyes la causa (Throwable original).

```
1 InternalServerErrorException: No se pudo obtener el producto desde la API externa.
2 caused by: ExternalApiTimeoutException: Connection timed out after 5000ms
```

## 7. Excepciones Manejo Centralizado (GlobalExceptionHandler)

Centraliza todas las excepciones en un solo lugar, eliminando la necesidad de bloques try-catch en servicios o controladores.

## 8. Ejemplos Prácticos

### 8.1. Producto no encontrado

**Request:** 

`GET /api/productos/999`

**Response:** 

```
1 {
2   "timestamp": "2025-03-24T12:00:00",
3   "status": 404,
4   "error": "Not Found",
5   "message": "Producto no encontrado.",
6   "path": "/api/productos/999",
7   "validationErrors": null
8 }
```

### 8.2 Error de validación

**Request:**

`POST /api/productos`

```
1 { 
2    "nombre": "", 
3    "precio": -10 
4 }
```

**Response:**

```
1   {
2       "timestamp": "2025-03-24T12:00:00",
3       "status": 400,
4       "error": "Bad Request",
5       "message": "Errores de validaci n.",
6       "path": "/api/productos",
7       "validationErrors": {
8           "nombre": "Campo obligatorio.",
9           "precio": "El precio debe ser positivo."
10      }
11  }
```


## 9. Buenas Prácticas y Consejos

- Siempre lanzar excepciones desde `@Service`.
- Mensajes claros y específicos.
- Registrar logs detallados para facilitar la depuración.
- Al agregar nuevas excepciones, incluirlas en `GlobalExceptionHandler`