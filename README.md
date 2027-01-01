# StrangeWare-ServerBase

**What is StrangeWare?** StrangeWare is a self-hosted server project created by me (renuno-frinardi) for my homelab stuff. StrangeWare refers to the project as a whole including the base server framework and all of the service inside it, which was made from scratch (hopefully) by me. This project was created to help me deepen my understanding about server related stuff, software engineering, and distributed systems

**What is the ServerBase?** ServerBase is the replicable blueprint for the server setup. This setup is using ansible to create the replicable environment for each services and the server as a whole. Each services has its own docker-compse that will pull an image of the related service that I've developed.

## Project Structure

The structure of the project are devided into ansible task setup and stacks of the service that are installed in the server

```
├── ansible               # Ansible setup
│   ├── files
│   │   └── logind.conf
│   ├── inventory.ini     # Server target address
│   └── playbook.yml      # Task setup for each services and server config
├── README.md
└── stacks                # docker-compose setup for each services
    ├── caddy
    │   ├── Caddyfile
    │   ├── docker-compose.yml
    │   ├── Dockerfile
    │   └── .example.env
    ├── dashboard
    │   └── docker-compose.yml
    ├── filebrowser
    │   ├── config.yaml
    │   └── docker-compose.yml
    ├── freshrss
    │   └── docker-compose.yml
    ├── .gitkeep
    ├── kavita
    │   └── docker-compose.yml
    ├── ollama
    │   ├── docker-compose.yml
    │   └── .example.env
    ├── overleaf
    │   ├── docker-compose.yml
    │   └── .env.example
    ├── qbittorrent
    │   └── docker-compose.yml
    ├── soulseek
    │   ├── docker-compose.yml
    │   └── .env.example
    └── trilium
        └── docker-compose.yml
```

## What services that are available?

So far there are 10 services configured in this server setup, they are: Caddy, Homemade server Dashboard, Filebrowser Quantum, Ollama, QBittorrent, soulseek, kavita, freshrss, local overleaf, and Trilium

## Installation

Make sure that you have deployed your debian machine and it is accessible through an SSH connection. Establish a ssh connection from your second device into the debian server. After doing all the required things above, follow this steps in a linux environment:

```
# 1. Clone this repo
git clone <repo-link>

# 2. Customize the ansible/inventory.ini into your machine address and start the task
ansible-playbook -i inventory.ini playbook.yml -K
```

## Author Notes

This project is being maintained and developed solely by renuno-frinardi.
