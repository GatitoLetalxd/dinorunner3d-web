# DinoRunner3D — Build WebGL

Build optimizada de **DinoRunner3D** lista para desplegar en VPS (compresión **Gzip** nativa sin `Decompression Fallback`, compatible con HTTP y HTTPS).

## Despliegue inicial en tu VPS

```bash
sudo mkdir -p /var/www/dinorunner3d
sudo chown -R $USER:$USER /var/www/dinorunner3d
git clone https://github.com/GatitoLetalxd/dinorunner3d-web.git /var/www/dinorunner3d
```

## Actualizar en el VPS

```bash
cd /var/www/dinorunner3d && git pull
```

## Configuración obligatoria en Nginx

Asegúrate de bloquear el acceso público a `.git` y servir los archivos `.gz` con `Content-Encoding: gzip` y el tipo MIME correcto (`application/wasm` para `.wasm.gz`):

```nginx
location ~ /\. {
    deny all;
}

location ~ .+\.(data|symbols\.json)\.gz$ {
    gzip off;
    add_header Content-Encoding gzip;
    default_type application/gzip;
}

location ~ .+\.js\.gz$ {
    gzip off;
    add_header Content-Encoding gzip;
    default_type application/javascript;
}

location ~ .+\.wasm\.gz$ {
    gzip off;
    add_header Content-Encoding gzip;
    default_type application/wasm;
}
```
