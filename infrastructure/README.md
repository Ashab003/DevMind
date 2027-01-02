# Infrastructure

Local services for DevMind: Qdrant (vectors) and Neo4j (code graph).
PostgreSQL is a cloud database; Redis will be added when needed.

## First time
    cp .env.example .env      # then set NEO4J_PASSWORD

## Start / stop
    docker compose up -d      # start in background
    docker compose ps         # status (should show "healthy")
    docker compose down       # stop (data is kept)

## Reset (deletes all data)
    docker compose down -v

## URLs
- Qdrant dashboard: http://localhost:6333/dashboard
- Neo4j Browser:    http://localhost:7474  (user: neo4j)