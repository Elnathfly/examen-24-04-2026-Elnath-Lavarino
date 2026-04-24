# Arquitectura Web con Docker: Proxy Inverso y Balanceo de Carga

Este proyecto monta una infraestructura escalable utilizando Docker, con un proxy inverso Nginx que reparte el tráfico entre dos servidores backend.

## Diagrama de Arquitectura

       PETICIÓN (Puerto 80)
              │
              ▼
    ┌───────────────────────┐
    │     Proxy Nginx       │ (Container: proxy_server)
    │   (Balanceador)       │
    └──────────┬────────────┘
               │
      ┌────────┴────────┐
      ▼                 ▼
┌───────────┐     ┌───────────┐
│ Backend 1 │     │ Backend 2 │ (Containers: backend1, backend2)
└───────────┘     └───────────┘
      │                 │
      └────────┬────────┘
               ▼
      ┌─────────────────┐
      │ Volumen Común   │ (Carpeta: /html)
      │ (Contenido Web) │
      └─────────────────┘

## Pasos de la Configuración

1.  Red Interna: Se crea una red Docker (backend_net) para que los contenedores se comuniquen por nombre sin exponer los backends al exterior.
2.  Volumen Compartido: Se utiliza un bind mount de la carpeta ./html hacia los dos backends. Esto garantiza que ambos sirvan siempre el mismo contenido.
3.  Proxy Inverso: Configurado en el puerto 80 del host. Redirige el tráfico de forma equitativa (Round Robin) y añade la cabecera X-Backend para saber qué servidor responde.

## Sobre el Contenido (Personalización)

He elegido imágenes y vídeos de baloncesto porque es mi gran pasión. Me encanta el dinamismo de este deporte, el trabajo en equipo y la superación personal que representa cada canasta.

## Comandos Necesarios

Para levantar todo el entorno desde cero:

# 1. Iniciar los contenedores (en segundo plano)
docker-compose up -d

# 2. Verificar que los 3 contenedores están corriendo
docker ps

# 3. Comprobar el balanceo de carga (ver cabecera X-Backend)
curl.exe -I http://localhost

# 4. Detener y eliminar los contenedores
docker-compose down

---
Desarrollado por: Elnath Lavarino Lorenzo

## Capturas de Pantalla

En la carpeta capturas/ se incluyen las siguientes evidencias del funcionamiento del sistema:

1. Interfaz de la página web
Muestra la interfaz visual de la página web (Basketball Highlights) con el vídeo de LeBron James, la imagen y el nombre del desarrollador, servida a través del puerto 80.

![Interfaz Web](capturas/proxy.png)

2. Balanceo de carga
Captura de la terminal ejecutando curl -I http://localhost. Aquí se puede observar la cabecera personalizada X-Backend, que demuestra cómo el proxy alterna entre las IPs de los dos contenedores backend.

![Balanceo](capturas/balance.png)

3. Red interna
Resultado del comando docker network inspect, donde se detalla la configuración de la red privada. En esta red están conectados los tres contenedores (proxy_server, backend1, backend2), permitiendo su comunicación interna por nombre.

![Red](capturas/xarxa.png)
