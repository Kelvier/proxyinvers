# Infraestructura Web con Docker Compose

## Arquitectura

```
Internet
    │
    ▼ Puerto 80
┌─────────────┐
│ nginx-proxy │  ← Punto único de entrada (red: frontend + backend)
└──────┬──────┘
       │ Red interna "backend" (aislada del exterior)
  ┌────┴────┐
  ▼         ▼
┌────┐   ┌────┐
│web1│   │web2│  ← Backends (solo accesibles desde el proxy)
└────┘   └────┘
  │         │
  └────┬────┘
       ▼
  [web-content]  ← Volumen compartido con el contenido HTML
```

## Estructura de archivos

```
proyecto-web/
├── docker-compose.yml          # Orquestación de toda la infraestructura
├── nginx-proxy/
│   └── nginx.conf              # Config del proxy inverso y balanceo de carga
├── web-content/
│   └── index.html              # Contenido web compartido por ambos backends
└── README.md
```

## Requisitos

- Docker Engine ≥ 20.x
- Docker Compose ≥ 2.x (plugin integrado en Docker Desktop o `apt install docker-compose-plugin`)

## Despliegue en Kali Linux

### 1. Instalar Docker (si no está instalado)

```bash
sudo apt update
sudo apt install -y docker.io docker-compose-plugin
sudo systemctl enable --now docker
sudo usermod -aG docker $USER   # Para usar Docker sin sudo (requiere re-login)
```

### 2. Colocar todos los archivos en la carpeta del proyecto

```
/ruta/proyecto-web/
├── docker-compose.yml
├── nginx-proxy/nginx.conf
└── web-content/index.html
```

### 3. Levantar la infraestructura

```bash
cd /ruta/proyecto-web
docker compose up -d
```

### 4. Verificar que todo esté corriendo

```bash
docker compose ps
```

Salida esperada:
```
NAME           STATUS    PORTS
nginx-proxy    running   0.0.0.0:80->80/tcp
web1           running   (sin puertos expuestos)
web2           running   (sin puertos expuestos)
```

### 5. Probar el balanceo de carga

```bash
# Acceder a la web
curl http://localhost

# Ver qué backend sirvió cada petición (cabecera X-Upstream-Server)
for i in $(seq 1 6); do
  curl -s -I http://localhost | grep X-Upstream-Server
done
```

### 6. Actualizar el contenido web

Edita o añade archivos en `./web-content/` — ambos backends los verán automáticamente al compartir el mismo volumen.

```bash
echo "<h1>Nueva página</h1>" > web-content/nueva.html
curl http://localhost/nueva.html
```

## Gestión

```bash
# Ver logs del proxy
docker compose logs -f nginx-proxy

# Ver logs de los backends
docker compose logs -f web1 web2

# Parar la infraestructura
docker compose down

# Parar y eliminar volúmenes
docker compose down -v
```

## Seguridad — red interna

Los contenedores `web1` y `web2` están en la red `backend` marcada como `internal: true`.
Esto significa que **no tienen acceso a internet ni son accesibles desde el exterior** directamente.
Solo el proxy puede comunicarse con ellos.

```bash
# Verificar que web1 no es accesible desde fuera
docker exec web1 curl http://example.com   # Debe fallar (sin salida a internet)
```
