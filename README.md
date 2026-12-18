# BiblioFinder

**A console catalog of public-domain books.** It searches Project Gutenberg through the Gutendex API, saves
the book you pick and its author in PostgreSQL, and answers questions about what you saved. Built with
Spring Boot for the Alura Latam programming challenge.

> A learning project: a first look at Spring Data JPA, entity relationships and consuming a REST API.

## How it works

The menu offers:

1. **Search a book by title.** The title goes to Gutendex; you pick one of the results and it is stored
   with its author.
2. **Books searched so far**, from the database.
3. **Registered authors.**
4. **Authors born in a given year.** An exact birth year, not authors alive that year.
5. **Books by language.** Listed in the menu, not implemented.
6. **Exit.**

## Run it

JDK 22, Maven and a PostgreSQL database named `literalura`:

```bash
git clone https://github.com/YmidOrtega/BiblioFinder.git
cd BiblioFinder/literatura
export DB_HOST=localhost:5432 DB_USER=... DB_PASSWORD=...
mvn spring-boot:run
```

Hibernate creates the tables (`ddl-auto=update`) and prints every SQL statement it runs.

## Project layout

```
literatura/src/main/java/com/aluracursos/challenge/literatura/
├── principal/    The menu and its flow
├── models/       Book and Author entities, and the records the JSON maps to
├── repository/   Spring Data repositories and their queries
└── services/     The HTTP request and the JSON converter
```

---

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/seal-dark.svg" />
  <img src="docs/img/seal-light.svg" alt="Seal: BiblioFinder, handbuilt by Ymid, Java 22, Spring Boot 3.3, PostgreSQL, Alura Latam challenge, 2024. Serial: the Gutendex request for Don Quijote" width="880" />
</picture>

<sub>The serial is the request a search for "don quijote" sends, as `Principal` builds it with
`URLEncoder`.
Each tick of the ring is a character of it. By [Ymid Ortega](https://github.com/YmidOrtega).</sub>
