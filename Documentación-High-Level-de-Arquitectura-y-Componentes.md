# Arquitectura General
La arquitectura de la aplicación sigue un enfoque basado en Clean Architecture, separando claramente los diferentes layers y responsabilidades del sistema.

## Layers Principales

### 1. User Domain Layer:

**User Entity:** Representa a los usuarios con sus atributos, métodos y reglas de negocio asociadas.

**User Repository:** Define las operaciones para gestionar los usuarios, como crear, leer, actualizar y eliminar (CRUD).

**User Services:** Contiene la lógica de negocio relacionada con la gestión de usuarios, la validación, etc.

