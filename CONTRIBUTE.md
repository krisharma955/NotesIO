## Docker Installation
- Install Docker
- Create a Network: 
    - `docker network create notes_network`
- Start Postgres (DB):
    - `docker run --network notes_network --name notes_pg -e POSTGRES_DB=notes_db -e POSTGRES_USER=user -e POSTGRES_PASSWORD=password -d -p 5432:5432 postgres`
- Build the Image:
    - `docker build --network=host -t notes_io .`
- Run the Image:
    - `docker run -e DB_URL=jdbc:postgresql://notes_pg:5432/notes_db -e DB_PASSWORD=password -e DB_USERNAME=user -e JWT_SECRET="cndhfshvcjkdnfiuvbdfjnvhdfuhbvjhfdvjbfvhjdfkbvdfvjk" --network notes_network -p 8080:8080 notes_io`

## Docker-Compose Installation
- Install Docker & Docker-Compose
- Run:
    - `docker compose up`
