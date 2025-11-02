# Db library

Impara a modellizzare una parte di realtà

In questo esempio, strutturiamo il database che modellizza una biblioteca

## Tables

- books
- loans
- users
- copies
- genres
- conditions

### Table: books

- id: INT || BIGINT AI NOTNULL UNIQUE PK INDEX
- title: VARCHAR(255) NOTNULL
- author: VARCHAR(150) NOTNULL
- plot: TEXT NULL
- ?series: VARCHAR(20) NULL
- note: TEXT NULL

#### Tables: genres

- id
- name
- slug

#### Pivot Table: book_genre

- id
- book_id
- genre_id

#### Table: copies

- id
- book_id (FK)
- condition_id (FK)
- isbn: CHAR(13) UNIQUE NOTNULL INDEX
- cover_image
- publisher: VARCHAR(50) NOTNULL
- year: YEAR NULL
- is available: TINYINT NOT NULL
- language: CHAR(5) DEFAULT(it-IT) / it-IT
- position: VARCHAR(20) UNIQUE NOT NULL
- note: TEXT NULL

#### Table: loans

- id
- copy_id (FK)
- user_id (FK)
- start_date
- end_date

#### Tables: conditions

- id
- name
- slug (nome senza spazi)


#### Table: users

- id
- name
- last_name
- address
- email
- phone
- registration_number