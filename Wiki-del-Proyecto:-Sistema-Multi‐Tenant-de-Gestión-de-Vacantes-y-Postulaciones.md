# Bienvenida

¡Bienvenidos al Sistema Multi-Tenant de Gestión de Vacantes y Postulaciones! Este proyecto tiene como objetivo proporcionar una plataforma moderna y escalable para la gestión de ofertas de trabajo y registro de candidatos, mediante la implementación de una arquitectura multi-tenant centralizada.


## Tabla de Contenidos

* [Descripción General](https://github.com/StarTalent/startalent-doc/wiki/_new#descripci%C3%B3n-general)
* [Alcance del Proyecto MVP](https://github.com/StarTalent/startalent-doc/wiki/_new#alcance-del-proyecto-mvp)
* [Tecnologías Utilizadas](https://github.com/StarTalent/startalent-doc/wiki/_new#tecnolog%C3%ADas-utilizadas)
* [Estructura del Proyecto](https://github.com/StarTalent/startalent-doc/wiki/_new#estructura-del-proyecto)
* [Modelo de Datos](https://github.com/StarTalent/startalent-doc/wiki/_new#modelo-de-datos)
* [Fases del Desarrollo](https://github.com/StarTalent/startalent-doc/wiki/_new#fases-del-desarrollo)
* [Contribución](https://github.com/StarTalent/startalent-doc/wiki/_new#contribuci%C3%B3n)

### Enlace al Proyecto de GitHub

Puedes seguir el progreso del proyecto en nuestro tablero Kanban en GitHub:
[Proyecto StarTalent en GitHub](https://github.com/orgs/StarTalent/projects/1)

### Descripción General

El Sistema Multi-Tenant de Gestión de Vacantes y Postulaciones es una plataforma que permite a múltiples clientes (tenants) gestionar sus vacantes y candidatos de manera centralizada y personalizada. El sistema se basa en una arquitectura API REST desarrollada en Spring Boot, utilizando un panel administrativo en Vaadin y un frontend público con Thymeleaf.

Cada cliente tiene su propio dominio o subdominio, lo que permite mostrar una experiencia personalizada en el sitio público de vacantes. Los administradores pueden gestionar las vacantes y los candidatos desde el panel administrativo, mientras que los candidatos pueden registrarse y postularse a las vacantes desde el sitio público.

### Alcance del Proyecto MVP

El Producto Mínimo Viable (MVP) se enfoca en entregar las funcionalidades esenciales que permitirán a los clientes gestionar sus vacantes y a los candidatos postularse. El MVP está diseñado para simplificar la operación y mantenimiento del sistema, así como para sentar las bases de futuras mejoras y expansiones.

### Funcionalidades Principales del MVP

Autenticación y Autorización de Usuarios:
* Inicio de sesión seguro con roles (administradores, reclutadores).
* Gestión de usuarios con permisos específicos por tenant.

Soporte Multi-Tenant:
* Aislamiento de datos por cliente utilizando el campo account.
* Personalización del branding (logo, colores) según el dominio o subdominio.
* Identificación automática del tenant en función del dominio/subdominio.

Panel Administrativo con Vaadin:
* Gestión de vacantes: Crear, editar, y archivar vacantes.
* Gestión de postulaciones: Visualización y seguimiento de los candidatos.
* Notificaciones internas: Alerta sobre nuevas postulaciones o cambios en las vacantes.

Sitio Público con Thymeleaf:
* Listado  de vacantes disponibles con filtros por categoría, ubicación y palabras clave.
* Registro de candidatos y postulación en línea.
* Interfaz responsiva adaptada a móviles y escritorio.

Seguridad y Cumplimiento:
* Implementación de buenas prácticas de seguridad (SSL, validación de datos, protección contra ataques de inyección).

### Funcionalidades Deseables

* Notificaciones por correo electrónico al candidato después de postularse.
* Búsqueda avanzada de vacantes.
* Soporte multilingüe (español, inglés).

### Tecnologías Utilizadas

El proyecto utiliza las siguientes tecnologías para lograr su funcionalidad:

* Spring Boot: Framework de desarrollo backend que facilita la creación de API REST escalables y rápidas.
* Spring Security: Autenticación y autorización para controlar el acceso de usuarios al sistema.
* Vaadin: Utilizado en el panel administrativo para la gestión de vacantes y postulaciones, proporcionando una interfaz rica basada en Java.
* Thymeleaf: Motor de plantillas HTML usado en el frontend público para mostrar las vacantes y gestionar el registro de candidatos.
* Tailwind CSS: Framework de CSS utilizado para lograr un diseño moderno y responsivo.
* jQuery: Para agregar interactividad en el frontend público (validación de formularios, AJAX).
* Base de Datos: Almacén centralizado de datos relacionales con soporte para multi-tenancy.

### Estructura del Proyecto

La estructura del proyecto sigue una arquitectura modular para facilitar el mantenimiento y escalabilidad:

* Backend: Proporciona los servicios REST para la gestión de vacantes, candidatos y usuarios.
* Panel Administrativo (Vaadin): Interfaz administrativa para gestionar el contenido de la plataforma.
* Frontend Público (Thymeleaf): Vistas públicas para que los candidatos consulten vacantes y se postulen.

### Modelo de Datos

El modelo de datos está diseñado para soportar la arquitectura multi-tenant, asegurando que cada tenant acceda solo a sus datos:

```sql
USER {
    Long id
    String username
    String password
    String email
    String account
}
ROLE {
    Long id
    String name
    String account
}
PRIVILEGE {
    Long id
    String name
    String account
}
CANDIDATE {
    Long id
    String name
    String email
    String resume
    String account
}
JOB_VACANCY {
    Long id
    String title
    String description
    String location
    String account
}
APPLICATION {
    Long id
    Date dateApplied
    String status
    String account
}
```

### Fases del Desarrollo

El desarrollo del proyecto sigue las siguientes fases, las cuales pueden ser visualizadas en el [Tablero Kanban](https://github.com/orgs/StarTalent/projects/1).