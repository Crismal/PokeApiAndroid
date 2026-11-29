# Pokédex modules and completion roadmap

Reviewed: 2026-11-29. “Phases” means the implementation stages needed to finish this app.

This is a code-based inventory and proposed completion plan for the existing [Pokédex design](https://www.figma.com/design/THLxZSlOoUYMZrjFg0Kl1M/Pok%C3%A9dex?node-id=18241-2789). It does not authorize implementing every item at once or publishing the app. Screenshots establish screen structure; exact spacing, typography, and missing assets still require design review.

## What “module” means here

There is **one Gradle module, `:app`**, declared in [settings.gradle.kts](../settings.gradle.kts). The areas below are logical responsibilities and product features inside that module, not separate Gradle libraries. Keep this simple structure unless a concrete dependency or maintenance problem justifies splitting it.

## Current implementation baseline

The 2026-11-29 synchronization brings Home, Filters, caching, the roadmap, and the latest-develop workflow guidance into the same `develop`/`master` baseline. Search remains separate. This synchronization changes documentation and branch integration only; application source is unchanged from the previously implemented Filters build.

Before synchronization, these refs were inspected:

- **Previous integration baseline:** `origin/develop` at `3854a6f` contained the Home list, pagination, Room persistence, and image caching.
- **Filters included by this synchronization:** commit `4cfc243`, included in `origin/master` at `16c19c1`, implements the filter sheet and schema 3. That commit is included in the synchronized baseline.
- **Search implemented elsewhere:** `origin/feature/local-pokemon-search` at `fc06780` implements the local ID/name catalogue and search. It remains outside the synchronized `develop`/`master` baseline.
- **Not implemented in the inspected application branches:** sorting, generation selection, card-to-profile navigation, and the About, Stats, and Evolution profile screens.

These are implementation observations, not a fresh runtime test or confirmation that a feature meets every design requirement. Git branch names can move; refresh this baseline when work is integrated.

## Existing technical areas

### Application shell and dependency construction

Implemented in [MainActivity.kt](../app/src/main/java/com/cristianalmendro/pokeapi/MainActivity.kt) and [PokeApiApplication.kt](../app/src/main/java/com/cristianalmendro/pokeapi/PokeApiApplication.kt). The application creates shared repository, database, HTTP, and image-loader dependencies. The activity hosts the Compose theme and Home screen. Navigation to other screens is still needed.

### Home presentation and state

Implemented in [ui/home](../app/src/main/java/com/cristianalmendro/pokeapi/ui/home): `HomeScreen`, `HomeViewModel`, `HomeUiState`, `PokemonCard`, and `PokemonTypeStyle`.

Home renders IDs, names, type badges, artwork, loading, empty, error, and end states. The ViewModel coordinates 20-item pagination, retry, and duplicate prevention. Filters is included in this area; Search extends it on its separate feature branch. Sorting and generation selection remain to be added.

### Domain models and data contracts

Implemented in [data/Pokemon.kt](../app/src/main/java/com/cristianalmendro/pokeapi/data/Pokemon.kt): the current Pokemon model, page model, and repository contract. The synchronized baseline includes card data, size fields, and filter matching models; the profile screens will need additional models. Keep presentation formatting out of API parsing and filter rules out of composable rendering.

### Networking and repository

Implemented in [data](../app/src/main/java/com/cristianalmendro/pokeapi/data): `JsonHttpClient`, `OkHttpJsonClient`, `PokeApiService`, and `PokeApiRepository`. This area handles API responses, page cursors, bounded detail requests, and cache-first data access. Networking stays outside composables.

### Persistent storage

Implemented in [data/local](../app/src/main/java/com/cristianalmendro/pokeapi/data/local): `PokemonDatabase`, DAOs, entities, converters, and `RoomPokemonLocalDataSource`. The synchronized baseline stores card details, ordered pages, size fields, and type-defense data in schema 3. The separate Search branch introduces catalogue tables using its earlier schema 2. Their combined migration path still needs integration work.

### Artwork and HTTP caching

Implemented in [data/image/PokemonImageLoader.kt](../app/src/main/java/com/cristianalmendro/pokeapi/data/image/PokemonImageLoader.kt). Coil stores image files outside Room, with a 100 MiB disk cache and a memory limit of 15% of app memory. HTTP responses have a separate cache. See [local storage](local-storage.md) for offline and eviction limitations.

### Theme and resources

Implemented in [ui/theme](../app/src/main/java/com/cristianalmendro/pokeapi/ui/theme) and [app resources](../app/src/main/res). Existing type colors and icons should be reused. See [resources](resources.md) for imported assets. Exact height/weight silhouettes, generation artwork packaging, and font availability need review; existing estimated dimensions are not verified Figma measurements.

### Verification and AI collaboration

Existing [unit tests](../app/src/test/java/com/cristianalmendro/pokeapi) cover service, repository, and Home state behavior. Existing [device tests](../app/src/androidTest/java/com/cristianalmendro/pokeapi) cover Home UI, persistence, and image caching. Filters tests are included; Search has additional tests on its separate branch; those results do not replace validation of the combined app.

[AGENTS.md](../AGENTS.md), [local skills](../.agents/skills), the [API reference](api/pokeapi/README.md), [model guide](ai-model-guide.md), and [capability tracker](ai-capabilities.md) support the learning workflow. They are development resources, not Android runtime modules.

## User-facing feature areas

- **Home list:** implemented in `develop`; integrate the remaining Home controls and verify combined states.
- **Search:** implemented on its feature branch; integrate the local catalogue, exact-ID and partial-name matching, retry, and lazy detail loading.
- **Filters:** included in the synchronized baseline: Types, Weaknesses, Heights, Weights, inclusive Number Range, Reset, and Apply. Preserve the limit of three selections per group and the explicit cached-data scope.
- **Sorting:** planned sheet with smallest number, highest number, A–Z, and Z–A options shown in the screenshots.
- **Generations:** planned selection sheet with generation cards. The screenshots show generations I–VIII; confirm whether that is the intended app scope before extending it.
- **Profile navigation and header:** planned card tap, selected Pokemon identity, artwork, number, types, back navigation, and About/Stats/Evolution tabs.
- **About:** planned description, species and physical data, abilities, weaknesses, and the training/breeding/location sections visible in the longer screenshots. Confirm game/version context and missing-data presentation for those extended sections.
- **Stats:** planned base-stat display, total, type defenses, and any derived min/max values once their calculation assumptions are agreed.
- **Evolution:** planned evolution-chain display, branch handling, and navigation to an available evolved Pokemon.

## Completion phases

### Phase 0 — Repair the integration baseline

- [x] Bring the implemented Filters work and pending documents into the synchronized `develop`/`master` baseline with developer authorization. Ordinary future features still start from `develop`; keeping stable and integration branches identical is not a requirement during ongoing feature development.
- [ ] Integrate Search while preserving Filters. Resolve the shared Home/ViewModel/repository changes deliberately rather than choosing one branch's files wholesale.
- [ ] Design and test the combined database schema. A schema-3 installation from Filters may lack search tables; simply registering Search's old 1→2 migration does not upgrade that installation. Preserve existing pages, details, catalogue rows, and image caches across supported upgrade paths.
- [ ] Reconcile README and local API references with the actual integrated behavior.

**Done when:** a fresh install and supported existing installations run the same integrated Home/Search/Filters implementation from `develop`, with migration and regression checks passing.

### Phase 1 — Complete and unify Home behavior

- [ ] Verify search and filters together. Search currently uses a complete ID/name index, while Filters evaluates saved detail rows. Agree on their interaction and clearly communicate partial cache coverage.
- [ ] Preserve existing filter rules: at most three selections per group; ANY selected option within a group; ALL active groups must match; draft selections apply only on Apply.
- [ ] Verify the 1–1000 slider baseline and expansion for higher available cached IDs. Clarify National Pokédex species numbers versus API variant/form resource IDs before using those IDs interchangeably in other features.
- [ ] Test clearing search, Reset/Apply, dismissal, no matches, failed metadata preparation, pagination resumption, and retry without duplicate requests or lost results.
- [ ] Review Home and filter visuals manually, including the missing silhouettes and estimated dimensions.

**Done when:** the combined Home workflow is predictable, explains cache coverage, and is ready for developer feedback on an installed debug build.

### Phase 2 — Add sorting and generation selection

- [ ] Implement the Sort sheet and its four visible options. Define whether sorting covers the catalogue, saved matches, or another agreed dataset; sorting only one displayed page must not masquerade as sorting the entire Pokédex.
- [ ] Implement the Generations sheet after confirming single/multiple selection and whether the scope stops at generation VIII.
- [ ] Obtain and document the generation/species data contract and cache the metadata needed for selection. Do not infer generation membership from pagination offsets or assume every form's resource ID is a National Pokédex number.
- [ ] Compose generation and sort selections with search and filters using one documented result scope and deterministic ordering.
- [ ] Add the needed generation images with valid resource names and verify selection, clearing, loading, empty, and error behavior.

**Depends on:** the integrated Home state and query behavior from phases 0–1.

**Done when:** all Home controls work together and their result coverage is clear to the user.

### Phase 3 — Build the profile shell and About screen

- [ ] Add card-to-profile navigation and Back behavior, preserving the Home list position and active controls.
- [ ] Implement the shared profile header and About/Stats/Evolution tab state.
- [ ] Expand the local API reference for the species, abilities, and other profile data actually required; add persistent models and tested migrations where needed.
- [ ] Implement About fields shown in the design, including the longer training and breeding sections. For location/encounter information, agree on the relevant game/version before presenting results.
- [ ] Define readable fallbacks for absent descriptions, unknown gender values, unavailable encounters, missing artwork, and offline uncached details.

**Depends on:** stable Pokemon identity and shared cache behavior. The profile shell can be developed separately from sorting once phase 0 is complete.

**Done when:** opening a card shows the correct cached or fetched profile, About is usable, and Back restores Home context.

### Phase 4 — Finish Stats and Evolution

- [ ] Map and cache base stats, display their total, and reuse the defensive-type calculation consistently.
- [ ] Confirm the level, nature, IV, and EV assumptions for any derived min/max stat values before implementing formulas; base stats and calculated battle stats must be distinguishable.
- [ ] Document and implement evolution-chain data, including branches, single-stage Pokemon, and available evolution conditions. Avoid showing a single linear chain for every species.
- [ ] Support navigation to an evolution without breaking Back navigation or changing the wrong Pokemon's profile state.
- [ ] Test loading, missing data, request cancellation, retry, and offline cache reuse for both tabs.

**Done when:** all three profile tabs match their selected Pokemon, handle incomplete data, and follow the agreed design scope.

### Phase 5 — Validate and deliver the simple app

- [ ] Review the integrated screens against the screenshots/Figma. Resolve missing assets, clipped labels, estimated spacing, and text scaling issues.
- [ ] Check accessibility labels, selected states, touch targets, scrolling, and navigation with system Back.
- [ ] Verify fresh install, supported database upgrades, rotation, process recreation, cached offline use, image eviction, and recoverable network failures without clearing developer data.
- [ ] Run the relevant unit tests, device tests, lint, and debug build. Record actual results and remaining limitations.
- [ ] Install and launch the final debug build on the agreed device, leave the relevant screen open, and collect feedback as steps → expected result → actual result.
- [ ] Update this roadmap, README, and local API documentation to reflect the final integrated behavior.

**Done when:** the agreed Home controls and profile tabs work together, required checks pass, and the developer accepts the manual test results. Store publication, signing a public release, or merging a release requires a separate request.

## Scope boundaries and decisions

Login, accounts, favorites, teams, battle simulation, notifications, cloud synchronization, and settings are not requirements established by the inspected Pokédex screenshots. References to legacy iOS assets or screens do not automatically add those features to this app.

The remaining decisions are the intended generation scope, combined search/filter/sort coverage, profile game/version context, and derived-stat assumptions. Clarify each before its implementation rather than blocking this documentation task or inventing requirements. No completion percentage or delivery date is assigned without agreed scope and estimates.

For each feature, follow the repository's current GitFlow, local-reference, Clean Code, verification, and manual-test handoff instructions. Implement and review the phases in focused changes; this roadmap is a planning document, not a request to execute them all now.
