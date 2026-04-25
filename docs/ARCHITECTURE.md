# Architecture Technique — Projet SFIL

## Vue d'ensemble

Ce projet simule une infrastructure réseau d'entreprise avec :
- Segmentation en VLANs
- Monitoring centralisé
- Services web

## Schéma d'architecture
## Plan d'adressage IP

| VLAN | Nom        | Réseau         | Services               |
|------|------------|----------------|------------------------|
| 10   | Serveurs   | 10.10.10.0/24  | nginx, node-exporter   |
| 20   | Users      | 10.10.20.0/24  | (simulé)               |
| 30   | Management | 10.10.30.0/24  | prometheus, grafana    |

## Composants

### Prometheus
- **Rôle** : Collecte les métriques
- **Port** : 9090
- **Config** : prometheus/prometheus.yml

### Grafana
- **Rôle** : Affiche les dashboards
- **Port** : 3000
- **Login** : admin / sfil2025

### Node Exporter
- **Rôle** : Expose les métriques système (CPU, RAM, disque)
- **Port** : 9100

### Blackbox Exporter
- **Rôle** : Teste la disponibilité des services (HTTP, ping)
- **Port** : 9115

### Nginx (web-server)
- **Rôle** : Serveur web de test
- **Port** : 8080

## Technologies utilisées

| Techno     | Usage                          |
|------------|--------------------------------|
| Docker     | Conteneurisation               |
| Prometheus | Monitoring / métriques         |
| Grafana    | Dashboards                     |
| Nginx      | Serveur web                    |
| YAML       | Configuration                  |
