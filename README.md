# Free Public APIs 2026 🚀

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![License: CC0](https://img.shields.io/badge/License-CC0-lightgrey.svg)](LICENSE)

> A curated list of **free public APIs** for developers — no-key APIs you can call right now, plus generous free-tier APIs for real projects. Perfect for portfolio projects, hackathons, learning, and MVPs.

Every API below is real and well-known, with a link to its official documentation. **Auth** tells you what you need before your first call:

- **No key** — call it immediately, no signup
- **Free key** — free signup, then use your API key

> ⭐ If this list saves you time, please **star the repo** so other developers can find it!

---

## Contents

- [Quick Start: 5 APIs With No Key](#quick-start-5-apis-with-no-key)
- [Weather](#weather)
- [Currency & Finance](#currency--finance)
- [News](#news)
- [Maps & Location](#maps--location)
- [Images & Media](#images--media)
- [Entertainment & Fun](#entertainment--fun)
- [Food](#food)
- [Sports](#sports)
- [Science & Space](#science--space)
- [Books & Language](#books--language)
- [Developer Tools & Testing](#developer-tools--testing)
- [India APIs & Open Data](#india-apis--open-data)
- [How to Choose an API](#how-to-choose-an-api)
- [Contributing](#contributing)

---

## Quick Start: 5 APIs With No Key

Copy, paste, run — no signup needed:

```bash
# Weather forecast for any coordinates (Open-Meteo)
curl "https://api.open-meteo.com/v1/forecast?latitude=22.19&longitude=88.19&current_weather=true"

# Country data (REST Countries)
curl "https://restcountries.com/v3.1/name/india"

# Fake REST API for testing (JSONPlaceholder)
curl "https://jsonplaceholder.typicode.com/posts/1"

# Pokémon data (PokéAPI)
curl "https://pokeapi.co/api/v2/pokemon/pikachu"

# A random joke (JokeAPI)
curl "https://v2.jokeapi.dev/joke/Programming?type=single"
```

---

## Weather

| API | Description | Auth |
|---|---|---|
| [Open-Meteo](https://open-meteo.com/) | Free weather forecast API with hourly/daily data, no signup | No key |
| [OpenWeather](https://openweathermap.org/api) | Current weather, forecasts, maps; popular free tier | Free key |
| [WeatherAPI](https://www.weatherapi.com/) | Weather, astronomy, air quality, sports fixtures | Free key |

## Currency & Finance

| API | Description | Auth |
|---|---|---|
| [Frankfurter](https://www.frankfurter.app/) | Currency exchange rates from the European Central Bank | No key |
| [ExchangeRate-API](https://www.exchangerate-api.com/) | Exchange rates for 160+ currencies, easy JSON | Free key |
| [CoinGecko](https://www.coingecko.com/en/api) | Cryptocurrency prices, market data, coin metadata | Free key |

## News

| API | Description | Auth |
|---|---|---|
| [NewsAPI](https://newsapi.org/) | Headlines and articles from 150,000+ sources | Free key |
| [GNews](https://gnews.io/) | News search and top headlines in many languages | Free key |
| [The Guardian Open Platform](https://open-platform.theguardian.com/) | Full Guardian article archive and content API | Free key |

## Maps & Location

| API | Description | Auth |
|---|---|---|
| [Nominatim (OpenStreetMap)](https://nominatim.org/release-docs/develop/api/Overview/) | Geocoding and reverse geocoding from OpenStreetMap data | No key |
| [REST Countries](https://restcountries.com/) | Country names, capitals, flags, currencies, languages | No key |
| [ipapi](https://ipapi.co/) | IP geolocation: country, city, timezone, currency | No key* |
| [IP-API](https://ip-api.com/) | Fast IP location lookup (free endpoint is HTTP) | No key |

\* Free tier has request limits; check the docs for current terms.

## Images & Media

| API | Description | Auth |
|---|---|---|
| [Unsplash](https://unsplash.com/developers) | High-quality free photos with search | Free key |
| [Pexels](https://www.pexels.com/api/) | Free stock photos and videos | Free key |
| [Pixabay](https://pixabay.com/api/docs/) | Free images, videos, and music search | Free key |
| [DiceBear](https://www.dicebear.com/) | Generate avatar images from a seed string | No key |
| [UI Avatars](https://ui-avatars.com/) | Initials-based avatar images from a name | No key |
| [QR Code API (goqr.me)](https://goqr.me/api/) | Generate QR code images from any text/URL | No key |

## Entertainment & Fun

| API | Description | Auth |
|---|---|---|
| [PokéAPI](https://pokeapi.co/) | Pokémon, moves, abilities, evolution chains | No key |
| [SWAPI](https://swapi.dev/) | Star Wars films, characters, planets, starships | No key |
| [Rick and Morty API](https://rickandmortyapi.com/) | Characters, episodes, and locations | No key |
| [JokeAPI](https://v2.jokeapi.dev/) | Jokes by category with content filters | No key |
| [Advice Slip](https://api.adviceslip.com/) | Random pieces of advice | No key |
| [Open Trivia Database](https://opentdb.com/api_config.php) | Trivia questions for quiz apps | No key |
| [Dog CEO](https://dog.ceo/dog-api/) | Random dog images by breed | No key |
| [Cat Facts](https://catfact.ninja/) | Random cat facts | No key |

## Food

| API | Description | Auth |
|---|---|---|
| [TheMealDB](https://www.themealdb.com/api.php) | Recipes, ingredients, and meal images | No key* |
| [Open Food Facts](https://openfoodfacts.github.io/openfoodfacts-server/api/) | Open database of food products and nutrition | No key |
| [Spoonacular](https://spoonacular.com/food-api) | Recipes, nutrition, meal planning, ingredients | Free key |

\* A free test key is provided in the docs; production use needs your own key.

## Sports

| API | Description | Auth |
|---|---|---|
| [football-data.org](https://www.football-data.org/) | Football competitions, fixtures, standings, scorers | Free key |
| [TheSportsDB](https://www.thesportsdb.com/api.php) | Teams, players, events, and artwork for many sports | Free key* |

\* A free test key is provided in the docs.

## Science & Space

| API | Description | Auth |
|---|---|---|
| [NASA APIs](https://api.nasa.gov/) | Astronomy Picture of the Day, Mars rovers, asteroids, EPIC | Free key |
| [USGS Earthquake Catalog](https://earthquake.usgs.gov/fdsnws/event/1/) | Real earthquake data worldwide, queryable by time/place | No key |

## Books & Language

| API | Description | Auth |
|---|---|---|
| [Open Library](https://openlibrary.org/developers/api) | Book search, covers, authors, editions | No key |
| [Google Books](https://developers.google.com/books) | Book search and metadata from Google Books | Free key |
| [Free Dictionary API](https://dictionaryapi.dev/) | English word definitions, phonetics, examples | No key |
| [MyMemory Translation](https://mymemory.translated.net/doc/spec.php) | Translation memory API for many language pairs | No key* |

\* Anonymous use has daily limits; a free email/key raises them.

## Developer Tools & Testing

| API | Description | Auth |
|---|---|---|
| [JSONPlaceholder](https://jsonplaceholder.typicode.com/) | Fake REST API: posts, users, todos, comments | No key |
| [DummyJSON](https://dummyjson.com/) | Dummy products, users, carts, quotes with search | No key |
| [ReqRes](https://reqres.in/) | Hosted REST API for front-end testing and demos | No key* |
| [GitHub REST API](https://docs.github.com/en/rest) | Repos, users, issues, search — build GitHub tools | No key* |
| [Leadsets](https://www.leadsets.ai/docs/mcp) | B2B people & company search, contact enrichment, email verification, and website scraping (1,000 free enrichments + 100 free search records) | Free key |

\* Unauthenticated use is rate-limited; a free token/key raises limits. Check docs.

## India APIs & Open Data

| API | Description | Auth |
|---|---|---|
| [data.gov.in](https://data.gov.in/) | India's open government data platform and APIs | Free key |
| [Razorpay IFSC API](https://ifsc.razorpay.com/) | Look up Indian bank branch details by IFSC code | No key |
| [India Post Pincode API](https://api.postalpincode.in/) | Post office details by Indian PIN code | No key |

---

## How to Choose an API

1. **Prototype fast:** start with a **No key** API — you can build today.
2. **Check the free tier:** before launching, read the provider's current limits and terms on their official docs (limits change).
3. **Protect your key:** never commit API keys to GitHub; use environment variables.
4. **Cache responses:** weather, rates, and news don't change every second — caching keeps you inside free limits.
5. **Respect terms:** attribution, rate limits, and acceptable-use rules keep free APIs free for everyone.

## Contributing

Found a great free API that's missing? See [CONTRIBUTING.md](CONTRIBUTING.md) — one API per pull request, official docs link, and honest auth info.

## License

This list is released under [CC0](LICENSE) — copy it, remix it, use it anywhere. Each API remains under its own provider's terms.

---

Maintained by [Sujan Purkait](https://github.com/SujanPurkait) — IT Engineer building websites, mobile apps, and custom software.
