# Database Schema

## **`users`**
| Column Name       | Data Type     | Details                 |
| ----------------- |:-------------:| -----------------------:|
| `id`              | integer       | not null, primary key   |
| `email`           | string        | not null,indexed,unique |
| `first_name`      | string        | not null,indexed        |
| `last_name`       | string        | not null,indexed        |
| `password_digest` | string        | not null                |
| `session_token`   | string        | not null,indexed,unique |
* has_many questions
* has_many answers

## **`questions`**
| Column Name       | Data Type     | Details                 |
| ----------------- |:-------------:| -----------------------:|
| `id`              | integer       | not null, primary key   |
| `topic_id`        | integer       | not null,indexed,foreign key |
| `ask`             | string        | not null                |
| `asker_id`        | integer       | not null,indexed,foreign key |
| `created_at`      | datetime      | not null                |
| `updated_at`      | datetime      | not null                |
* has_many answers
* belongs_to user
  * `asker_id` references `users` table
* belongs_to topic
  * `topic_id` references `topics` table

## **`answers`**
| Column Name       | Data Type     | Details                 |
| ----------------- |:-------------:| -----------------------:|
| `id`              | integer       | not null, primary key   |
| `question_id`     | integer       | not null,indexed,foreign key |
| `answers`         | text          | not null                |
| `responder_id`    | integer       | not null,indexed,foreign key |
| `created_at`      | datetime      | not null                |
| `updated_at`      | datetime      | not null                |
* has_many comments
* belongs_to question
  * `question_id` references `questions` table
* belongs_to user
  * `responder_id` references `users` table


## **`comments`**
| Column Name       | Data Type     | Details                 |
| ----------------- |:-------------:| -----------------------:|
| `id`              | integer       | not null, primary key   |
| `answer_id`       | integer       | not null,indexed,foreign key |
| `body`            | text          | not null                |
| `commenter_id`    | integer       | not null,indexed,foreign key |
| `created_at`      | datetime      | not null                |
| `updated_at`      | datetime      | not null                |
* belongs_to user
  * `commenter_id` references `users` table
* belongs_to answer
  * `answer_id` references `answers` table


## **`topics`**
| Column Name       | Data Type     | Details                 |
| ----------------- |:-------------:| -----------------------:|
| `id`              | integer       | not null, primary key   |
| `name`            | string        | not null,indexed,unique        |

* has_many questions
