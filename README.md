# 🐳 Infraestructura Web con Docker Compose

Despliegue de una infraestructura web completa usando exclusivamente imágenes oficiales de Docker Hub. Incluye proxy inverso nginx, balanceo de carga round-robin entre dos backends, red interna aislada y volumen compartido con el contenido multimedia.

---

## 📐 Arquitectura

```
                        ┌─────────────────────────────────────────┐
                        │           RED: frontend (bridge)         │
                        │                                          │
   ┌──────────┐         │        ┌─────────────────┐              │
   │ Navegador│─────────┼────────│   nginx-proxy   │              │
   │ :80      │         │        │  (puerto 80)    │              │
   └──────────┘         │        └────────┬────────┘              │
                        │                 │                        │
                        └─────────────────┼────────────────────────┘
                                          │
                        ┌─────────────────┼────────────────────────┐
                        │   RED: backend (bridge · internal:true)  │
                        │                 │                        │
                        │        ┌────────┴────────┐               │
                        │        │  Round-Robin LB  │               │
                        │        └────────┬─────────┘               │
                        │          ┌──────┴──────┐                  │
                        │          │             │                  │
                        │     ┌────┴───┐   ┌────┴───┐              │
                        │     │  web1  │   │  web2  │              │
                        │     │ :80    │   │ :80    │              │
                        │     └────┬───┘   └────┬───┘              │
                        │          └──────┬──────┘                  │
                        │                 │                        │
                        └─────────────────┼────────────────────────┘
                                          │
                                  ┌───────┴────────┐
                                  │  web-content   │
                                  │ (volumen bind) │
                                  │  index.html    │
                                  │  images.jpg    │
                                  │  video.mp4     │
                                  └────────────────┘
```

---

## 🧠 Por qué esta estructura de red

### Dos redes separadas: `frontend` y `backend`

Se utilizan dos redes Docker distintas con un propósito claro de **segmentación**:

| Red | Tipo | Quién la usa | Por qué |
|-----|------|--------------|---------|
| `frontend` | bridge (público) | nginx-proxy | Permite recibir tráfico externo en el puerto 80 |
| `backend` | bridge + `internal: true` | nginx-proxy, web1, web2 | Aísla los backends del exterior completamente |

La clave es `internal: true` en la red `backend`: Docker bloquea cualquier tráfico que no provenga de contenedores dentro de esa misma red. Los backends **no tienen acceso a internet** y **no son accesibles directamente desde fuera**. Solo el proxy, que está en ambas redes, puede comunicarse con ellos.

### Por qué un proxy inverso nginx

- **Punto único de entrada**: solo el puerto 80 del proxy queda expuesto al host.
- **Balanceo de carga**: distribuye las peticiones entre `web1` y `web2` con el algoritmo round-robin (por defecto en nginx), sin configuración adicional.
- **Escalabilidad**: añadir un `web3` solo requiere una línea en `docker-compose.yml` y otra en `nginx.conf`.
- **Imagen oficial**: `nginx:stable` de Docker Hub, sin dependencias externas.

### Volumen compartido (bind mount)

Ambos backends montan la misma carpeta `./web-content` del host. Esto garantiza que:
- Sirven exactamente el mismo contenido.
- Actualizar un archivo en `web-content/` se refleja en tiempo real en ambos backends sin reiniciar contenedores.

---

## 📁 Estructura del repositorio

```
.
├── docker-compose.yml          # Orquestación completa
├── nginx-proxy/
│   └── nginx.conf              # Configuración del proxy inverso y upstream
├── web.conf                    # Configuración nginx para los backends (MIME types)
├── web-content/
│   ├── index.html              # Página web principal
│   ├── images.jpg              # Imagen del proyecto
│   └── video.mp4               # Vídeo demostrativo
└── README.md
```

---

## 🚀 Despliegue — instrucciones completas

### Requisitos previos

```bash
# Verificar que Docker está instalado
docker --version
docker compose version

# Si no está instalado:
sudo apt update && sudo apt install -y docker.io docker-compose-plugin
sudo systemctl enable --now docker
sudo usermod -aG docker $USER   # cerrar sesión y volver a entrar
```

### 1. Clonar el repositorio

```bash
git clone https://github.com/Kelvier/proxyinvers.git

```

### 2. Ajustar permisos del contenido web

```bash
chmod 755 web-content/
chmod 644 web-content/*
```

### 3. Levantar la infraestructura

```bash
docker compose up -d
```

### 4. Verificar que los tres contenedores están corriendo

```bash
docker compose ps
```

Salida esperada:

```
NAME           STATUS          PORTS
nginx-proxy    Up              0.0.0.0:80->80/tcp
web1           Up              (sin puertos públicos)
web2           Up              (sin puertos públicos)
```

---

## ✅ Verificación del funcionamiento





## 📸 Capturas de pantalla

### Web funcionando en el navegador
<img width="1366" height="736" alt="{53547188-0F0F-4A7F-B937-8AB3458D5AD6}" src="https://github.com/user-attachments/assets/6e570cde-d372-4673-ac25-81a45983be86" />


### Balanceo de carga verificado en terminal
<img width="774" height="199" alt="{618DC08D-FD92-4633-93B5-886FBC2E30B4}" src="https://github.com/user-attachments/assets/2a057265-824a-44d1-b296-937c917dd233" />

### Verificar que los backends NO son accesibles desde fuera
<img width="746" height="160" alt="{8B9B9814-47E0-4766-BFEF-54C70AE10AB7}" src="https://github.com/user-attachments/assets/35207db7-017d-4c5f-98e3-6cc4a8e8e7be" />


### Verificar el aislamiento de red

<img width="1062" height="147" alt="{8FC5D108-4EDF-4592-96E4-E40C9E2BE068}" src="https://github.com/user-attachments/assets/c9f0013a-bc79-4673-96dd-20883c79f589" />


### Verificar el volumen compartido

<img width="430" height="154" alt="{D05DAFE4-DD91-43E8-9E6D-AC91C680C2E3}" src="https://github.com/user-attachments/assets/6fa57eca-3d60-43eb-9d79-a7948b5c62ef" />


### Ver logs en tiempo real

<img width="1359" height="449" alt="image" src="https://github.com/user-attachments/assets/013109f7-8a6a-471a-87c7-c60b57f0119c" />


### Contenedores corriendo

<img width="1095" height="173" alt="{A96B535A-E74F-4F0A-B5C2-94D4B77D8C5D}" src="https://github.com/user-attachments/assets/a633c18f-61f0-4c81-bc46-389dc62d5557" />



---

## 🧰 Imágenes Docker utilizadas

| Servicio | Imagen | Fuente |
|----------|--------|--------|
| nginx-proxy | `nginx:stable` | [Docker Hub oficial](https://hub.docker.com/_/nginx) |
| web1 | `nginx:stable` | [Docker Hub oficial](https://hub.docker.com/_/nginx) |
| web2 | `nginx:stable` | [Docker Hub oficial](https://hub.docker.com/_/nginx) |
