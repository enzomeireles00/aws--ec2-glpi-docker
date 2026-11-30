# Deploy de GLPI na AWS (EC2 + Docker)

Este repositório documenta a implantação de um sistema de gestão de chamados (GLPI) em uma infraestrutura de nuvem na AWS, utilizando uma instância EC2 e containers Docker.

## Objetivo
Criar uma máquina virtual Linux (Ubuntu) na AWS, configurar as regras de firewall (Security Group) e subir o GLPI conectado a um banco de dados MariaDB, tudo rodando via containers Docker na nuvem.

## Tecnologias Utilizadas
*   **AWS EC2** (Instância t2.micro no Free Tier)
*   **Linux** (Ubuntu Server)
*   **Docker** e **Docker Compose**
*   **GLPI** e **MariaDB**
*   **SSH** para acesso remoto

## Como foi feito o Deploy

1. Criação da Infraestrutura: Foi criada uma instância EC2 na AWS (região us-east-2) com o sistema Ubuntu 22.04. As configurações de rede (Security Group) foram ajustadas para permitir acesso SSH (porta 22) e HTTP (porta 80).
2. Acesso Remoto: A conexão com o servidor foi feita via SSH utilizando o PowerShell do Windows e um par de chaves (.pem).
3. Instalação do Docker: O Docker foi instalado na instância Linux. Em seguida, foi criada uma rede interna no Docker para conectar os containers.
4. Deploy da Aplicação:
```bash
docker network create rede-glpi

docker run -d --name glpi-db --network rede-glpi -e MYSQL_ROOT_PASSWORD=rootpass -e MYSQL_DATABASE=glpi -e MYSQL_USER=glpiuser -e MYSQL_PASSWORD=glpipass mariadb:10.11

docker run -d --name glpi-pronto --network rede-glpi -p 80:80 diouxx/glpi
