# Chatbot IA sur infrastructure cloud open source

Chatbot d'IA générative basé sur un LLM open source (Ollama), déployé sur une infrastructure cloud de 3 machines virtuelles, avec supervision en temps réel.

## Fonctionnalités
- Interface web pour dialoguer avec le LLM
- API REST (Flask/Node.js) qui expose le modèle
- Conteneurisation avec Docker et Docker Compose
- Supervision de l'infrastructure : CPU, RAM, réseau et disque (Prometheus + Grafana)
- Réseau sécurisé : accès SSH et pare-feu entre les machines

## Architecture
- VM 1 : interface web
- VM 2 : API
- VM 3 : moteur IA (Ollama)
- Infrastructure : OpenStack / VirtualBox

## Technologies
Ollama, Flask, Node.js, Docker, Docker Compose, Prometheus, Grafana, OpenStack, VirtualBox

## Structure du projet
- `backend/` : API REST
- `frontend/` : interface web
- `monitoring/` : configuration Prometheus et Grafana
- `docker-compose.yml` : lancement des services

## Lancer le projet
docker compose up -d

