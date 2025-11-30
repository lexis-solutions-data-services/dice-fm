![banner](https://imgur.com/a/bNaNqot)

# Dice.fm Event Scraper

👋 Welcome to the Dice.fm Event Scraper, an Apify actor designed to help you collect event, concert, and show data from [Dice.fm](https://dice.fm). With this scraper, you can search and analyze events worldwide automatically and efficiently.

<p align="center">
  <img src="https://apify-image-uploads-prod.s3.us-east-1.amazonaws.com/DevbkY3adMTBuoECt-actor-HFkOjRsf9lwyz0mW1-nO7qVOHsBb-DICE_%28Ticketing_Company%29_logo.png" alt="Dice.fm Scraper" style="height: 60px; margin-right: 15px;" /><a href="https://apify.com/lexis-solutions/dice-fm" target="_blank">
    <img src="https://img.shields.io/badge/Try%20it%20on-Apify-0066FF?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iNDA4IiBoZWlnaHQ9IjQwOCIgdmlld0JveD0iMCAwIDQwOCA0MDgiIGZpbGw9Im5vbmUiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI+CjxnIGNsaXAtcGF0aD0idXJsKCNjbGlwMF8zNDFfNDE1NykiPgo8cGF0aCBkPSJNMjE4LjY5NSAxMDRIMzAwLjk3QzMwMi42NDMgMTA0IDMwNCAxMDUuMzU3IDMwNCAxMDcuMDNWMjMyLjc2NkMzMDQgMjM1Ljc3OCAzMDAuMDgzIDIzNi45NDUgMjk4LjQzNCAyMzQuNDI1TDIxNi4xNTkgMTA4LjY5QzIxNC44NDEgMTA2LjY3NCAyMTYuMjg3IDEwNCAyMTguNjk1IDEwNFoiIGZpbGw9IndoaXRlIi8+CjxwYXRoIGQ9Ik0xODkuMzA1IDEwNEgxMDcuMDNDMTA1LjM1NyAxMDQgMTA0IDEwNS4zNTcgMTA0IDEwNy4wM1YyMzIuNzY2QzEwNCAyMzUuNzc4IDEwNy45MTcgMjM2Ljk0NSAxMDkuNTY2IDIzNC40MjVMMTkxLjg0IDEwOC42OUMxOTMuMTU5IDEwNi42NzQgMTkxLjcxMyAxMDQgMTg5LjMwNSAxMDRaIiBmaWxsPSJ3aGl0ZSIvPgo8cGF0aCBkPSJNMjAyLjU5MSAyMDQuNjY4TDEwOS4xMjcgMjk4LjgzNUMxMDcuMjI5IDMwMC43NDcgMTA4LjU4MyAzMDQgMTExLjI3OCAzMDRIMjk2LjhDMjk5LjQ4MyAzMDQgMzAwLjg0MiAzMDAuNzcgMjk4Ljk2NyAyOTguODUyTDIwNi45MDggMjA0LjY4NUMyMDUuNzI2IDIwMy40NzUgMjAzLjc4MiAyMDMuNDY4IDIwMi41OTEgMjA0LjY2OFoiIGZpbGw9IndoaXRlIi8+CjwvZz4KPGRlZnM+CjxjbGlwUGF0aCBpZD0iY2xpcDBfMzQxXzQxNTciPgo8cmVjdCB3aWR0aD0iMjAwIiBoZWlnaHQ9IjIwMCIgZmlsbD0id2hpdGUiIHRyYW5zZm9ybT0idHJhbnNsYXRlKDEwNCAxMDQpIi8+CjwvY2xpcFBhdGg+CjwvZGVmcz4KPC9zdmc+Cg==&logoColor=white" alt="Try it on Apify" style="border-radius: 12px; height: 60px;" />
  </a>
</p>


## Introduction

## 📊 Actor Stats

| Stat | Value |
|------|-------|
| **Version** | `0.0.2` |
| **Last Update** | Nov 30, 2025 |

---



Dice.fm Event Scraper is a web scraping tool that enables you to extract event data from the Dice.fm platform. It is ideal for promoters, music industry researchers, concert fans, and anyone who wants to monitor or analyze music events at scale.

## Use Cases

- **Promoters** can monitor event trends and popular venues.
- **Researchers** can analyze event data, ticket prices, and concert locations.
- **Event Finder** can discover the latest events in their favorite cities.
- **Media & Bloggers** can collect event data for content or articles.

## Input 📥

To use this actor, you can provide the following input fields:

- **startUrls** (array, optional): List of Dice.fm URLs to start scraping from (event, venue, artist, promoter, or city).
  - Example: `[ { "url": "https://dice.fm/browse/london-54d8a23438fe5d27d500001c" } ]`
- **maxItems** (integer, required): Maximum number of items to extract. Default: 10
- **proxyConfiguration** (object, required): Your Apify proxy configuration. Default: `{ "useApifyProxy": true, "apifyProxyGroups": [] }`
- **debugMode** (boolean, optional): Activate to see detailed logs. Default: `false`
- **query** (string, optional): Query to search for (e.g., city, artist, venue, etc.)
- **type** (string, optional): Type to search for. Options: `city`, `event`, `artist`, `venue`, `promoter`. Default: `city`
- **priceFrom** (string, optional): Minimum ticket price. Options: "5", "10", "15", "20", "25", "30", "35", "40", "45"
- **priceTo** (string, optional): Maximum ticket price. Options: "5", "10", "15", "20", "25", "30", "35", "40", "45"
- **dateFrom** (string, optional): Start date in the format `YYYY-MM-DD`
- **dateUntil** (string, optional): End date in the format `YYYY-MM-DD`

Example input:

```json
{
  "query": "Roma",
  "type": "city",
  "priceFrom": "10",
  "priceTo": "40",
  "dateFrom": "2024-07-01",
  "dateUntil": "2024-12-31",
  "maxItems": 20,
  "proxyConfiguration": { "useApifyProxy": true }
}
```

## Output 📤

The output is an array of event objects with the following structure:

```json
{
  "url": "https://dice.fm/event/92qbo9-eri-con-me-alice-canta-battiato-con-i-solisti-aquilani-13th-jul-teatro-romano-ostia-antica-rome-tickets",
  "name": "Eri con me - Alice canta Battiato con I SOLISTI AQUILANI",
  "priceFrom": null,
  "price": 3450,
  "currency": "EUR",
  "description": "**Ostia Antica Festival** Info: biglietteria@bassculture.it",
  "date_unix": 1752433200,
  "datetime": "Sun 13 Jul, 9:00 pm CEST",
  "tags": "gig",
  "location": "Via dei Romagnoli, 717 - 00119 - Ostia (RM)",
  "city": "Roma",
  "country": "Italia",
  "countryCode": "IT",
  "place": "Europe/Rome",
  "doorsOpenDate": "2025-07-13T21:00:00+02:00",
  "doorsOpenText": "Doors open 9:00 pm CEST",
  "doorsCloseDate": null,
  "image": "https://dice-media.imgix.net/attachments/2025-04-02/33363272-e59d-4abe-b8cd-72fc125a7dc0.jpg?rect=0%2C270%2C2160%2C2160"
}
```

## Why Use Dice.fm Event Scraper?

- ⚡️ **Fast & Efficient** — Automatically and reliably scrape Dice.fm event data in a structured format.
- 🤙 **Easy to Use** — No coding required, just provide your search parameters.
- ☑️ **Well-Maintained** — Maintained by the Lexis Solutions team, always up-to-date and ready to use.

## FAQ 💬

- **What is Dice.fm?**
  Dice.fm is a global ticketing and event discovery platform, making it easy for users to find and buy tickets for concerts, festivals, and other live events.

- **What types of events can be scraped?**
  All public events available on Dice.fm, including concerts, festivals, and other music shows.

- **What if Dice.fm changes its website structure?**
  The Lexis Solutions team will update the scraper if there are major changes affecting its functionality.

## Similar Scrapers

- [Bandsintown Scraper](https://apify.com/lexis-solutions/bandsintown-scraper)
- [Eventbrite Scraper](https://apify.com/lexis-solutions/eventbrite-scraper)

---

👀 **Need help or want a custom scraper?**

Lexis Solutions is an [official Apify Partner](https://apify.com/partners/find). Contact us for custom data extraction solutions or projects:

- [Email](mailto:scraping@lexis.solutions)
- [LinkedIn](https://www.linkedin.com/company/lexis-solutions)
