<p align="center">
  <a href="https://scrapfly.io/blog/posts/how-to-scrape-imdb"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="IMDb Scraper for Python. Titles, charts and reviews." width="100%">
  </picture></a>
</p>

# IMDb Scraper for Python

Use a title ID with `scrape_reviews` for audience reviews. For a cast or crew member, pass a person ID to `scrape_person`.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-imdb) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/imdb-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [imdb.py](imdb.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_chart` | None | `chart_type` |
| `scrape_person` | `person_id` | None |
| `scrape_reviews` | `title_id` | None |
| `scrape_search` | `query` | None |
| `scrape_titles` | `urls` | None |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_reviews '{"title_id": "TITLE_ID"}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Extracted fields

Each JSON Schema lists common fields. A page may omit some of them.

### `scrape_reviews`

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "id": {"type": "string"},
      "author": {"type": ["string", "null"]},
      "summary": {"type": ["string", "null"]},
      "text": {"type": ["string", "null"]},
      "rating": {"type": ["integer", "null"]},
      "spoiler": {"type": "boolean"}
    }
  }
}
```

<details>
<summary><code>scrape_chart</code> · rank, id, url, name</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "rank": {"type": ["integer", "null"]},
      "id": {"type": "string"},
      "url": {"type": "string"},
      "name": {"type": ["string", "null"]},
      "type": {"type": ["string", "null"]},
      "rating_value": {"type": ["number", "null"]},
      "rating_count": {"type": ["integer", "null"]},
      "year": {"type": ["integer", "null"]}
    }
  }
}
```

</details>

<details>
<summary><code>scrape_person</code> · id, url, name, bio</summary>

```json
{
  "type": "object",
  "properties": {
    "id": {"type": ["string", "null"]},
    "url": {"type": "string"},
    "name": {"type": ["string", "null"]},
    "bio": {"type": ["string", "null"]},
    "birth_date": {"type": ["string", "null"]},
    "professions": {"type": ["array", "null"], "items": {"type": "string"}},
    "filmography": {
      "type": ["array", "null"],
      "items": {
        "type": "object",
        "properties": {
          "id": {"type": ["string", "null"]},
          "name": {"type": ["string", "null"]},
          "type": {"type": ["string", "null"]},
          "category": {"type": ["string", "null"]}
        }
      }
    }
  }
}
```

</details>

<details>
<summary><code>scrape_search</code> · id, url, name, type</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "id": {"type": "string"},
      "url": {"type": "string"},
      "name": {"type": ["string", "null"]},
      "type": {"type": ["string", "null"]},
      "year": {"type": ["integer", "null"]},
      "rating_value": {"type": ["number", "null"]},
      "rating_count": {"type": ["integer", "null"]}
    }
  }
}
```

</details>

<details>
<summary><code>scrape_titles</code> · id, url, name, type</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "id": {"type": "string"},
      "url": {"type": "string"},
      "name": {"type": "string"},
      "type": {"type": ["string", "null"]},
      "rating_value": {"type": ["number", "null"]},
      "rating_count": {"type": ["integer", "null"]},
      "description": {"type": ["string", "null"]}
    }
  }
}
```

</details>

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/imdb-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
