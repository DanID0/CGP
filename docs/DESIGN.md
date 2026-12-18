# Problem statement:

System is made to organize competitive matches between players.,  basically this system has rating points, and more you win higher is the rating.

Players would be matched based on their ranking points. After completing a match, their results would be processed and their ranking points updated accordingly. The updated ranking points would then be used for future matchmaking.


# Services:

1. matchmaking-service - find a player to play against based on rating

2. match-service - creates matches, manages their status and records results

3. ranking-service - based on match results rating changes and its saved, player registration.


# Events:

## match-found:
### Message
```json
{
  "matchId": "550e8400-e29b-41d4-a716-446655440000",
  "playerOneId": 1,
  "playerTwoId": 2,
  "createdAt": "2026-12-18T10:01:00Z"
}
```
### Field Types

| Field | Type |
|---|---|
| matchId | UUID |
| playerOneId | Long |
| playerTwoId | Long |
| createdAt | Instant |

### Consumer/Producer

- Producer: Matchmaking Service
- Consumer: Match Service

## match-completed:
### Message
```json
{
  "matchId": "550e8400-e29b-41d4-a716-446655440000",
  "winnerId": 1,
  "loserId": 2,
  "completedAt": "2026-12-18T10:30:00Z"
}
```
### Field Types

| Field | Type |
|---|---|
| matchId | UUID |
| winnerId | Long |
| loserId | Long |
| completedAt | Instant |

### Consumer/Producer

- Producer: Match Service
- Consumer: Ranking Service

## ranking-updated:
### Message
```json
{
  "playerId": 1,
  "rating": 1020
}
```
### Field Types

| Field | Type |
|---|---|
| playerId | Long |
| rating | Integer |

### Consumer/Producer

- Producer: Ranking Service
- Consumer: Matchmaking Service


# Database Design


## Ranking Service DB

### player_rankings

| player_id (PK) | username | rating |
|---|---|---|
| 1 | user | 1000 |
| 2 | MiMax | 1040 |

Read/Write: Ranking Service

## Matchmaking Service DB

### player_ratings

| player_id (PK) | rating |
|---|---|
| 1 | 1000 |
| 2 | 1050 |

### matchmaking_queue

| player_id (PK, FK) | joined_at |
|---|---|
| 1 | 2026-12-18 10:00:00 |
| 2 | 2026-12-18 10:01:00 |

Read/Write: Matchmaking Service

## Match Service DB

### matches

| Field | Example value |
|---|---|
| match_id (PK) | 550e8400-e29b-41d4-a716-446655440000 |
| player_one_id | 1 |
| player_two_id | 2 |
| winner_id | 1 |
| status | COMPLETED |
| created_at | 2026-12-18 10:01:00 |
| completed_at | 2026-12-18 10:30:00 |

Read/Write: Match Service

# Architecture Diagram

![Architecture Diagram](diagrams/architectureDiagram.png)

# Main Flow

1. Two players register through the Ranking Service and
   receive a starting rating of 1000.
2. Ranking Service publishes ranking-updated events.
3. Matchmaking Service consumes the events and stores
   player ratings in its local database.
4. Players join the matchmaking queue.
5. Matchmaking Service matches two players if their rating
   difference is no greater than 100 points.
6. Matched players are removed from the queue, and
   Matchmaking Service publishes a match-found event.
7. Match Service consumes the event and creates a match
   with PENDING result status.
8. The match result is manually submitted through a REST API.
9. Match Service saves the result, updates the status to
   COMPLETED and publishes a match-completed event.
10. Ranking Service consumes the event and updates the ratings.
    The winner gains 20 points, and the loser loses 20 points.
    The minimum rating is 100.
11. Ranking Service publishes ranking-updated events for
    both players.
12. Matchmaking Service consumes the events and updates
    its local ratings for future matchmaking.