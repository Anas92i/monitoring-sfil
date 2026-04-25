# 🏦 Infrastructure Réseau Sécurisée — Projet SFIL

Projet de démonstration d'une infrastructure réseau d'entreprise avec monitoring.

## 🎯 Objectif

Simuler une infrastructure type banque/entreprise avec :
- Segmentation réseau (VLANs)
- Monitoring temps réel (Prometheus + Grafana)
- Services conteneurisés (Docker)

## 🏗️ Architecture

 Service          | Port | Description                    |
|------------------|------|--------------------------------|
| Grafana          | 3000 | Dashboards de monitoring       |
| Prometheus       | 9090 | Collecte des métriques         |
| Nginx            | 8080 | Serveur web de test            |
| Node Exporter    | 9100 | Métriques système              |
| Blackbox Exporter| 9115 | Tests de disponibilité         |
