# Mystic Geo Store — Source of Truth (SoT)

This repository contains the **Source of Truth (SoT)** datasets used to generate the
Dart/Flutter package **[`mystic_geo_store`](https://pub.dev/packages/mystic_geo_store)**.

It is intended for **maintainers and contributors** who want to:
- update or correct geo metadata
- regenerate Dart constants
- validate data integrity
- track dataset changes over time

> ✅ Note: The [`mystic_geo_store`](https://pub.dev/packages/mystic_geo_store) runtime package does **not** ship these JSON files.
> It ships only generated Dart code.

---

## Repository structure

All datasets live under the `sot/` directory:

```

sot/
countries.json
dial_codes.json
currencies.json

states/
a.json
b.json
...
z.json
other.json
index.json (optional)

cities/
pk.json
us.json
...

````

### High-level relationships

- **Countries** are keyed by **ISO2** (ISO 3166-1 alpha-2, e.g. `"PK"`).
- **States** belong to a country (via `countryIso2`) and have a stable `id`.
- **Cities** belong to a country (via file name) and join to a state using `stateId`.
- **Dial codes** are indexed by `countryIso2`, with support for multiple dial codes per country.
- **Currencies** include:
  - canonical currency records keyed by ISO 4217 code (e.g. `"USD"`)
  - `currencyCodeByCountryIso2`
  - `countryIso2sByCurrencyCode`

---

## Data formats

### `sot/countries.json`

```json
{
  "countries": [
    { "iso2": "PK", "name": "Pakistan", "flag": "🇵🇰" }
  ]
}
````

### `sot/dial_codes.json`

```json
{
  "dialCodesByCountryIso2": {
    "PK": ["+92"],
    "US": ["+1"]
  }
}
```

### `sot/currencies.json`

```json
{
  "currencies": {
    "USD": { "code": "USD", "name": "US Dollar", "symbol": "$" }
  },
  "currencyCodeByCountryIso2": {
    "US": "USD"
  },
  "countryIso2sByCurrencyCode": {
    "USD": ["US"]
  }
}
```

### `sot/states/<bucket>.json`

States are split alphabetically by country name bucket (A–Z + OTHER) to keep files manageable:

```json
{
  "states": [
    { "id": "pk-pb", "name": "Punjab", "countryIso2": "PK" }
  ]
}
```

### `sot/cities/<iso2>.json`

Cities are stored per-country:

```json
{
  "cities": [
    {
      "id": "pk-lhr",
      "name": "Lahore",
      "stateId": "pk-pb",
      "iata": "LHE"
    }
  ]
}
```

> `iata` is optional and may be omitted or null.

---

## Conventions & rules

To keep generation deterministic and joins correct, contributors should follow these rules:

### ISO2 normalization

* `iso2` must be uppercase (e.g. `"PK"`, not `"pk"`)

### Stable IDs

* `state.id` must be stable once published (used to join cities)
* `city.id` must be stable once published

### Referential integrity

* Every `state.countryIso2` must exist in `countries.json`
* Every `city.stateId` must exist in the state datasets
* Dial codes and currency mappings must reference valid ISO2 codes/currency codes

### Deterministic ordering

Although the generator will sort inputs, it’s recommended to keep lists reasonably ordered
to improve readability and reduce diffs:

* States sorted by `(countryIso2, name, id)`
* Cities sorted by `(stateId, name, id)`

---

## Regenerating [`mystic_geo_store`](https://github.com/s1lent-warrior/mystic_geo_store)

This SoT repo is used by the [`mystic_geo_store`](https://github.com/s1lent-warrior/mystic_geo_store) generator tool.

### Example (from the [`mystic_geo_store`](https://github.com/s1lent-warrior/mystic_geo_store) package repo)

If you have this repo locally (or in CI), you can run:

```bash
dart run tool/generate.dart --input /path/to/this-repo --out lib --emit-models
```

The generator expects an input that contains `sot/` at the root.

You may also provide a zip file:

```bash
dart run tool/generate.dart --input path/to/geo_sot.zip --out lib
```

---

## Validation (recommended)

Before committing changes, it’s recommended to run:

* JSON formatting checks
* schema validation (if you add one)
* join validation:

  * every city references an existing stateId
  * every state references a valid country ISO2
  * currency/dial mappings reference known keys

If you have CI, consider adding a simple integrity validation job to prevent
accidental corruption.

---

## Versioning & releases

This repository may evolve independently of the [`mystic_geo_store`](https://github.com/s1lent-warrior/mystic_geo_store) package.

Recommended workflow:

1. Update SoT datasets
2. Run validation checks
3. Regenerate the Dart package
4. Tag a release here (optional)
5. Release a new [`mystic_geo_store`](https://github.com/s1lent-warrior/mystic_geo_store) version referencing that SoT snapshot

---

## License

**Important:** The license of this repository depends on the provenance of the data.

* If this dataset is derived from third-party sources, you must comply with their
  terms and attribution requirements.
* If you are unsure about licensing, do not publish the data publicly until it’s verified.

Add a `LICENSE` file here once the dataset’s license is confirmed.
Also consider adding an `ATTRIBUTION.md` if required by upstream sources.

---

## Contributing

Contributions are welcome! Please:

1. Open an issue describing the change (bugfix, additions, corrections)
2. Include sources/justification for data updates (where possible)
3. Keep IDs stable whenever possible
4. Ensure referential integrity is preserved

---

## Related projects

* **[`mystic_geo_store`](https://pub.dev/packages/mystic_geo_store)**: the runtime Dart/Flutter package generated from this SoT dataset.

