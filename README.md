[Almosafer Estatedetails Spider](https://apify.com/getdataforme/almosafer-estatedetails-spider?fpr=data)

## Description

Apify actor that scrapes comprehensive estate and activity details from Almosafer, extracting names, descriptions, locations, pricing, and availability....

---

# Almosafer Estatedetails Spider

The Almosafer Estatedetails Spider is a powerful Apify Actor designed to scrape detailed information about estates and activities from the Almosafer platform. It efficiently extracts comprehensive data such as activity names, descriptions, locations, pricing, and availability, enabling users to gather valuable insights for various applications. This tool ensures high-quality, structured data output, making it ideal for businesses and researchers needing accurate and up-to-date information.

## Features

- **Comprehensive Data Extraction**: Scrapes detailed estate and activity information including names, descriptions, addresses, coordinates, and pricing packages.
- **Multi-URL Support**: Handles multiple start URLs in a single run, allowing batch processing for efficiency.
- **Structured JSON Output**: Delivers clean, machine-readable data with consistent formatting for easy integration into databases or analysis tools.
- **Reliability and Speed**: Built with robust error handling to manage website changes and ensure fast, dependable scraping.
- **Geospatial Data**: Includes latitude and longitude for precise location mapping and analysis.
- **Package Details**: Extracts in-depth pricing, availability, and package specifics for thorough market insights.
- **Apify Integration**: Seamlessly runs on the Apify platform with monitoring and export options.

## Input Parameters

| Parameter | Type | Required | Description | Example |
| --- | --- | --- | --- | --- |
| StartUrls | array | Yes | An array of URLs to start scraping from. Each URL must be a valid HTTP/HTTPS link pointing to an Almosafer estate or activity details page. | ["[https://global.almosafer.com/en/activity/details/1006/airport-transfer-from-jeddah-airport-to-makkah-or-vice-versa](https://global.almosafer.com/en/activity/details/1006/airport-transfer-from-jeddah-airport-to-makkah-or-vice-versa)"] |

## Example Usage

To run the Actor, provide the input parameters in JSON format. Here's an example:

```
{
  "StartUrls": [
    "https://global.almosafer.com/en/activity/details/1006/airport-transfer-from-jeddah-airport-to-makkah-or-vice-versa"
  ]
}
```

The Actor will process the URLs and output structured data like this:

```
[
  {
    "activity_name": "Airport Transfer from Jeddah Airport to Makkah or Vice Versa",
    "description": "Experience complete comfort with private car transfer service from King Abdulaziz International Airport to Makkah or vice versa! Forget about delays and traffic jams because your private driver will be waiting for you at the scheduled time to take you directly in a modern, air-conditioned GMC or Ford Taurus, ensuring total comfort and privacy until you reach your destination easily and on time.",
    "address": "Makkah, Saudi Arabia",
    "city": "Makkah",
    "country": "Saudi Arabia",
    "latitude": 21.416892,
    "longitude": 39.899048,
    "available_date": "2026-02-28 00:00:00",
    "is_active": true,
    "packages": [
      {
        "package_id": 1901,
        "package_name": "Pickup from Airport - Standard Ride",
        "supplier_package_id": 2491,
        "min_pax": 0,
        "max_pax": 9999,
        "cancellation_type": 3,
        "voucher_usage": 1,
        "ticket_type": 2,
        "is_active": true,
        "price": 75.3019,
        "currency": "USD",
        "sku_id": 3295
      },
      {
        "package_id": 1902,
        "package_name": "Drop-off to Airport – Standard Ride",
        "supplier_package_id": 2492,
        "min_pax": 0,
        "max_pax": 9999,
        "cancellation_type": 3,
        "voucher_usage": 1,
        "ticket_type": 2,
        "is_active": true,
        "price": 75.3019,
        "currency": "USD",
        "sku_id": 3297
      },
      {
        "package_id": 1903,
        "package_name": "Pickup from Airport – Premium Ride",
        "supplier_package_id": 2493,
        "min_pax": 0,
        "max_pax": 9999,
        "cancellation_type": 3,
        "voucher_usage": 1,
        "ticket_type": 2,
        "is_active": true,
        "price": 117.4755,
        "currency": "USD",
        "sku_id": 3299
      },
      {
        "package_id": 1904,
        "package_name": "Drop-off to Airport – Premium Ride",
        "supplier_package_id": 2494,
        "min_pax": 0,
        "max_pax": 9999,
        "cancellation_type": 3,
        "voucher_usage": 1,
        "ticket_type": 2,
        "is_active": true,
        "price": 117.4755,
        "currency": "USD",
        "sku_id": 3301
      }
    ],
    "actor_id": "n237nN3u7LR7FYYmU",
    "run_id": "edFQ8f9fZHPVlvc8h"
  }
]
```

## Use Cases

- **Market Research and Analysis**: Gather data on estate and activity offerings to analyze trends, pricing, and demand in the travel and real estate sectors.
- **Competitive Intelligence**: Monitor competitors' listings on Almosafer to compare features, prices, and availability.
- **Price Monitoring**: Track pricing packages and availability dates for dynamic pricing strategies or alerts.
- **Content Aggregation**: Collect detailed descriptions and locations for building comprehensive databases or travel guides.
- **Academic Research**: Study geographical distributions and activity details for studies in tourism, economics, or urban planning.
- **Business Automation**: Automate data extraction for integration into CRM systems, dashboards, or e-commerce platforms.

## Installation and Usage

1. Search for "Almosafer Estatedetails Spider" in the Apify Store
2. Click "Try for free" or "Run"
3. Configure input parameters
4. Click "Start" to begin extraction
5. Monitor progress in the log
6. Export results in your preferred format (JSON, CSV, Excel)

## Output Format

The output is a JSON array of objects, each representing a scraped estate or activity. Key fields include `activity_name` (string), `description` (string), `address`, `city`, `country` (strings), `latitude` and `longitude` (numbers), `available_date` (string in ISO format), `is_active` (boolean), and `packages` (array of objects with details like `package_id`, `package_name`, `price`, `currency`, etc.). Additional metadata like `actor_id` and `run_id` are included for tracking.

## Support

For custom/simplified outputs or bug reports, please contact:

- Email: [support@getdataforme.com](mailto:support@getdataforme.com)
- Subject line: "custom support"
- Contact form: [https://getdataforme.com/contact/](https://getdataforme.com/contact/)

We're here to help you get the most out of this Actor!

---