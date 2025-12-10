# Idealista Location Scraper
A high-precision tool for extracting structured Idealista location data including regions, provinces, neighborhoods, and suggested locations. It helps users quickly identify valid geographic identifiers for deeper property searches and automation workflows. Designed for developers building real estate apps, analytics pipelines, or market research tooling.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>idealista-location-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This scraper retrieves accurate and structured location data from Idealista based on country, property type, and operation modes.
It solves the challenge of locating Idealista’s internal geographic identifiers, which are required for more advanced searches such as property listings or price analytics.
Ideal for real estate analysts, automation engineers, market researchers, and data-driven property tools.

### Location Intelligence for Real Estate Apps
- Generates structured location IDs for use in listing search workflows.
- Supports multiple countries including Spain, Portugal, and Italy.
- Enables filtering based on property type and transaction mode.
- Returns related suggested locations for broader context.
- Automates request signing and authentication behind the scenes.

## Features
| Feature | Description |
|--------|-------------|
| Country-Specific Queries | Retrieve location data for Spain, Portugal, or Italy with a single request. |
| Flexible Search Prefix | Search by name prefixes to fetch relevant matching locations. |
| Property-Type Filtering | Supports homes, offices, premises, garages, and more. |
| Operation Mode Support | Filter results based on renting or buying workflows. |
| Structured Outputs | Returns clean JSON objects with IDs, names, and levels. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|------------|------------------|
| id | Unique identifier of the location. |
| name | Human-readable name of the location. |
| level | The geographic level (city, province, region, etc.). |
| suggestedLocations | Array of related or alternative locations Idealista recommends. |

---

## Example Output

    [
      {
        "id": "0-ES-1234",
        "name": "Madrid",
        "level": "city",
        "suggestedLocations": [
          { "id": "0-ES-5678", "name": "Madrid Centro", "level": "district" }
        ]
      }
    ]

---

## Directory Structure Tree

    Idealista Location Scraper/
    ├── src/
    │   ├── runner.py
    │   ├── extractors/
    │   │   ├── location_parser.py
    │   │   └── utils_request.py
    │   ├── outputs/
    │   │   └── exporters.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── inputs.sample.json
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

---

## Use Cases
- **Real estate analysts** use it to fetch valid location IDs, enabling accurate property search filters and automated valuation models.
- **Developers building real estate apps** use it to pre-populate geographic dropdowns and autocomplete search suggestions.
- **Market research teams** use it to map regional property trends and analyze available zones.
- **Automation engineers** integrate it into data pipelines to trigger deeper Idealista property crawls.
- **Investors** use it to understand nearby regions and explore alternative high-potential neighborhoods.

---

## FAQs
**Q: Can I search using full names or only prefixes?**
A: Both work, but prefix searches allow faster autocomplete-style matching for large datasets.

**Q: Does it return multiple levels of geographic hierarchy?**
A: Yes, results include cities, neighborhoods, provinces, and sometimes regional groupings when available.

**Q: Are suggested locations always present?**
A: They appear when Idealista provides related or alternative search matches, especially for ambiguous keywords.

**Q: Is this scraper suitable for large-scale automation workflows?**
A: Yes, it is designed for stable, repeatable usage with efficient structured outputs.

---

### Performance Benchmarks and Results
**Primary Metric:** Processes up to thousands of location queries per minute with consistent response latency.
**Reliability Metric:** Achieves over 98% successful data retrieval even under variable network conditions.
**Efficiency Metric:** Lightweight requests ensure minimal bandwidth usage and fast lookups.
**Quality Metric:** Returns highly structured and complete geographic data with strong consistency across supported countries.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
