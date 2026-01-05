# Database Schema

## `users`

| Column Name   | Data Type    | Details                                  |
|--------------|-------------|-------------------------------------------|
| `id`         | integer     | not null, primary key                     |
| `auth0_id`   | varchar     | not null, indexed, unique                 |
| `email`      | varchar     | not null, indexed, unique                 |
| `username`   | varchar(20) | not null, indexed, unique                 |
| `created_at` | timestamptz | not null, default now()                   |
| `updated_at` | timestamptz | not null, default now()                   |

* has_many questions
* has_many answers
* has_many comments

---

## `questions`

| Column Name   | Data Type    | Details                                  |
|--------------|-------------|-------------------------------------------|
| `id`         | integer     | not null, primary key                     |
| `user_id`    | integer     | not null, indexed, foreign key            |
| `title`      | varchar     | not null                                  |
| `ask`       | text        | not null                                  |
| `topic_id`   | integer     | indexed, foreign key                      |
| `created_at` | timestamptz | not null, default now()                   |
| `updated_at` | timestamptz | not null, default now()                   |

* belongs_to user  
  * `user_id` references `users.id`
* belongs_to topic  
  * `topic_id` references `topics.id`
* has_many answers

---

## `answers`

| Column Name   | Data Type    | Details                                  |
|--------------|-------------|-------------------------------------------|
| `id`         | integer     | not null, primary key                     |
| `question_id`| integer     | not null, indexed, foreign key            |
| `user_id`    | integer     | not null, indexed, foreign key            |
| `response`       | text        | not null                                  |
| `created_at` | timestamptz | not null, default now()                   |
| `updated_at` | timestamptz | not null, default now()                   |

* belongs_to question  
  * `question_id` references `questions.id`
* belongs_to user  
  * `user_id` references `users.id`
* has_many comments

---

## `comments`

| Column Name   | Data Type    | Details                                  |
|--------------|-------------|-------------------------------------------|
| `id`         | integer     | not null, primary key                     |
| `answer_id`  | integer     | not null, indexed, foreign key            |
| `user_id`    | integer     | not null, indexed, foreign key            |
| `body`       | text        | not null                                  |
| `created_at` | timestamptz | not null, default now()                   |
| `updated_at` | timestamptz | not null, default now()                   |

* belongs_to answer  
  * `answer_id` references `answers.id`
* belongs_to user  
  * `user_id` references `users.id`

---

## `topics`

| Column Name | Data Type | Details                         |
|------------|-----------|----------------------------------|
| `id`       | integer   | not null, primary key            |
| `name`     | varchar   | not null, indexed, unique        |

* has_many questions