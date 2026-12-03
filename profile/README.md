# Radio Jugoseo

Proyecto académico de Desarrollo Fullstack II. Plataforma web para una radio digital, con programación radial, comunidad, gestión de usuarios y tienda en línea.

## Arquitectura

React y Vite se comunican mediante REST con un API Gateway de Spring Cloud. Los tres microservicios utilizan Java 17, Spring Boot y esquemas MySQL independientes.

| Componente | Puerto | Versión validada |
|---|---:|---|
| Frontend React | 5173 | [Frontend](https://github.com/RadioJugoseo-Proyecto/RadioJugoseo-Frontend/tree/feature/integracion-tienda) |
| API Gateway | 8080 | [Gateway](https://github.com/RadioJugoseo-Proyecto/RadioJugoseo-API-Gateway/tree/feature/integracion-tienda) |
| Usuarios y roles | 8081 | [Usuarios](https://github.com/RadioJugoseo-Proyecto/microservicio-usuarios/tree/feature/testing-usuarios) |
| Programas y transmisiones | 8082 | [Programas](https://github.com/RadioJugoseo-Proyecto/MicroServicio-Programas/tree/feature/catalogo-programas-completo) |
| Tienda | 8083 | [Tienda](https://github.com/RadioJugoseo-Proyecto/microservicio-tienda/tree/feature/integracion-tienda-completa) |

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

Consultar el README de cada módulo. Ejecutar MySQL, los tres microservicios, el Gateway y el frontend. Configurar las credenciales localmente y no publicar secretos. La instalación conjunta desde cero aún no ha sido validada.

## Estado

Implementación y regresión funcional completadas dentro del alcance académico. Las versiones validadas están publicadas en ramas de trabajo; la integración definitiva en main está pendiente de revisión.

### Pull Requests finales

- [microservicio-usuarios](https://github.com/RadioJugoseo-Proyecto/microservicio-usuarios/pull/2)
- [MicroServicio-Programas](https://github.com/RadioJugoseo-Proyecto/MicroServicio-Programas/pull/2)
- [microservicio-tienda](https://github.com/RadioJugoseo-Proyecto/microservicio-tienda/pull/1)
- [RadioJugoseo-API-Gateway](https://github.com/RadioJugoseo-Proyecto/RadioJugoseo-API-Gateway/pull/1)
- [RadioJugoseo-Frontend](https://github.com/RadioJugoseo-Proyecto/RadioJugoseo-Frontend/pull/1)
