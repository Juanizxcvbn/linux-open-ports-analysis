# Linux Open Ports Analysis

## Objetivo

Este laboratorio muestra cómo identificar los servicios que están escuchando conexiones en un sistema Linux utilizando una herramienta nativa.

## Comando utilizado

```bash
sudo ss -tulnp
```

## ¿Qué muestra este comando?

- Puertos TCP y UDP abiertos.
- Servicios en estado LISTEN.
- PID del proceso.
- Nombre del programa.

## Video demostrativo

https://youtube.com/shorts/2ExvF-k4qzY

## Herramientas utilizadas

- Kali Linux
- Linux
- ss
- Terminal

## Aprendizajes

- Identificar servicios expuestos.
- Relacionar puertos con procesos.
- Comprender la superficie de ataque de un sistema Linux.
## Caso real: puerto 80 ocupado por proceso Python

Durante una práctica en Kali Linux, se detectó que el puerto 80 estaba en uso 
antes de poder levantar un servicio web esperado (Apache).

### Comando utilizado

​```
sudo ss -tulnp | grep -E ':80|:443'
​```

### Captura del hallazgo 
<img width="635" height="162" alt="image" src="https://github.com/user-attachments/assets/82624f8f-e803-4444-b859-9144b545d180" />


<!-- Pegá acá tu captura -->
![Puerto 80 ocupado](RUTA_DE_TU_IMAGEN.png)

### Diagnóstico

El output mostró el puerto 80 en estado `LISTEN`, ocupado por un proceso 
identificado como `python` (PID 1407), en lugar del servicio esperado.

### Resolución

- Se identificó el proceso responsable con el PID obtenido en la columna `users`.
- Se verificó qué proceso era exactamente con:

​```
ps -p 1407 -f
​```

- Se finalizó el proceso (si correspondía) con:

​```
sudo kill -9 1407
​```

### Relevancia para seguridad (SOC)

Verificar qué procesos escuchan en puertos estándar (80, 443, etc.) es una 
práctica clave de monitoreo. Un atacante podría levantar un servicio no 
autorizado en un puerto común para camuflar tráfico malicioso como si fuera 
tráfico web legítimo. Este tipo de chequeo permite detectar procesos 
inesperados y actuar antes de que representen un riesgo.
