# Redlist

Redlist is a .NET Core console application that generates red-list data for
nature areas. It combines red-list rule definitions from Artsdatabanken with
spatial classification data stored in PostgreSQL, then exports the matching
areas as JSON.

## What it does

The application:

1. Reads PostgreSQL connection settings from a JSON configuration file.
2. Downloads assessment definitions from:
   `https://test.artsdatabanken.no/data/json/rv/definitions.json`
3. Parses themes, assessment units, red-list categories, and rules.
4. Builds SQL queries matching nature-system codes and description variables.
5. Resolves predecessor nature-system codes where required.
6. Queries PostgreSQL for matching nature areas.
7. Writes the result to `rv.json`.

Assessment units and rules without matching nature areas are removed from the
generated output.

## Running

The first argument is the path to a JSON configuration file:

```bash
dotnet run -- path/to/config.json
```

The configuration file must contain these properties:

```json
{
  "host": "localhost",
  "user": "database-user",
  "pass": "database-password",
  "db": "database-name"
}
```

The output file is written as `rv.json` in the application's current working
directory.

## Operating modes

By default, the application queries local IDs and also writes the relevant
red-list category codes back to the PostgreSQL database.

Providing a second command-line argument switches to geometry-ID mode:

```bash
dotnet run -- path/to/config.json any-second-argument
```

In this mode, the application returns geometry IDs and does not insert
red-list category codes into the database.

## Project structure

- `Rødliste/Program.cs` — application entry point and output generation.
- `Rødliste/Tema.cs` — theme model and definition parsing.
- `Rødliste/Vurderingsenhet.cs` — assessment-unit model and parsing.
- `Rødliste/Regel.cs` — rule model and SQL condition construction.
- `Rødliste/Sql.cs` — PostgreSQL queries, predecessor lookup, and category
  updates.

## Dependencies

- .NET Core 2.1
- `Newtonsoft.Json`
- `Npgsql`
