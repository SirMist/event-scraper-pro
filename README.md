[Event Scraper Pro](https://apify.com/webdatalabs/event-scraper-pro?fpr=data)

# Event Scraper Pro - Multi-Platform Event Aggregator

**Professional Apify Actor that aggregates upcoming events from Eventbrite, Meetup, and Lu.ma with attendee counts, organizer info, and unified data model.**

[![Apify](https://img.shields.io/badge/Apify-Actor-green)](https://apify.com/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.3.3-blue)](https://www.typescriptlang.org/)
[![Pay-per-Event](https://img.shields.io/badge/Pricing-Pay%20per%20Event-orange)](https://apify.com/pricing)

## Features

- 🎯 **Multi-Platform Aggregation**: Scrapes events from Eventbrite, Meetup, and Lu.ma in one unified Actor
- 📊 **RSVP Counts**: Captures publicly available RSVP numbers from Meetup and Lu.ma events
- 🏢 **Organizer Intelligence**: Extracts organizer profiles, follower counts, and contact information for lead generation
- 🔄 **Smart Deduplication**: Fuzzy matching across platforms to eliminate duplicate events
- 🏷️ **Industry Classification**: Map events to custom industry categories for targeted filtering
- 📅 **ICS Calendar Export**: Generate .ics calendar files for easy import to Google Calendar, Outlook, etc.
- 🔗 **n8n Webhook Integration**: Push results to n8n workflows for automated prospecting
- 💾 **State Persistence**: Tracks seen events across runs to avoid duplicates
- 💰 **Pay-per-Event Pricing**: Only pay for events ingested, not compute time

## Use Cases

- **Event Discovery**: Find relevant events in your target cities and industries
- **Lead Generation**: Identify high-engagement event organizers with follower counts
- **Market Research**: Analyze event trends, topics, and attendance patterns
- **Community Outreach**: Build targeted lists for partnership and sponsorship opportunities
- **Competitive Intelligence**: Track competitor events and audience sizes

## Data Sources

| Platform | RSVP Data | Organizer Data | Data Quality |
| --- | --- | --- | --- |
| **Meetup** | ✅ RSVP counts (always public) | Group members, profile URL | Excellent |
| **Lu.ma** | ✅ Guest counts (usually public) | Host profile, event history | Excellent |
| **Eventbrite** | ❌ Not available | Organizer followers, profile | Good |

## Input Configuration

### Basic Example

```
{
  "keywords": ["tech", "startup"],
  "country": "US",
  "cities": ["San Francisco"],
  "platforms": ["eventbrite", "meetup", "luma"],
  "dateFrom": "2026-01-01",
  "dateTo": "2026-03-01",
  "includeOnline": true,
  "minAttendees": 20,
  "generateICS": true,
  "webhookUrl": "https://n8n.yourdomain.com/webhook/events"
}
```

**Note on `minAttendees`**: This filter uses `rsvpCount` as the metric. Only Meetup and Lu.ma provide RSVP counts, so Eventbrite events will be included regardless of this setting.

### Advanced Example with Industry Mapping

```
{
  "keywords": ["devops", "kubernetes", "docker"],
  "country": "US",
  "cities": ["San Francisco", "New York"],
  "platforms": ["meetup", "luma"],
  "dateFrom": "2026-01-01",
  "dateTo": "2026-04-01",
  "includeOnline": false,
  "minAttendees": 50,
  "includeFree": true,
  "includePaid": true,
  "maxItemsPerPlatform": 1000,
  "generateICS": true,
  "webhookUrl": "https://n8n.yourdomain.com/webhook/tech-events"
}
```

## Input Parameters

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `keywords` | array | ✅ Yes | - | Search keywords (e.g., tech, startup, AI) |
| `country` | string | No | "DE" | Country code (DE, US, GB, FR, NL, AT, CH, ES, IT, PL, CA, AU) |
| `cities` | array | ✅ Yes | - | Cities to search (e.g., Berlin, Munich, Hamburg) |
| `platforms` | array | No | ["meetup", "luma", "eventbrite"] | Platforms to scrape |
| `dateFrom` | string | No | today | Start date (ISO format: YYYY-MM-DD) |
| `dateTo` | string | No | +1 month | End date (ISO format: YYYY-MM-DD) |
| `includeOnline` | boolean | No | true | Include online/virtual events in results |
| `minAttendees` | number | No | 0 | Minimum RSVP count (0 = all, only applies to Meetup/Lu.ma) |
| `includeFree` | boolean | No | true | Include free events in results |
| `includePaid` | boolean | No | true | Include paid/ticketed events |
| `maxItemsPerPlatform` | number | No | 1000 | Max events per platform (controls cost/duration) |
| `useApifyProxy` | boolean | No | true | Enable Apify proxy for scraping |
| `generateICS` | boolean | No | true | Generate .ics calendar file |
| `webhookUrl` | string | No | - | POST results to this webhook (n8n integration) |

## Output Schema

Each event record includes:

```
{
  "id": "01HQZX9K3P2VQWE8RTGBNM4567",
  "canonicalKey": "abc123def456",
  "platform": "meetup",
  "event": {
    "title": "AI & Machine Learning Meetup",
    "descriptionHtml": "...",
    "topics": ["ai", "machine-learning", "deep-learning"],
    "category": "AI",
    "startsAt": "2025-11-15T18:00:00.000Z",
    "endsAt": "2025-11-15T21:00:00.000Z",
    "timezone": "Europe/Berlin",
    "isOnline": false,
    "recurrence": null
  },
  "venueName": "Tech Hub Berlin",
  "address": "Hauptstraße 123",
  "city": "Berlin",
  "country": "DE",
  "latitude": 52.5200,
  "longitude": 13.4050,
  "currency": "EUR",
  "priceMin": 0,
  "priceMax": 0,
  "ticketStatus": "free",
  "rsvpCount": 85,
  "capacity": 100,
  "organizerName": "Berlin AI Community",
  "organizerUrl": "https://www.meetup.com/berlin-ai",
  "organizerFollowers": 3500,
  "coverImageUrl": "https://...",
  "eventUrl": "https://www.meetup.com/...",
  "ticketUrl": null,
  "discoveredAt": "2025-10-02T12:00:00.000Z"
}
```

**Location Fields Explained:**

- `city`: City name, or `"Online"` for virtual events
- `country`: ISO country code (e.g., `"DE"`, `"US"`, `"GB"`), or `null` for online events
- `latitude`/`longitude`: Geographic coordinates (null for online events or when unavailable)

This structure makes it easy to filter events by location while clearly distinguishing online vs. physical events.

## Output Formats

1. **Dataset**: Normalized JSON records in Apify dataset
2. **ICS Calendar**: Saved to Key-Value Store as `calendar.ics`
3. **Webhook**: POST to your n8n workflow with stats and first 100 events

## Deduplication Strategy

Events are deduplicated using multi-factor fuzzy matching:

1. **Canonical Key**: Hash of (normalized title + start time UTC + normalized city)
2. **Fuzzy Title Matching**: Jaro-Winkler similarity ≥ 82% (configurable)
3. **Time Window**: Events within 90 minutes of each other (configurable)
4. **Geo Distance**: Events within 800 meters (configurable)

## RSVP Count Availability

| Platform | Availability | Field Used |
| --- | --- | --- |
| Meetup | ✅ Always public | `rsvpCount` |
| Lu.ma | ✅ Usually public | `rsvpCount` (guest_count) |
| Eventbrite | ❌ Not available | `rsvpCount` (always null) |

**Note**: For Eventbrite events, consider using `organizerFollowers` as an alternative audience signal when available.

## n8n Integration

### Webhook Payload Structure

```
{
  "runId": "abc123",
  "datasetId": "xyz789",
  "stats": {
    "total": 150,
    "byPlatform": {
      "meetup": 80,
      "luma": 45,
      "eventbrite": 25
    },
    "avgAttendees": 65,
    "dedupedCount": 12
  },
  "events": [ /* first 100 events */ ]
}
```

### Example n8n Workflow

```
1. [Webhook] POST /webhook/apify-events
2. [HTTP Request] GET Apify dataset (all events)
3. [Function] Filter by industry categories
4. [Function] Map to prospect list (company, url, city, audience)
5. [Deduplicate] By company+city hash
6. [Branch A] → Google Sheets / Airtable
7. [Branch B] → CRM API / Email campaign
8. [Slack] Notification with run stats
```

## Pricing

This actor uses pay-per-event pricing - you only pay for events successfully ingested.

See current pricing in the Apify Console when starting a run.

## Platform-Specific Notes

### Meetup

- **Data Source**: `__NEXT_DATA__` JSON in page HTML
- **RSVP Counts**: Always publicly visible (`yes_rsvp_count`)
- **Best For**: Community events, tech meetups, networking
- **Proxy**: Datacenter proxy works fine

### Lu.ma

- **Data Source**: API endpoint `/discover/get-events`
- **Guest Counts**: Usually publicly visible (`guest_count`)
- **Best For**: Creator events, workshops, online events
- **Proxy**: Datacenter proxy works fine

### Eventbrite

- **Data Source**: `__SERVER_DATA__` JSON in page HTML
- **URL Format**: `/d/{country}--{city}/{keyword}/` for keyword-based discovery
- **Search Strategy**: Creates separate URLs for each keyword (e.g., `/medtech/`, `/technology/`)
- **Attendee Counts**: Rarely visible on public pages
- **Organizer Followers**: Often visible (use as audience signal)
- **Best For**: Professional conferences, large events, ticketed events
- **Proxy**: Datacenter proxy works fine
- **Note**: Eventbrite's keyword-based URLs are case-insensitive and normalize spaces to hyphens

## Development & Testing

### Local Testing

```
# Install dependencies
npm install

# Build TypeScript
npm run build

# Test with pay-per-event simulation
npm run test:ppe

# Regular dev run
npm run dev
```

### Pay-Per-Event Testing

```
ACTOR_TEST_PAY_PER_EVENT=true \
ACTOR_USE_CHARGING_LOG_DATASET=true \
npm run dev
```

Check the `charging-log` dataset to see all billing events triggered.

## Limitations

- **LinkedIn Events**: Not included (requires residential proxy + complex anti-bot handling)
- **Eventbrite Attendee Counts**: Rarely public on event pages
- **Lu.ma Time Horizon**: Lu.ma city pages only display events ~30 days in advance. Date ranges beyond 1 month may return fewer results as future events haven't been published yet.
- **Rate Limits**: Respects platform rate limits with automatic backoff
- **Geo Accuracy**: Depends on platform-provided coordinates
- **Historical Events**: Only finds future events (past events not scraped)

## Error Handling

The Actor implements robust error handling:

- **3 retries** with exponential backoff per request
- **Platform-level circuit breakers** (fail-fast if >10% error rate)
- **Graceful degradation** (continues with other platforms if one fails)
- **Error logging** with sample HTML snapshots for debugging

## Performance

**Typical run times** (with default concurrency):

- 2 cities, 2 keywords, 60 days, 3 platforms: **5-10 minutes**
- 5 cities, 3 keywords, 60 days, 3 platforms: **10-15 minutes**
- 10 cities, 5 keywords, 90 days, 3 platforms: **20-30 minutes**

**Memory usage**: < 200 MB
**Concurrency**: 10 concurrent requests (configurable)

## Roadmap

- **V1.1**: Geocoding normalization (Google Maps API for missing coordinates)
- **V1.2**: ML-based classification (fastText/TF-Lite for smarter categorization)
- **V1.3**: Language filtering & i18n date parsing
- **V2.0**: City geo-radius search (Haversine distance queries)

## ❓ FAQ

### Can I use this with n8n, Zapier, or Make?

Yes! Enable the `webhookUrl` parameter to push results directly to automation platforms. The output is flat JSON perfect for integration with n8n, Zapier, Make, Google Sheets, and Airtable.

### Which platforms provide RSVP/attendee counts?

Meetup and Lu.ma provide public RSVP counts. Eventbrite rarely shows attendee counts on public pages, but does show organizer follower counts as an audience signal.

### How does deduplication work across platforms?

The scraper uses fuzzy matching on event titles (82% similarity), time windows (90 minutes), and geo-distance (800 meters) to eliminate duplicates when the same event appears on multiple platforms.

### Can I generate calendar files (.ics) for discovered events?

Yes! Set `generateICS: true` to create an .ics calendar file saved to Key-Value Store. Import it to Google Calendar, Outlook, or Apple Calendar.

### How do I filter events by minimum attendance?

Use the `minAttendees` parameter. Note: This only applies to Meetup and Lu.ma events (which have RSVP data). Eventbrite events are included regardless of this setting.

### Can I map events to custom industry categories?

Yes! Use the `industryMapping` parameter to define keyword-to-category mappings. Example: `"DevOps": ["kubernetes", "docker", "ci/cd"]`

### How do I filter online vs in-person events?

Use the `includeOnline` toggle:

- `"includeOnline": true` (default) - Include both online and in-person events
- `"includeOnline": false` - Only in-person events (excludes online events)

### What's the difference between free and paid events?

Use `includeFree` and `includePaid` parameters to filter. Free events have `ticketStatus: "free"`, while paid events have `priceMin`/`priceMax` values.

### How accurate are event locations (latitude/longitude)?

Accuracy depends on platform-provided coordinates. Most events have accurate geo-data, but some may be missing or approximate. Online events have `city: "Online"` and `null` coordinates.

### Can I schedule recurring runs to monitor new events?

Yes! Use Apify's scheduler for daily/weekly runs. Combine with state persistence to track new events and avoid duplicate processing.

---

## 🔗 Explore More of Our Actors

### 🔍 SEO & Marketing

| Actor | Description |
| --- | --- |
| [Ahrefs Scraper Pro](https://apify.com/webdatalabs/ahrefs-scraper-pro) | Extract SEO metrics and backlink data from Ahrefs |
| [Semrush Scraper](https://apify.com/webdatalabs/semrush-scraper) | Scrape Semrush for keyword research and competitor analysis |

### 💬 Social Media & Community

| Actor | Description |
| --- | --- |
| [Reddit Scraper Pro](https://apify.com/webdatalabs/reddit-scraper-pro) | Monitor subreddits and track keywords with sentiment analysis |
| [Discord Scraper Pro](https://apify.com/webdatalabs/discord-scraper-pro) | Extract Discord messages and chat history for community insights |
| [YouTube Comments Harvester](https://apify.com/webdatalabs/youtube-comments-harvester) | Comprehensive YouTube comments scraper with channel-wide enumeration |
| [YouTube Contact Scraper](https://apify.com/webdatalabs/youtube-contact-scraper) | Extract YouTube channel contact information for outreach |
| [YouTube Shorts Scraper](https://apify.com/webdatalabs/youtube-shorts-scraper) | Scrape YouTube Shorts for viral content research |

---

## 🏷️ SEO Keywords

Event scraper, Eventbrite scraper, Meetup scraper, Luma scraper, event aggregator, event data extraction, scrape event listings, event discovery tool, event marketing intelligence, competitor event tracking, event lead generation, conference scraper, tech event finder, networking event scraper, how to scrape events, n8n event integration, Zapier event scraper, Make event automation, event calendar export, RSVP data scraper, event organizer data, meetup group scraper

## Support & Issues

- **Email**: via Apify
- **GitHub Issues**: [Report bugs or feature requests](https://github.com/webdatalabs/apify-actors)

## License

MIT License - see LICENSE file for details

---

**Built with ❤️ by WebDataLabs** | [Apify Store](https://apify.com/webdatalabs) | [Documentation](https://docs.apify.com)

---

## 📬 Custom Solutions & Enterprise

Need a custom data feed, modified output format, or enterprise integration?

**Contact:** [Furkanc58@gmail.com](mailto:Furkanc58@gmail.com)

I offer:

- Daily/weekly data feeds (Snowflake, S3, BigQuery, Google Sheets)
- Custom scrapers for platforms not yet covered
- White-label solutions for agencies
- Priority support and SLAs

*Response within 24-48 hours.*

## Legal Disclaimer

This actor is a general-purpose tool for analyzing publicly accessible web data. The user bears sole responsibility for ensuring their specific use complies with:

- Applicable laws (GDPR/DSGVO, copyright law)
- The target website's Terms of Service
- Apify's Terms of Service

The provider (webdatalabs) expressly disclaims liability for any unauthorized or unlawful use. By using this actor, the user agrees to indemnify the provider against any third-party claims arising from their use of the data.

---

*This tool is not affiliated with Eventbrite/Meetup/Lu.ma. All trademarks belong to their respective owners.*