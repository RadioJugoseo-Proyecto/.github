# Radio Jugoseo

Proyecto académico de Desarrollo Fullstack II. Plataforma web para una radio digital, con programación radial, comunidad, gestión de usuarios y tienda en línea.

## Arquitectura

React y Vite se comunican mediante REST con un API Gateway de Spring Cloud. Los tres microservicios utilizan Java 17, Spring Boot y esquemas MySQL independientes.

| Componente | Puerto | Versión validada |
|---|---:|---|
| Frontend React | 5173 | [Frontend](https://github.com/RadioJugoseo-Proyecto/RadioJugoseo-Frontend/tree/main) |
| API Gateway | 8080 | [Gateway](https://github.com/RadioJugoseo-Proyecto/RadioJugoseo-API-Gateway/tree/main) |
| Usuarios y roles | 8081 | [Usuarios](https://github.com/RadioJugoseo-Proyecto/microservicio-usuarios/tree/main) |
| Programas y transmisiones | 8082 | [Programas](https://github.com/RadioJugoseo-Proyecto/MicroServicio-Programas/tree/main) |
| Tienda | 8083 | [Tienda](https://github.com/RadioJugoseo-Proyecto/microservicio-tienda/tree/main) |

## Funcionalidades

- Registro, autenticación JWT, renovación y permisos para Cliente, Locutor y Administrador.
- Parrilla radial, fichas de programas, emisiones simuladas y reproducción de audio externo.
- Catálogo, carrito, pedidos simulados, cancelaciones y restitución de stock.
- Interfaz responsiva con Bootstrap y documentación REST mediante Swagger.

## Testing

Resultados locales del 3 de diciembre de 2026:

| Módulo | Pruebas aprobadas | Cobertura de líneas |
|---|---:|---:|
| Frontend (Vitest) | 318 | 93,06 % |
| Usuarios (JaCoCo) | 48 | 91,81 % |
| Programas (JaCoCo) | 50 | 92,92 % |
| Tienda (JaCoCo) | 58 | 95,08 % |
| Gateway (JaCoCo) | 14 | 100 % |
| Total | 488 | — |

Regresión manual: 21 de 21 comprobaciones aprobadas. La cobertura del Gateway corresponde a sus dos clases Java propias. Las pruebas no equivalen a una auditoría integral de seguridad.

## Instalación

Consultar el README de cada módulo. Ejecutar MySQL, los tres microservicios, el Gateway y el frontend. Configurar las credenciales localmente y no publicar secretos. La instalación conjunta desde cero fue validada mediante Docker en Windows y Amazon Linux 2023.

## Despliegue y validación final

El sistema fue desplegado exitosamente en Amazon Web Services el 3 de diciembre de 2026.

- Instancia EC2 t3.medium con Amazon Linux 2023.
- Docker Engine, Docker Compose y Buildx.
- Siete contenedores: frontend, API Gateway, tres microservicios, MySQL y proxy HTTPS.
- Tres bases de datos independientes con almacenamiento persistente.
- Dirección IP elástica y certificado TLS emitido por Let's Encrypt.
- Acceso mediante HTTPS desde redes externas.
- Recuperación automática de los contenedores y conservación de datos después de detener e iniciar EC2.

### Regresión funcional

| Entorno | Comprobaciones aprobadas |
|---|---:|
| Integración local | 21/21 |
| Docker local | 16/16 |
| AWS EC2 | 18/18 |

Las comprobaciones manuales corresponden a distintas etapas de validación y pueden cubrir funcionalidades repetidas.

El despliegue incluye tres roles de demostración, seis productos, cuatro programas radiales y 19 horarios.

### Repositorio de despliegue

[RadioJugoseo-Deploy](https://github.com/RadioJugoseo-Proyecto/RadioJugoseo-Deploy)

Contiene la configuración Docker y los scripts de preparación reproducible para Windows y Linux.

La disponibilidad pública depende del laboratorio institucional AWS Academy y de la vigencia del certificado HTTPS.

## Estado

Implementación y regresión funcional completadas dentro del alcance académico. Los cinco módulos están integrados en `main` mediante merge commits; las ramas de trabajo y el historial se conservan. El contenido de cada versión integrada coincide con el código validado.

### Pull Requests finales fusionados

- [microservicio-usuarios](https://github.com/RadioJugoseo-Proyecto/microservicio-usuarios/pull/2)
- [MicroServicio-Programas](https://github.com/RadioJugoseo-Proyecto/MicroServicio-Programas/pull/2)
- [microservicio-tienda](https://github.com/RadioJugoseo-Proyecto/microservicio-tienda/pull/1)
- [RadioJugoseo-API-Gateway](https://github.com/RadioJugoseo-Proyecto/RadioJugoseo-API-Gateway/pull/1)
- [RadioJugoseo-Frontend](https://github.com/RadioJugoseo-Proyecto/RadioJugoseo-Frontend/pull/1)
