# Database Schema (v2)

This document describes the current database schema for **QuestionAura v2**.  
It is derived from the original schema and updated to reflect the current OAuth-based authentication model and simplified data design.

---

## `users`

> Users are authenticated via OAuth (Auth0). No passwords or session tokens are stored locally.

| Column Name        | Data Type | Details                                  |
| ------------------ | --------- | ---------------------------------------- |
| `id`               | uuid      | not null, primary key                    |
| `provider`         | string    | not null (e.g. `auth0`, `google`)        |
| `provider_user_id` | string    | not null, indexed                        |
| `email`            | string    | indexed, unique                          |
| `name`             | string    | nullable                                 |
| `avatar_url`       | string    | nullable                                 |
| `onboarding_state` | string    | not null, default: `new`                 |
| `created_at`       | datetime  | not null                                 |
| `updated_at`       | datetime  | not null                                 |

**Indexes / Constraints**
- Unique index on `(provider, provider_user_id)`

**Associations**
- has_many questions
- has_many answers

---

## `questions`

| Column Name  | Data Type | Details                                    |
| ------------ | --------- | ------------------------------------------ |
| `id`         | uuid      | not null, primary key                      |
| `topic_id`   | uuid      | not null, indexed, foreign key             |
| `ask`        | text      | not null                                   |
| `asker_id`   | uuid      | not null, indexed, foreign key             |
| `created_at` | datetime  | not null                                   |
| `updated_at` | datetime  | not null                                   |

**Associations**
- `asker_id` references `users(id)`
- belongs_to user
- belongs_to topic
- has_many answers

---

## `answers`

| Column Name    | Data Type | Details                                    |
| -------------- | --------- | ------------------------------------------ |
| `id`           | uuid      | not null, primary key                      |
| `question_id`  | uuid      | not null, indexed, foreign key             |
| `body`         | text      | not null                                   |
| `responder_id` | uuid      | not null, indexed, foreign key             |
| `created_at`   | datetime  | not null                                   |
| `updated_at`   | datetime  | not null                                   |

**Associations**
- `question_id` references `questions(id)`
- `responder_id` references `users(id)`
- belongs_to question
- belongs_to user

---

## `topics`

| Column Name | Data Type | Details                         |
| ----------- | --------- | ------------------------------- |
| `id`        | uuid      | not null, primary key           |
| `name`      | string    | not null, indexed, unique       |

**Associations**
- has_many questions

---

## Deferred / Removed Tables (v1 → v2)

The following tables existed in v1 but are intentionally **deferred** in v2 to reduce complexity during the initial rebuild:

- `comments`
- `upvotes`
- `downvotes`
- `follows`
- `response_shares`

These will be reintroduced incrementally once core user, question, and answer flows are stable.

---

## Design Notes

- All primary keys use UUIDs for client-safe references
- Authentication is fully delegated to OAuth
- `/users/me` is the authoritative sync point between Auth0 and the application database
- Schema is intentionally minimal to support rapid iteration

---

_Last updated: QuestionAura v2 schema initialization_