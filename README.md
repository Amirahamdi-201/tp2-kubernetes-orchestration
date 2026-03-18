# TP2 - Kubernetes Orchestration

Architecture microservices Spring Boot avec Kubernetes.

## Services

- **config-service**: Service de configuration (port 8888)
- **discovery-service**: Service registry Eureka (port 8761)
- **catalogue-service**: Service de gestion des produits (port 8080)
- **commande-service**: Service de gestion des commandes (port 8082)
- **paiement-service**: Service de gestion des paiements (port 8083)
- **gateway-service**: API Gateway (port 8080)

## Bases de données

- **postgres-service**: Base de données PostgreSQL pour le service catalogue
- **commande-db-service**: Base de données PostgreSQL pour le service commande

## Déploiement

### Prérequis
- Minikube
- kubectl
- Docker

### Lancer les services

1. Démarrer Minikube:
```bash
minikube start --driver=docker
```

2. Déployer les bases de données:
```bash
kubectl apply -f postgres-catalogue-db.yaml
kubectl apply -f commande-db-deployment.yaml
```

3. Déployer les services:
```bash
kubectl apply -f config-deployment.yaml
kubectl apply -f discovery-deployment.yaml
kubectl apply -f catalogue-service-deployment.yaml
kubectl apply -f commande-service-deployment.yaml
kubectl apply -f paiement-service-deployment.yaml
kubectl apply -f gateway-deployment.yaml
```

4. Vérifier l'état:
```bash
kubectl get pods
kubectl get services
```

### Accès aux services

- Gateway: `minikube service gateway-service --url`
- Config Server: `minikube service config-service --url`
- Discovery Service: `minikube service discovery-service --url`

## Architecture

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Gateway       │    │  Config Service │    │ Discovery       │
│   (8080)        │    │   (8888)        │    │ Service (8761)  │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         └───────────────────────┼───────────────────────┘
                                 │
         ┌───────────────────────┼───────────────────────┐
         │                       │                       │
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│  Catalogue      │    │   Commande      │    │   Paiement      │
│  Service (8080) │    │ Service (8082)  │    │ Service (8083)  │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         └───────────────────────┼───────────────────────┘
                                 │
                    ┌─────────────────┐
                    │   PostgreSQL    │
                    │   Databases     │
                    └─────────────────┘
```

## Configuration

Les services utilisent:
- **Spring Profiles**: `postgres` pour les services de données, `docker` pour le gateway
- **Service Discovery**: Eureka
- **Configuration Centralisée**: Spring Cloud Config
- **Base de données**: PostgreSQL avec volumes persistants
