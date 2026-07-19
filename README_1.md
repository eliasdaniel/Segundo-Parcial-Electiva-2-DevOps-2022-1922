# Laboratorio de Ansible con Docker

## Objetivo de la práctica

Crear un laboratorio con dos servidores Linux (Ubuntu 24.04) utilizando Docker y
administrarlos de forma automatizada con Ansible. A través de un playbook se
consulta información de los servidores y se crean directorios y archivos en cada
uno, usando la conexión `docker` de Ansible (sin necesidad de SSH).

## Estructura del proyecto

```text
SegundoParcial-Sevidores-Ansible/
├── docker-compose.yml
├── inventory.ini
├── playbook.yml
└── README.md
```

## Requisitos

- Docker instalado y en ejecución.
- Ansible instalado.

## Comandos para iniciar los contenedores

Levantar los dos servidores:

```bash
docker compose up -d
```

Verificar que ambos estén en ejecución:

```bash
docker ps
```

Instalar Python en cada contenedor:

```bash
docker exec -it server1 bash -c "apt update && apt install -y python3"
docker exec -it server2 bash -c "apt update && apt install -y python3"
```

## Comprobar la conexion con Ansible

```bash
ansible docker -i inventory.ini -m ping
```

## Comando para ejecutar el playbook

```bash
ansible-playbook -i inventory.ini playbook.yml
```

## Tareas que realiza el playbook

En ambos servidores:

- Muestra el nombre del host.
- Muestra el sistema operativo.
- Crea el directorio `/tmp/ansible-demo`.
- Crea el archivo `info.txt`.
- Escribe en el archivo el nombre del servidor y el sistema operativo.
- Crea mediante un loop los directorios `logs`, `backup` y `config`.
- Muestra un mensaje únicamente cuando el sistema operativo es Ubuntu.

## Captura de la ejecución exitosa del playbook

![Ejecución del playbook](playbook.png)
