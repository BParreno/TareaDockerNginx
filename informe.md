# Informe - Tarea Autónoma Semana 2: Despliegue de Servidores Nginx con Docker

## 1. Introducción y Objetivo

El objetivo de esta tarea fue demostrar la capacidad de desplegar y personalizar múltiples servidores web de manera eficiente utilizando contenedores Docker. Específicamente, se requirió la creación de dos contenedores Nginx, configurando cada uno con un contenido HTML diferente (Institucional y Personal) y exponiéndolos en puertos distintos del sistema anfitrión.

## 2. Desarrollo de la Práctica (Proceso y Comandos)

La práctica se llevó a cabo utilizando la terminal de comandos (CMD) de Windows 11 y la herramienta Docker Desktop.

### 2.1 Preparación y Despliegue de Contenedores

La primera etapa consistió en el despliegue de las instancias de Nginx, utilizando diferentes puertos para evitar conflictos y facilitar el acceso:

| Comando Ejecutado | Función |
| :--- | :--- |
| `mkdir TareaDockerNginx` / `cd TareaDockerNginx` | Creación y navegación a la carpeta de trabajo. |
| `docker run -d --name nginx1 -p 8089:80 nginx` | Despliega el contenedor institucional (`nginx1`), mapeado al puerto **8089**. |
| `docker run -d --name nginx2 -p 8090:80 nginx` | Despliega el contenedor personal (`nginx2`), mapeado al puerto **8090**. |

### 2.2 Personalización de Contenido (docker cp)

Se utilizó el comando `docker cp` para extraer los archivos HTML por defecto de cada contenedor, editarlos en el sistema anfitrión y luego devolverlos:

| Comando Ejecutado | Función |
| :--- | :--- |
| `docker cp nginx1:/usr/share/nginx/html/index.html ./index1.html` | Copia el archivo por defecto de `nginx1` al anfitrión, renombrándolo. |
| `docker cp nginx2:/usr/share/nginx/html/index.html ./index2.html` | Copia el archivo por defecto de `nginx2` al anfitrión, renombrándolo. |
| *(Edición de index1.html e index2.html)* | Modificación del contenido HTML y ajuste de la codificación (UTF-8) para acentos. |
| `docker cp ./index1.html nginx1:/usr/share/nginx/html/index.html` | Devuelve el contenido institucional al contenedor `nginx1`. |
| `docker cp ./index2.html nginx2:/usr/share/nginx/html/index.html` | Devuelve el contenido personal al contenedor `nginx2`. |

## 3. Verificación y Resultados

La verificación se realizó accediendo a los puertos mapeados desde un navegador web:

* **Servidor Institucional (8089):** Contenido cargado y visible en `http://localhost:8089`.
* **Servidor Personal (8090):** Contenido cargado con la información de hobby visible en `http://localhost:8090`.

Ambos servidores demostraron independencia de contenido y correcta exposición de puertos, confirmando el aislamiento provisto por Docker.

## 4. Conclusiones y Herramientas

Esta práctica valida la utilidad de la contenerización como una herramienta eficiente para el despliegue rápido y reproducible de servicios web (servidores Nginx). La herramienta clave es **Docker**, que permite aislar el entorno operativo y las dependencias (el servidor Nginx) del sistema anfitrión. El comando **`docker cp`** fue esencial para la interacción y personalización del contenido.

## 5. Entrega

Los siguientes archivos se adjuntan al repositorio de GitHub:

* **`informe.md`** (Este documento).
* **`audio_reflexion.mp3`** (Archivo de audio de 60 segundos con la reflexión solicitada).
* Los archivos HTML modificados (`index1.html` y `index2.html`) son visibles en el repositorio para referencia.