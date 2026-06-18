[Feefo Reviews Scraper](https://apify.com/njoylab/feefo-reviews-scraper?fpr=data)

This Apify actor scrapes customer reviews data from feefo.com for specified company pages.

## Input Parameters

The input parameters are defined as a JSON object with the following fields:

| Parameter | Type | Required | Description | Default | Options |
| --- | --- | --- | --- | --- | --- |
| url | string | Yes | Full URL of the company page (e.g., [https://www.feefo.com/en-GB/reviews/emperor-divers](https://www.feefo.com/en-GB/reviews/emperor-divers)) | - | - |
| date | string | No | Filter reviews by time period | "ALL" | "ALL", "WEEK", "MONTH", "SIX_MONTHS", "YEAR" |
| score | string | No | Filter reviews by rating score | "" (All) | "", "5", "4", "3", "2", "1" |
| type | string | No | Filter reviews by feedback type | "BOTH" | "SERVICE", "PRODUCT", "BOTH" |
| page | integer | No | Starting page number for scraping | 1 | - |
| pages | integer | No | Maximum number of review pages to scrape | 10 | - |

## Example Input

```
{
    "url": "https://www.feefo.com/en-GB/reviews/emperor-divers",
    "date": "MONTH",
    "score": "5",
    "type": "SERVICE",
    "page": 1,
    "pages": 5
}
```

```
## Output Structure

The actor outputs structured review data from Feefo in the following format:

```typescript
interface ScraperOutput {
    reviews: Review[];
    review_pages: number[];
    domain: string;
    rating: AggregateRating;
    name: string;
    description: string;
    website: string;
    url: string;
    ID: string;
    image: string;
    phone: string;
    country: string;
    address: string;
    city: string;
    zipCode: string;
    region: string;
}

interface Review {
    id: string;
    author: {
        "@type": "Person";
        name: string;
    };
    url: string;
    comment: string;
    reviewRating: {
        "@type": "Rating";
        ratingValue: number;
    };
    inLanguage: string;
    datePublished: string; // ISO 8601 format, extracted from MongoDB ObjectId
}

interface AggregateRating {
    "@type": "AggregateRating";
    bestRating: number;
    reviewCount: number;
    ratingValue: number;
    worstRating: number;
}
```

### Example Response

```
{
    "reviews": [
        {
            "id": "123a456be7c8f9d012345678",
            "author": {
                "@type": "Person",
                "name": "Trusted Customer"
            },
            "url": "https://www.feefo.com/reviews/example-company/123a456be7c8f9d012345678/customer-review-great-experience",
            "comment": "The staff was very professional and attentive. The facilities were excellent and the overall experience was very enjoyable. Would definitely recommend their services.",
            "reviewRating": {
                "@type": "Rating",
                "ratingValue": 5
            },
            "inLanguage": "en-GB",
            "datePublished": "2025-12-14T00:02:02.000Z"
        }
    ],
    "review_pages": [1, 2, 3],
    "domain": "example-company",
    "rating": {
        "@type": "AggregateRating",
        "bestRating": 5,
        "reviewCount": 1234,
        "ratingValue": 4.8,
        "worstRating": 1
    },
    "name": "Example Company",
    "description": "Professional services with experienced staff. We offer various packages and solutions tailored to customer needs.",
    "website": "https://www.example-company.com",
    "url": "https://www.feefo.com/reviews/example-company",
    "ID": "example-company",
    "image": "https://www.feefo.com/api/merchant-image/example-company-logo.jpg",
    "phone": "0123 456 7890",
    "country": "United Kingdom",
    "address": "123 Business Street, Suite 456",
    "city": "London",
    "zipCode": "SW1A 1AA",
    "region": "Greater London"
}
```

## Usage

1. **Configure input**: Set the required company URL and optional filters (date range, score, page limit)
2. **Run the actor**: Execute the Apify actor with your input configuration
3. **Process results**: Access the structured review data from Apify's storage

## Disclaimer

This actor is designed for legitimate data collection from Feefo's public review directory. Please ensure your usage complies with feefo.com's terms of service and robots.txt policies.