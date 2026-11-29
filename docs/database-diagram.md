# Room database diagram

The core schema below is Room **v3** on `develop`. Room **v4** on `master` adds the two Search tables shown in the second diagram and retains the core schema.

The exported Room schemas are the source of truth. [Core schema v3](../app/schemas/com.cristianalmendro.pokeapi.data.local.PokemonDatabase/3.json) · [Search schema v4](https://github.com/Crismal/PokeApiAndroid/blob/b14194212d2fca91ed61e0c63424da0dc55005cb/app/schemas/com.cristianalmendro.pokeapi.data.local.PokemonDatabase/4.json)

## Core tables

```mermaid
erDiagram
    pokemon_pages ||--o{ pokemon_page_entries : contains
    pokemon ||..o{ pokemon_page_entries : appears_in

    pokemon {
        INTEGER id PK
        TEXT name
        TEXT types "JSON list"
        TEXT artworkUrl "nullable"
        INTEGER heightDecimetres "nullable"
        INTEGER weightHectograms "nullable"
    }
    pokemon_pages {
        INTEGER offset PK
        INTEGER pageSize PK
        INTEGER nextOffset "nullable at end of list"
        INTEGER itemCount
        INTEGER fetchedAtMillis
    }
    pokemon_page_entries {
        INTEGER offset PK, FK
        INTEGER pageSize PK, FK
        INTEGER position PK
        INTEGER pokemonId FK "indexed"
    }
    type_defenses {
        TEXT name PK
        TEXT doubleDamageFrom "JSON list"
        TEXT halfDamageFrom "JSON list"
        TEXT noDamageFrom "JSON list"
    }
```

- A cached page is keyed by `(offset, pageSize)`. Each page entry adds `position` to that key to preserve the order returned by the API.
- Each entry references one page by `(offset, pageSize)` and one Pokémon by `pokemonId`. Deleting either parent cascades to its entries. The `pokemonId` index supports reverse lookups.
- The filter cache looks up `type_defenses` by type name in application code. Pokémon types are stored as JSON, so the schema has no foreign key between these tables.
- Room stores artwork URLs. The image cache stores the artwork files. See [local storage behavior](local-storage.md).

## Search tables added in v4

```mermaid
erDiagram
    pokemon_search_index {
        INTEGER id PK
        TEXT name
        TEXT normalizedName
    }
    pokemon_search_state {
        INTEGER id PK "app uses 0"
        INTEGER itemCount
        INTEGER syncedAtMillis
    }
```

The index stores Pokémon IDs and names independently of cached details, so an ID can be searchable before its details are downloaded. The app writes the index and completion record in one transaction. SQLite declares no foreign keys for these tables.

## Migration paths

- `1 → 3` and `2 → 3` add nullable height and weight fields and create `type_defenses`. Version 2 was used by the earlier Search build. These migrations preserve existing page, Pokémon, and Search data.
- `3 → 4` creates the Search tables if missing and preserves any Search rows carried forward from version 2. Version 4 registers both the core and Search tables with Room.

Update this file in the same change whenever the Room database changes. Check the current export and migration code, then update the diagram, keys, relationships, and migration notes as needed. Review branch-specific notes when schema changes are integrated into `develop`.
