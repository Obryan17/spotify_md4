# DATA_MODEL — SPOTIFY Platform

## 1. Vue d'ensemble du modèle

La base de données Spotify est conçue pour gérer :
- le catalogue musical (labels, artistes, tracks, albums)
- les événements d’écoute (streaming)
- les agrégations (batch et temps réel)
- la gestion des erreurs (DLQ)

Le modèle est normalisé pour garantir :
- cohérence des données
- performance sur les requêtes analytiques
- scalabilité en streaming

---

## 2. Indexation des listening_events

### Pourquoi indexer sur (timestamp) ET date_trunc('hour', timestamp) ?

- L’index sur `timestamp` permet de retrouver rapidement des événements précis ou des plages temporelles fines (debug, audit, recherche pointue).
- L’index sur `date_trunc('hour', timestamp)` est une optimisation pour les agrégations horaires.

👉 Cela permet de :
- regrouper très rapidement les écoutes par heure
- éviter de recalculer `date_trunc()` sur des millions de lignes
- accélérer les dashboards temps réel et batch

---

## 3. Batch vs Streaming

### daily_streams (Batch)

- Calculé une fois par jour via Airflow
- Traite l’ensemble des données historiques
- Priorité : précision et coût réduit
- Utilisé pour reporting officiel et analyses globales

---

### realtime_top_tracks (Streaming Spark)

- Calcul en temps réel via Spark Structured Streaming
- Mise à jour continue (latence de quelques secondes)
- Utilisé pour affichage live des tendances
- Priorité : vitesse et fraîcheur des données

---

## 4. dead_letter_events.payload (JSONB vs TEXT)

Le champ `payload` est stocké en JSONB car :

- permet des requêtes SQL sur les champs internes du JSON
- supporte les index GIN pour accélérer les recherches
- permet d’extraire facilement des informations (ex: artist_id, track_id)
- beaucoup plus performant que TEXT pour l’analyse

👉 TEXT = stockage brut  
👉 JSONB = stockage structuré + requêtable

---

## 5. Modèle conceptuel (ERD)

Le système contient les entités principales suivantes :

- labels
- artists
- albums
- tracks
- listening_events
- daily_streams
- realtime_top_tracks
- dead_letter_events

Relations :
- Un label possède plusieurs artistes
- Un artiste possède plusieurs albums
- Un album contient plusieurs tracks
- Une track génère des listening_events

---

## 6. Choix ETL vs ELT

### Pipeline 1 — Ingestion catalogue (JSON → PostgreSQL)
**Choix : ETL**

- Extraction depuis fichiers JSON externes
- Transformation via Python (validation + nettoyage)
- Chargement dans PostgreSQL

👉 Avantage :
- garantit des données propres dans la base
- évite les incohérences dès l’entrée

---

### Pipeline 2 — Analyse streaming (MinIO → Spark → Warehouse)
**Choix : ELT**

- Extraction des événements bruts
- Chargement dans stockage (MinIO / Data Lake)
- Transformation via Spark

👉 Avantage :
- flexibilité pour recalculer les métriques
- adapté aux gros volumes
- scalable pour le temps réel

---

## 7. Conclusion

Le modèle est conçu pour supporter :
- ingestion batch fiable
- streaming temps réel
- analytics à grande échelle
- tolérance aux erreurs (DLQ)