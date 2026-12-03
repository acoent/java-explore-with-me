# ExploreWithMe

ExploreWithMe is a service for publishing events and finding people to join them.

## Quickstart

From the repository root, start Docker and run:

```sh
docker compose up --build -d
docker compose ps
curl -f http://localhost:8080/actuator/health
curl -f http://localhost:9090/actuator/health
```

The main API is available on port 8080 and the statistics service on port 9090. See the [main API specification](ewm-main-service-spec.json), [statistics API specification](ewm-stats-service-spec.json), and [Postman collections](postman). Run `docker compose down` to stop the services.

## Architecture

```mermaid
flowchart LR
    Client --> Main["Main API (8080)"]
    Main --> MainDB[("Events database")]
    Main --> Stats["Statistics service (9090)"]
    Stats --> StatsDB[("Statistics database")]
```

## Additional Feature: Event Comments

Authorized users can leave comments on published events, edit and delete their comments.

After administrator moderation (publishing or rejection), comments become available through the public API.

Editing an already published comment sends it back to moderation.

## Endpoints

### Public API
- `GET /events/{eventId}/comments` — get comments for an event

### User API
- `POST /users/{userId}/events/{eventId}/comments` — add a comment to an event
- `GET /users/{userId}/comments` — get user's comments
- `PATCH /users/{userId}/comments/{commentId}` — edit a comment
- `DELETE /users/{userId}/comments/{commentId}` — delete a comment

### Admin API
- `GET /admin/comments` — get all comments for moderation
- `PATCH /admin/comments/{commentId}` — publish or reject a comment
- `DELETE /admin/comments/{commentId}` — delete a comment

## Postman Tests

A Postman collection is available for quick API testing:
