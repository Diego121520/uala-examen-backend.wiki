# Introducción

Este documento describe la arquitectura high level de la aplicación, los componentes utilizados y los criterios de evaluación seguidos durante el diseño y desarrollo del proyecto.


# Arquitectura General
La arquitectura de la aplicación sigue un enfoque basado en Clean Architecture, separando claramente los diferentes layers y responsabilidades del sistema.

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









