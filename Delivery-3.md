# Deliverable 2

## Tabla de Contenidos
- [Deployment Diagram](#1-deployment-diagram)
- [Component Diagram](#2-component-diagram)
- [Data Model](#3-data-model)
- [Mockups](#4-mockups)
- [Video](#5-video)
- [Project Management](#6-project-management)
  - [Weekly meetings](#61-weekly-meetings)
  - [Sprint Retrospective](#62-sprint-retrospective-)

---


# 1 Architecture & Data


## 1.1 Deployment Diagram
## 1.2 Component Diagram

![Diagrama de componentes ](https://github.com/user-attachments/assets/bbe6f291-aa61-4fcd-8829-e32d8f20ded0)

El siguiente diagrama de componentes representa la arquitectura lógica del sistema **VitalIA** al finalizar el Sprint 3. El objetivo principal del diagrama es mostrar los módulos principales del sistema, sus responsabilidades y cómo interactúan entre sí mediante interfaces bien definidas.

###  ¿Qué representa el diagrama?

Este diagrama refleja la **estructura modular** de VitalIA, basada en una arquitectura cliente-servidor:

- **Frontend VitalIA-UI**: Construido con Django Templates (HTML, CSS, JS). Este módulo se comunica con el backend mediante llamadas HTTP a interfaces REST.
- **Backend VitalIA**: Implementado en Django. Encargado de manejar la lógica de negocio, la integración con servicios externos y la persistencia de datos en la base de datos del sistema.
- **Base de datos VitalIA**: Repositorio central donde se almacena información de usuarios, citas, documentos, recordatorios, resultados de exámenes y medicamentos.
- **APIs externas**: El backend utiliza servicios externos como:
  - `PharmacySearchAPI`, que se conecta a Google Custom Search para buscar farmacias.
  - `NotificationServiceAPI`, que se conecta a servicios de Email/SMS para enviar recordatorios.

### Cambios realizados en el Sprint 3

- Se añadió una nueva **vista arquitectónica general** para clarificar la separación de capas y facilitar la comprensión del sistema completo.
- Se incorporaron **descripciones textuales** por módulo para evitar interpretaciones erróneas.
- Se mejoró la **notación UML**, asegurando el uso correcto de estereotipos (`<<interface>>`, `<<component>>`) y relaciones de dependencia.

### Propósito

Este diagrama busca facilitar la comprensión técnica del sistema, sirviendo como guía para desarrolladores, testers y demás miembros del equipo. Además, cumple con el requerimiento de mostrar cómo los componentes del sistema se integran entre sí, destacando la estructura interna y las dependencias clave.

## 1.3 Data Model

# 2 Corporate Image

# 3 Repository

# 4 Format for Acceptance and Usability Testing

# 5 Project Management
