# Práctica de Automatización con Ansible y Docker

## Descripción

En esta práctica se creó un entorno de trabajo utilizando Docker y Ansible para automatizar la administración de varios servidores Ubuntu.

Se construyó una imagen personalizada de Ubuntu con SSH habilitado, un usuario llamado `ansible` con permisos de administrador sin contraseña y, a partir de esa imagen, se levantaron cinco contenedores usando Docker Compose.

Luego se utilizó Ansible para conectarse a todos los servidores y ejecutar automáticamente diferentes tareas de administración.

## Tecnologías utilizadas

- Docker
- Docker Compose
- Ubuntu 22.04
- OpenSSH Server
- Ansible
- WSL (Windows Subsystem for Linux)

## Estructura del proyecto

```
ansible-practica/
│
├── Dockerfile
├── docker-compose.yml
├── inventario.ini
├── ansible.cfg
├── playbook.yml
└── README.md
```

## Configuración realizada

La imagen de Ubuntu incluye:

- OpenSSH Server instalado.
- Usuario `ansible`.
- Contraseña del usuario: `ansible`.
- Permisos de sudo sin necesidad de contraseña.

Con Docker Compose se crearon cinco servidores:

- ubuntu1
- ubuntu2
- ubuntu3
- ubuntu4
- ubuntu5

## Automatización realizada con Ansible

El playbook ejecuta las siguientes tareas en todos los servidores:

- Actualizar la lista de paquetes de APT.
- Crear el usuario `itla`.
- Crear la carpeta `app`.
- Crear el archivo `hola.txt` dentro de la carpeta `app`.
- Instalar los paquetes `cowsay` y `htop`.

## Ejecución

Construir la imagen y levantar los contenedores:

```bash
docker compose up -d --build
```

Comprobar la conexión con los servidores:

```bash
ansible all -m ping
```

Ejecutar el playbook:

```bash
ansible-playbook playbook.yml
```

## Resultado

Al finalizar la ejecución del playbook se realizaron correctamente todas las tareas en los cinco servidores sin errores, comprobando que Ansible pudo administrar todos los contenedores de manera automática.
