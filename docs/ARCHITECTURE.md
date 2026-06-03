# Architecture SPOTIFY

> **À compléter par votre groupe** — Ce document doit décrire VOTRE architecture, pas celle de référence.

---

## Vision d'ensemble

```
[Insérer ici votre diagramme d'architecture]
Outil recommandé : draw.io, Excalidraw, ou Mermaid (ci-dessous)
```

```mermaid
graph TD
    SIM[Simulateur P2P] -->|pub/sub| REDIS[(Redis)]
    SIM -->|produce| KAFKA[Apache Kafka]
    
    REDIS -->|consume| AIR[Airflow DAGs]
    KAFKA -->|consume| SPARK[Spark Streaming]
    KAFKA -->|availableNow| AIR
    
    AIR -->|upsert| PG[(PostgreSQL)]
    AIR -->|write| MINIO[(MinIO / Parquet)]
    AIR -->|cache| REDIS
    
    SPARK -->|write| PG
    SPARK -->|checkpoint| MINIO
    SPARK -->|cache| REDIS
    SPARK -->|produce| KAFKA
```

---

## Décisions architecturales

### ETL vs ELT — Mapping par pipeline

| Pipeline | Approche | Justification |
|----------|----------|---------------|
| catalog_ingestion | ETL | Nettoyage des données avant insertion PostgreSQL |
| streaming_events | ELT | Données brutes stockées puis transformées via Spark |
| aggregation | ELT | Calculs massifs réalisés sur data lake (MinIO) |
| streaming_trends (Spark) | ELT | Traitement temps réel flexible et scalable |

## Partitionnement Parquet

Structure :


```
spotify-parquet/
└── listening_events/
├── date=2025-01-15/
│ ├── hour=14/
│ │ └── part-00000.parquet
```

### Pourquoi cette structure ?

- Optimise les requêtes temporelles (date + heure)
- Permet le partition pruning dans Spark
- Réduit les scans inutiles sur gros volumes
- Facilite les dashboards temps réel
→ À compléter

### Topics Kafka — Stratégie de partitionnement

| Topic | Partitions | Clé | Justification |
|-------|------------|-----|---------------|
| listening_events | 6 | user_id | répartir la charge par utilisateur |
| p2p_network_events | 6 | peer_id | équilibrer réseau P2P |
| catalog_updates | 3 | track_id | cohérence des mises à jour |
| fraud_alerts | 3 | user_id | regroupement des comportements suspects |

**Pourquoi `user_id` comme clé pour `listening_events` ?**
→ À compléter

---

## Choix techniques

### Pourquoi CeleryExecutor (pas KubernetesExecutor) ?

- adapté aux projets étudiants / petite infrastructure
- simple à déployer avec Redis + workers
- moins complexe que KubernetesExecutor
- suffisant pour batch quotidien et pipelines ETL

→ À compléter

### Gestion des secrets

- Variables Airflow pour configurations simples
- fichier `.env` pour le développement local
- credentials injectés via Docker Compose
- jamais de secrets en dur dans Git
→ Comment votre groupe gère les credentials (PostgreSQL password, MinIO keys...) ?

---

## Architecture Lambda — Batch + Speed Layer

```
Speed layer  : Simulateur → Kafka → Spark → PostgreSQL (realtime_*) + Redis
Batch layer  : Simulateur → Kafka (availableNow) → Airflow → PostgreSQL (daily_*) + MinIO
Serving layer: PostgreSQL + Redis ← consommé par les clients
```

**Ce qui est en batch et pourquoi :**
→ À compléter

**Ce qui est en streaming et pourquoi :**
→ À compléter

---

## Schémas d'événements

### listening_event

```json
{
  "event_id":    "uuid",
  "user_id":     "uuid",
  "track_id":    "uuid",
  "source_peer": "uuid",
  "timestamp":   "2025-01-15T14:30:00Z",
  "duration_ms": 45000,
  "device_type": "mobile",
  "geo_country": "FR",
  "completed":   true,
  "event_source": "p2p"
}
```

### p2p_network_event

```json
{
  "event_id":   "uuid",
  "event_type": "chunk_transfer",
  "peer_id":    "uuid",
  "target_peer": "uuid",
  "track_id":   "uuid",
  "chunk_size_bytes": 65536,
  "latency_ms": 12,
  "timestamp":  "2025-01-15T14:30:01Z"
}
```

---

## Leçons apprises

> À compléter au fur et à mesure de la semaine.

- **Lundi** : ...
- **Mardi** : ...
- **Mercredi** : ...
- **Jeudi** : ...
- **Vendredi** : ...
