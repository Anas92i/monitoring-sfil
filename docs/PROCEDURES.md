# Procédures d'exploitation

## Prérequis

- Docker installé
- Docker Compose installé
- Ports 3000, 8080, 9090, 9100, 9115 disponibles

## Démarrer l'infrastructure

```bash
cd ~/sfil-network-project
docker compose up -d
```

## Vérifier l'état des services

```bash
docker ps
```

Tous les conteneurs doivent être en status "Up".

## Accéder aux interfaces

| Service    | URL                    | Login         |
|------------|------------------------|---------------|
| Grafana    | http://localhost:3000  | admin/sfil2025|
| Prometheus | http://localhost:9090  | -             |
| Web server | http://localhost:8080  | -             |

## Arrêter l'infrastructure

```bash
docker compose down
```

## Consulter les logs

```bash
# Tous les logs
docker compose logs

# Logs d'un service spécifique
docker compose logs prometheus
docker compose logs grafana
```

## Dépannage

### Problème : Un service ne démarre pas

1. Vérifier les logs :
```bash
docker compose logs <nom_du_service>
```

2. Redémarrer le service :
```bash
docker compose restart <nom_du_service>
```

### Problème : Grafana ne se connecte pas à Prometheus

1. Vérifier que Prometheus tourne :
```bash
docker ps | grep prometheus
```

2. Vérifier l'URL dans Grafana :
   - Aller dans Connections → Data sources → Prometheus
   - URL doit être : `http://prometheus:9090`

### Problème : Pas de données dans le dashboard

1. Attendre 2-3 minutes (collecte des métriques)
2. Cliquer sur Refresh dans Grafana
3. Vérifier les targets dans Prometheus : http://localhost:9090/targets

## Maintenance

### Mettre à jour les images Docker

```bash
docker compose pull
docker compose up -d
```

### Sauvegarder les dashboards Grafana

Les dashboards sont persistés dans le volume `grafana_data`.

Pour exporter un dashboard :
1. Ouvrir le dashboard dans Grafana
2. Cliquer sur Share → Export → Save to file
