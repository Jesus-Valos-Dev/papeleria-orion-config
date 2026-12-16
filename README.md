# Repositorio de configuración de Papelería Orión

Publica el contenido de esta carpeta en GitHub como `papeleria-orion-config`, rama `main`. Config Server descarga `config-data/` desde ese repositorio. Incluye los YAML de los servicios existentes y `ms-producto-service-development.yml`, además del puerto parametrizado para ejecutar Catálogo en 8081 y 8082.

Para probar balanceo, los tres archivos clave son:

- `config-data/ms-catalogo-service-development.yml`: `server.port: ${PORT:8081}` y un ID de instancia Eureka que incluye el puerto.
- `config-data/ms-producto-service-development.yml`: configura `ms-producto-service` en 8086 y su cliente Eureka.
- `config-data/ms-gateway-server-development.yml`: enruta `/producto/**` al servicio Producto mediante `lb://ms-producto-service`.

Feign desde `ms-producto-service` usa `ms-catalogo-service` como nombre lógico; Spring Cloud LoadBalancer distribuye las peticiones entre instancias registradas en Eureka.

No agregues contraseñas personales ni tokens a este repositorio. Las variables locales se sustituyen desde IntelliJ.

