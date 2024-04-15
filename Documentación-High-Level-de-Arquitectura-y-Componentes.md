# Introducción

Este documento describe la arquitectura high level de la aplicación, los componentes utilizados y los criterios de evaluación seguidos durante el diseño y desarrollo del proyecto.


# Arquitectura General
La arquitectura de la aplicación se fundamenta en Clean Architecture, adoptando un enfoque que separa de manera clara y coherente los diferentes layers y responsabilidades del sistema. Esta arquitectura garantiza una implementación modular, escalable, mantenible y flexible de la aplicación, facilitando la separación, la organización y la gestión efectiva de los diferentes layers y componentes de la aplicación, y asegurando una estructura clara, coherente y robusta que permite la adaptación, la evolución y la optimización continua de la aplicación según las necesidades, los cambios y los desafíos del negocio y del mercado durante el ciclo de vida del desarrollo y la operación de la aplicación.

## Layers Principales

### 1. User Domain Layer:

**User Entity:** Representa a los usuarios con sus atributos, métodos y reglas de negocio asociadas.

**User Repository:** Define las operaciones para gestionar los usuarios, como crear, leer, actualizar y eliminar (CRUD).

**User Services:** Contiene los métodos de negocio relacionado con la gestión de usuarios, la validación, etc.

**User Services implementation:** Contiene la lógica de negocio relacionada con la gestión de usuarios, la validación, etc.

**User Controller:** Contiene todos los endpoints de la aplicación.

### 2. Tweet Domain Layer:

**Tweet Entity:** Representa los tweets con sus atributos, métodos y reglas de negocio asociadas.

**Tweet Repository:** Define las operaciones para gestionar los tweets, como crear, leer, actualizar y eliminar (CRUD).

**Tweet Service:** Contiene los metodos de negocio relacionada con la gestión de tweets, la validación de tweets, la búsqueda, etc.

**Tweet Service implementation :** Contiene la lógica de negocio relacionada con la gestión de tweets, como la validación de tweets, la búsqueda, etc.

### 3. Generic Domain Layer

**GlobalExceptionHandler:** se encarga de manejar y centralizar el manejo de errores y excepciones que pueden ocurrir durante la ejecución de la aplicación. Su propósito principal es capturar, procesar y responder adecuadamente a diferentes tipos de errores y excepciones para proporcionar respuestas consistentes y significativas a los clientes y usuarios de la aplicación.

**DTOS:** Define los DTOs necesarios para representar y estructurar los datos que se van a transferir entre diferentes partes de la aplicación.

# Tecnologías y Componentes

## Lenguaje de Programación
Se utilizó Java como lenguaje principal para el desarrollo de la aplicación.

# Infraestructura y Protocolos
**Base de Datos:** Se implementó una base de datos embebida H2 para simplificar el desarrollo y las pruebas. H2 Database

# Herramientas y Frameworks
Spring Boot: Utilizado para la creación de la aplicación y la inyección de dependencias.
JUnit y Mockito: Utilizados para escribir y ejecutar pruebas unitarias e integración.
maven: Utilizado para el manejo de las dependencias.
Contenedores: Se considera la implementación con contenedores Docker para facilitar el despliegue y la escalabilidad.









