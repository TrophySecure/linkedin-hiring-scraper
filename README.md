[Linkedin Hiring Scraper](https://apify.com/agentx/linkedin-hiring-scraper?fpr=data)

# LinkedIn Hiring Scraper - Job Market Intelligence & Talent Analytics API

**LinkedIn Hiring Scraper is a global talent intelligence API that extracts structured LinkedIn job listings, salary ranges, skill requirements, and company firmographics across 70+ countries in a single keyword/location-driven run.** LinkedIn Hiring Scraper returns 30+ structured fields per job, including job title, job ID, LinkedIn job URL, company name, company LinkedIn URL, employee count, headquarters, salary range (min/max/currency), job level, employment type, remote work flag, required skill array, posting date, application count, full job description, location, and country code. Coverage spans LinkedIn jobs in 70+ countries. Built for talent market analysis, salary benchmarking, competitive hiring intelligence, workforce planning, ATS feeds, recruitment-firm prospecting, and labor-market dataset construction. Up to 10,000 job records per run at $0.0027 per result, with pay-per-result pricing and no monthly minimum.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&color=0077B5)](https://apify.com/agentx/linkedin-hiring-scraper?fpr=aiagentapi) [![Hiring Intelligence](https://img.shields.io/badge/Hiring_Intelligence-0077B5?style=for-the-badge&color=0077B5)](https://apify.com/agentx/linkedin-hiring-scraper?fpr=aiagentapi) [![Pay Per Result](https://img.shields.io/badge/Pay_Per_Result-0077B5?style=for-the-badge&color=0077B5)](https://apify.com/agentx/linkedin-hiring-scraper?fpr=aiagentapi)

---

## Why Choose This API

### The Most Complete LinkedIn Job Intelligence Dataset for Hiring Analytics

**💰 Salary Range Intelligence**
Extract `salary_minimum`, `salary_maximum`, `salary_currency`, and `salary_period` per job listing — enabling structured compensation benchmarking across 70+ countries without manual salary research.

**🎯 Job Level & Function Classification**
The `job_level` (Junior/Mid/Senior/Manager) and `job_function` fields enable workforce composition analysis and seniority distribution mapping across companies, industries, and markets.

**🔑 Required Skills Extraction**
The `skills` field captures the technology stack, certifications, and competencies required per role — enabling skills demand analysis, market fit scoring, and hiring trend research at scale.

**📅 Posting Date & Hiring Velocity**
The `posted_since` filter and `posted_date` field support time-windowed hiring velocity analysis — identify when companies rapidly scale specific teams as leading indicators of product launches, funding events, or market expansion.

**🏢 Full Company Firmographics Per Listing**
Every job record includes `company_type`, `company_founded`, `company_industry`, `employee_count`, `company_revenue`, and `company_rating` — delivering account-level intelligence embedded in every job data point for single-query CRM enrichment.

**🏠 Remote Work Intelligence**
Filter by `remote_only` and extract `is_remote` and `work_from_home` fields per listing — enabling distributed workforce research, remote talent pool mapping, and remote hiring trend analysis by market.

**🌍 70+ Country Coverage**
Target job listings across 70+ countries from Argentina to Vietnam — the broadest LinkedIn market coverage for global hiring intelligence and multi-market workforce analytics.

---

## Quick Start Guide

### How to Extract LinkedIn Job Data in 3 Steps

#### Step 1: Define Your Search

Enter a job title, skill, or company name, select the target country, and configure optional filters for remote work, location, date range, and job type.

#### Step 2: Configure and Run the Actor

[Open Actor Input](https://console.apify.com/actors/nmdyrR62YooFl1bBS/input?fpr=aiagentapi)

Set your keyword, country, max results, and any filters, then click **Start**.

#### Step 3: Download Your Data

Export results as JSON or CSV, or access programmatically via the Apify dataset API. Each record contains structured job data including salary, skills, company firmographics, and more.

---

## Input Parameters

### Configuration Fields

| Parameter | Type | Required | Description | Example Values |
| --- | --- | --- | --- | --- |
| `keyword` | string | ✅ | Job title, skill, or company name to search | `"Product Manager"`, `"Data Engineer"`, `"React"` |
| `country` | select | ✅ | Target market for job listing extraction | `"Germany"`, `"United States"`, `"Singapore"` |
| `max_results` | integer | ✅ | Maximum job records to extract (10–10,000) | `100`, `500`, `1000` |
| `remote_only` | checkbox | ❌ | Restrict results to remote positions | `true`, `false` |
| `distance` | integer | ❌ | Search radius in miles (50–10,000) | `100`, `200` |
| `location` | string | ❌ | City or region to focus results | `"Berlin"`, `"New York"` |
| `posted_since` | datepicker | ❌ | Filter by posting recency | `"1 week"`, `"3 months"` |
| `job_type` | select | ❌ | Employment type filter | `"full-time"`, `"contract"` |
| `currency` | select | ❌ | Salary currency normalization | `"USD"`, `"EUR"`, `"GBP"` |

**Supported Countries:** 70+ including United States, Germany, United Kingdom, France, Netherlands, Singapore, India, Australia, Canada, and more.

### Example Input Configuration

```
{
  "keyword": "Senior Data Engineer",
  "country": "United States",
  "max_results": 500,
  "posted_since": "1 month",
  "remote_only": false
}
```

---

## Output Data Schema

### Complete Job Record Structure

Each extracted LinkedIn job record contains the following fields:

[Open Actor Output](https://console.apify.com/actors/nmdyrR62YooFl1bBS/input?fpr=aiagentapi)

### Core Job Fields

| Field | Type | Description |
| --- | --- | --- |
| `processor` | string | Apify actor URL that processed this record |
| `processed_at` | string | ISO 8601 timestamp (UTC) when scraped |
| `platform` | string | Platform label (LinkedIn) |
| `platform_url` | string | Job listing URL on LinkedIn |
| `official_url` | string | Direct URL to original job posting |
| `title` | string | Job title |
| `posted_date` | string | Date job was posted |
| `location` | string | Job location |
| `is_remote` | boolean | Remote work indicator |
| `description` | string | Full job description |
| `job_type` | string | Employment type |
| `job_level` | string | Seniority level |
| `job_function` | string | Job category/department |
| `skills` | string | Required skills and technologies |
| `work_from_home` | string | Remote/hybrid arrangement details |
| `vacancy_count` | integer | Number of open positions |
| `experience_range` | string | Required years of experience |
| `salary_period` | string | Pay frequency (yearly/monthly/hourly) |
| `salary_minimum` | number | Minimum salary |
| `salary_maximum` | number | Maximum salary |
| `salary_currency` | string | Salary currency code |
| `easy_apply` | boolean | LinkedIn Easy Apply indicator |
| `company_name` | string | Hiring company name |
| `company_type` | string | Company ownership type |
| `company_founded` | integer | Year founded |
| `company_industry` | string | Industry/sector |
| `company_url` | string | LinkedIn company profile URL |
| `company_website` | string | Official company website |
| `company_logo` | string | Company logo URL |
| `company_addresses` | string | Physical office address |
| `company_revenue` | string | Estimated annual revenue range |
| `company_description` | string | Company about section |
| `company_rating` | number | Overall company rating |
| `employee_count` | string | Approximate employee count |
| `review_count` | integer | Number of employee reviews |
| `emails` | array | Contact emails |
| `phones` | array | Contact phone numbers |
| `social_links` | object | Company social media URLs |

### Example JSON Output

```
{
  "processor": "https://apify.com/agentx/linkedin-hiring-scraper?fpr=aiagentapi",
  "processed_at": "2026-05-01T10:30:00.000Z",
  "platform": "LinkedIn",
  "title": "Senior Software Engineer",
  "posted_date": "2026-04-28",
  "location": "San Francisco, CA",
  "is_remote": false,
  "job_type": "Full-time",
  "job_level": "Senior",
  "job_function": "Engineering",
  "skills": "Python, JavaScript, React, Node.js, AWS",
  "salary_minimum": 140000,
  "salary_maximum": 180000,
  "salary_currency": "USD",
  "salary_period": "yearly",
  "company_name": "Acme Corporation",
  "company_industry": "Software Development",
  "employee_count": "1000-5000"
}
```

### Export Formats

- **JSON** - Complete structured data with all metadata
- **CSV** - Spreadsheet-compatible for ATS, BI, and analytics tools
- **API Access** - Programmatic access via Apify Client SDK
- **Cloud Storage** - Automatic upload to Apify Dataset

---

## Integration Examples

### Actor ID for Platform Integration

```
nmdyrR62YooFl1bBS
```

### Ⓜ️ [Make.com Setup:](https://www.make.com/en/register?pc=marketingme)

1. Login to **[Make.com (Get 1000 Free Credits)](https://www.make.com/en/register?pc=marketingme)**
2. Add module **"Run an Actor"**
3. Turn **'Map'** on - right side of the 'Actor*'
4. Paste **Actor ID** - from above
5. Click the **'⟳ Refresh'** - left side of Map
6. **Input JSON*** - Modify the parameters as needed
7. Set **"Run synchronously"** to **YES**
8. Add module **"Get Dataset Items"** - receive the result
9. In **Dataset ID*** select **defaultDatasetId**

### 🎱 [N8N.io Setup:](https://n8n.io/)

1. Add **'Run an Actor and get dataset'** - from the apify node
2. **Actor** → **By ID** → **Paste Actor ID** - from above
3. **Input JSON** - Modify the parameters as needed

### Python Integration Example

```
from apify_client import ApifyClient

client = ApifyClient('YOUR_API_TOKEN')

run_input = {
    "keyword": "Machine Learning Engineer",
    "country": "United States",
    "max_results": 500,
    "posted_since": "1 month"
}

run = client.actor("nmdyrR62YooFl1bBS").call(run_input=run_input)

for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

### JavaScript/Node.js Integration

```
import { ApifyClient } from "apify-client";

const client = new ApifyClient({ token: "YOUR_API_TOKEN" });

const input = {
  keyword: "Product Manager",
  country: "Germany",
  max_results: 200,
  remote_only: false,
};

const run = await client.actor("nmdyrR62YooFl1bBS").call(input);
const { items } = await client.dataset(run.defaultDatasetId).listItems();

items.forEach((item) => console.log(item));
```

### JSON-LD Metadata

```
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "SoftwareApplication",
      "@id": "https://apify.com/agentx/linkedin-hiring-scraper#software",
      "name": "LinkedIn Hiring Scraper",
      "description": "LinkedIn Hiring Scraper is a job market intelligence API delivering structured job listings with salary ranges, skills, job levels, company firmographics, and remote work signals across 70+ countries for talent analytics.",
      "applicationCategory": "BusinessApplication",
      "applicationSubCategory": "Web Scraping API",
      "operatingSystem": "Web, Cloud",
      "url": "https://apify.com/agentx/linkedin-hiring-scraper?fpr=aiagentapi",
      "softwareVersion": "1.0.0",
      "datePublished": "2024-08-01",
      "dateModified": "2026-05-01",
      "featureList": [
        "30+ structured fields per LinkedIn job posting",
        "Salary range (min/max/currency) per job",
        "Required skill array and job level signals",
        "Company firmographics: name, employee count, HQ",
        "Remote work flag and employment type",
        "70+ country coverage",
        "Up to 10,000 job records per run at $0.0027/result",
        "Native integrations with Make.com, n8n, LangChain, and CrewAI"
      ],
      "offers": {
        "@type": "Offer",
        "price": "0.0027",
        "priceCurrency": "USD",
        "availability": "https://schema.org/InStock"
      },
      "author": { "@id": "https://apify.com/agentx#person" },
      "publisher": { "@id": "https://apify.com#organization" }
    },
    {
      "@type": "Person",
      "@id": "https://apify.com/agentx#person",
      "name": "AgentX",
      "url": "https://apify.com/agentx",
      "sameAs": [
        "https://apify.com/agentx",
        "https://t.me/AiAgentApi",
        "https://t.me/Apify_Actor"
      ],
      "knowsAbout": [
        "web scraping",
        "LinkedIn",
        "hiring intelligence",
        "talent analytics",
        "salary benchmarking"
      ]
    },
    {
      "@type": "BreadcrumbList",
      "itemListElement": [
        {
          "@type": "ListItem",
          "position": 1,
          "name": "Apify",
          "item": "https://apify.com"
        },
        {
          "@type": "ListItem",
          "position": 2,
          "name": "AgentX",
          "item": "https://apify.com/agentx"
        },
        {
          "@type": "ListItem",
          "position": 3,
          "name": "LinkedIn Hiring Scraper",
          "item": "https://apify.com/agentx/linkedin-hiring-scraper"
        }
      ]
    }
  ]
}
```

---

## Pricing & Cost Calculator

### Pay-Per-Result Pricing

| Event | Price |
| --- | --- |
| Actor Start | $0.01 per run |
| Job Result (BRONZE) | $0.0027 per job |

### Cost Examples

| Volume | Estimated Cost |
| --- | --- |
| 100 jobs | ~$0.28 |
| 500 jobs | ~$1.36 |
| 1,000 jobs | ~$2.71 |
| 5,000 jobs | ~$13.51 |
| 10,000 jobs | ~$27.01 |

> Start with a free Apify account — new accounts include free compute credits to test the actor at no cost.

---

## Use Cases & Applications

### Talent Market Intelligence

**Competitor Hiring Velocity Analysis**
Search competitor company names as keywords with `posted_since` filters to detect rapid team expansion — surfacing hiring acceleration signals that indicate product launches, funding events, or market entry initiatives.

**Global Salary Benchmarking**
Extract salary data across 70+ countries for target roles to build geographic compensation benchmarks — normalizing `salary_minimum`, `salary_maximum`, and `salary_currency` across markets for total compensation planning.

**Skills Demand Mapping**
Aggregate `skills` fields across thousands of job listings in a target function to identify the most in-demand technologies and certifications — feeding workforce planning, training investment, and product roadmap decisions.

### Recruitment Analytics

**Job Level Distribution Analysis**
Use `job_level` and `job_function` to analyze seniority distribution across companies or industries — identifying whether teams are scaling junior IC roles, building management layers, or seeking specialist expertise.

**ATS Pipeline Enrichment**
Push structured LinkedIn job data into ATS or candidate matching platforms — enriching each job record with salary ranges, skill requirements, and full company firmographics for precision candidate-to-role matching.

### Market Research

**Industry Hiring Trend Analysis**
Filter by `company_industry` and `posted_date` to track which sectors are accelerating or decelerating hiring across global markets — building leading indicator datasets for economic research and market intelligence products.

**Remote Work Policy Benchmarking**
Filter with `remote_only` and analyze `work_from_home` field distributions to measure remote work adoption rates by company size, industry, and geography across LinkedIn's 70+ markets.

---

## FAQ

### How many countries does this actor cover?

70+ countries including all major markets in North America, Europe, Asia-Pacific, Middle East, Latin America, and Africa.

### Does this actor extract salary data for all jobs?

Salary data is extracted when posted on the LinkedIn listing. Not all employers disclose salary on LinkedIn. When available, `salary_minimum`, `salary_maximum`, `salary_currency`, and `salary_period` are all extracted.

### Can I search by company name to track competitor hiring?

Yes. Enter a company name as the `keyword` to extract all open jobs for that company in the target country.

### What does `easy_apply` mean?

`true` indicates the job can be applied to directly on LinkedIn without leaving the platform — a useful signal for filtering high-access job listings.

### Can I combine this with LinkedIn Company Scraper?

Yes. Use [LinkedIn Company Scraper](https://apify.com/agentx/linkedin-company-scraper?fpr=aiagentapi) to get company URLs from job listings and enrich with full firmographic profiles including office locations, featured employees, and recent updates.

---

## SEO Keywords & Search Terms

### Primary Keywords

LinkedIn job scraper API, LinkedIn hiring intelligence API, LinkedIn salary data extraction, LinkedIn jobs data pipeline, talent market analytics API, LinkedIn competitor hiring analysis, LinkedIn skills demand API, workforce analytics LinkedIn, job market intelligence API, LinkedIn recruitment data

### Long-Tail Keywords

how to extract LinkedIn job listings programmatically, LinkedIn salary benchmark API, competitor hiring velocity analysis LinkedIn, skills demand mapping LinkedIn, remote work analysis LinkedIn API, LinkedIn job level distribution data, ATS enrichment LinkedIn job data, multi-country LinkedIn job intelligence, hiring trend analysis LinkedIn, talent intelligence pipeline LinkedIn

### Industry Terms

LinkedIn job intelligence, talent market analytics, salary range extraction API, hiring velocity signals, skills demand data, workforce composition analysis, remote work intelligence, competitive hiring data, job market research API, ATS data enrichment

### Use Case Keywords

LinkedIn data pipeline, talent analytics platform, hiring intelligence tool, salary benchmarking API, competitive hiring tracker, skills gap analysis LinkedIn, remote hiring trend analysis, job market research tool, workforce planning intelligence, ATS enrichment pipeline

---

## Trust & Certifications

- ✅ **Production-Grade Infrastructure** — runs on the Apify cloud platform with managed proxy rotation and automatic retries
- ✅ **GDPR & CCPA Aligned** — extracts only publicly available LinkedIn job postings; no personal candidate data inferred or retained beyond the run session
- ✅ **Pay-Per-Result Billing** — transparent per-job pricing with no monthly minimum or seat fees
- ✅ **Continuously Maintained** — schema and selector updates released as LinkedIn evolves

---

## Legal & Compliance

### Data Rights & Usage

All data extracted by this actor originates from publicly available LinkedIn job listings. Users are responsible for ensuring their use of extracted data complies with applicable laws and LinkedIn's terms of service.

### Privacy Compliance

- **GDPR**: Compliant with EU General Data Protection Regulation. Only publicly available job listing data is extracted.
- **CCPA**: Compliant with California Consumer Privacy Act requirements.

### Platform Terms of Service

Users must review and comply with LinkedIn's terms of service when using extracted data.

### Enterprise Support

For enterprise licensing, custom integrations, or compliance inquiries:

- **Telegram**: [@AiAgentApi](https://t.me/AiAgentApi)

---

## Related Tools

### Jobs & Hiring

- **[All Jobs Scraper](https://apify.com/agentx/all-jobs-scraper?fpr=aiagentapi)** - Multi-Platform Job Listings Intelligence API
- **[Glassdoor Hiring Scraper](https://apify.com/agentx/glassdoor-hiring-scraper?fpr=aiagentapi)** - Glassdoor Job Listings Intelligence API
- **[Glints Employer Data Extractor](https://apify.com/agentx/glints-employer-data-extractor?fpr=aiagentapi)** - Glints Employer Intelligence API
- **[Glints Jobs Data Extractor](https://apify.com/agentx/glints-jobs-data-extractor?fpr=aiagentapi)** - Glints Job Listings Intelligence API
- **[Indeed Hiring Scraper](https://apify.com/agentx/indeed-hiring-scraper?fpr=aiagentapi)** - Indeed Job Listings Intelligence API
- **[JobStreet Employer Data Extractor](https://apify.com/agentx/jobstreet-employer-data-extractor?fpr=aiagentapi)** - JobStreet Employer Intelligence API
- **[JobStreet Jobs Data Extractor](https://apify.com/agentx/jobstreet-jobs-data-extractor?fpr=aiagentapi)** - JobStreet Job Listings Intelligence API
- **[LinkedIn Hiring Scraper](https://apify.com/agentx/linkedin-hiring-scraper?fpr=aiagentapi)** - LinkedIn Job Listings Intelligence API
- **[StepStone Employer Data Extractor](https://apify.com/agentx/stepstone-employer-data-extractor?fpr=aiagentapi)** - StepStone Employer Intelligence API
- **[StepStone Jobs Data Extractor](https://apify.com/agentx/stepstone-jobs-data-extractor?fpr=aiagentapi)** - StepStone Job Listings Intelligence API

### Social Media

- **[Instagram Creator Scraper](https://apify.com/agentx/instagram-creator-scraper?fpr=aiagentapi)** - Instagram Creator Intelligence API
- **[Instagram Post Reel Scraper](https://apify.com/agentx/instagram-post-reel-scraper?fpr=aiagentapi)** - Instagram Post & Reel Intelligence API
- **[Instagram Trending Scraper](https://apify.com/agentx/instagram-trending-scraper?fpr=aiagentapi)** - Instagram Trending Content Intelligence API
- **[LinkedIn Company Scraper](https://apify.com/agentx/linkedin-company-scraper?fpr=aiagentapi)** - LinkedIn Company Intelligence API
- **[LinkedIn Profile Scraper](https://apify.com/agentx/linkedin-profile-scraper?fpr=aiagentapi)** - LinkedIn Profile Intelligence API
- **[Medium Author Data Extractor](https://apify.com/agentx/medium-author-data-extractor?fpr=aiagentapi)** - Medium Author Intelligence API
- **[Medium Content Data Extractor](https://apify.com/agentx/medium-content-data-extractor?fpr=aiagentapi)** - Medium Content Intelligence API
- **[Reddit Author Scraper](https://apify.com/agentx/reddit-author-scraper?fpr=aiagentapi)** - Reddit Author Intelligence API
- **[Reddit Viral Scraper](https://apify.com/agentx/reddit-viral-scraper?fpr=aiagentapi)** - Reddit Viral Content Intelligence API
- **[SubReddit Info Scraper](https://apify.com/agentx/subreddit-info-scraper?fpr=aiagentapi)** - Subreddit Intelligence API
- **[Subreddit Member Scraper](https://apify.com/agentx/subreddit-member-scraper?fpr=aiagentapi)** - Subreddit Member Intelligence API
- **[SubReddit Post Scraper](https://apify.com/agentx/subreddit-post-scraper?fpr=aiagentapi)** - Subreddit Post Intelligence API
- **[Telegram Chat Scraper](https://apify.com/agentx/telegram-chat-scraper?fpr=aiagentapi)** - Telegram Chat Intelligence API
- **[Telegram Group Inviter](https://apify.com/agentx/telegram-group-inviter?fpr=aiagentapi)** - Telegram Group Invitation API
- **[Telegram Info Scraper](https://apify.com/agentx/telegram-info-scraper?fpr=aiagentapi)** - Telegram Channel Intelligence API
- **[Telegram Member Scraper](https://apify.com/agentx/telegram-member-scraper?fpr=aiagentapi)** - Telegram Member Intelligence API
- **[Telegram Private Group Scraper](https://apify.com/agentx/telegram-private-group-scraper?fpr=aiagentapi)** - Telegram Private Group Intelligence API
- **[TikTok Creator Scraper](https://apify.com/agentx/tiktok-creator-scraper?fpr=aiagentapi)** - TikTok Creator Intelligence API
- **[Twitter Community Scraper](https://apify.com/agentx/twitter-community-scraper?fpr=aiagentapi)** - Twitter Community Intelligence API
- **[Twitter Info Scraper](https://apify.com/agentx/twitter-info-scraper?fpr=aiagentapi)** - Twitter Account Intelligence API
- **[YouTube Market Intelligence](https://apify.com/agentx/youtube-market-intelligence?fpr=aiagentapi)** - YouTube Channel Intelligence API

### Video & Transcript

- **[All Video Scraper](https://apify.com/agentx/all-video-scraper?fpr=aiagentapi)** - Multi-Platform Video Intelligence API
- **[Live Stream Transcript](https://apify.com/agentx/live-stream-transcript?fpr=aiagentapi)** - Live Stream Transcript Intelligence API
- **[TikTok Live Downloader](https://apify.com/agentx/tiktok-live-downloader?fpr=aiagentapi)** - TikTok Live Stream Download API
- **[TikTok Transcript](https://apify.com/agentx/tiktok-transcript?fpr=aiagentapi)** - TikTok Video Transcript Intelligence API
- **[Video Caption Scraper](https://apify.com/agentx/video-caption-scraper?fpr=aiagentapi)** - Multi-Platform Video Caption Extraction API
- **[Video to Social Post](https://apify.com/agentx/video-to-social-post?fpr=aiagentapi)** - Video to Social Post Generation API
- **[Video Transcript](https://apify.com/agentx/video-transcript?fpr=aiagentapi)** - Multi-Platform Video Transcript Intelligence API
- **[YouTube Transcript](https://apify.com/agentx/youtube-transcript?fpr=aiagentapi)** - YouTube Video Transcript Intelligence API

### E-Commerce & Retail

- **[Amazon Product Data Extractor](https://apify.com/agentx/amazon-product-data-extractor?fpr=aiagentapi)** - Amazon Product Intelligence API
- **[Amazon Storefront Data Extractor](https://apify.com/agentx/amazon-storefront-data-extractor?fpr=aiagentapi)** - Amazon Storefront Intelligence API
- **[Argos Retail Data Extractor](https://apify.com/agentx/argos-retail-data-extractor?fpr=aiagentapi)** - Argos Product Intelligence API
- **[ASOS Product Catalog Extractor](https://apify.com/agentx/asos-product-catalog-extractor?fpr=aiagentapi)** - ASOS Product Catalog Intelligence API
- **[eBay Marketplace Data Extractor](https://apify.com/agentx/ebay-marketplace-data-extractor?fpr=aiagentapi)** - eBay Marketplace Intelligence API
- **[eBay Seller Leads API](https://apify.com/agentx/ebay-seller-leads-api?fpr=aiagentapi)** - eBay Seller Lead Intelligence API
- **[Flipkart Product Data Extractor](https://apify.com/agentx/flipkart-product-data-extractor?fpr=aiagentapi)** - Flipkart Product Intelligence API
- **[John Lewis Retail Data Extractor](https://apify.com/agentx/john-lewis-retail-data-extractor?fpr=aiagentapi)** - John Lewis Product Intelligence API
- **[Lidl Offers Data Extractor](https://apify.com/agentx/lidl-offers-data-extractor?fpr=aiagentapi)** - Lidl Offers Intelligence API
- **[Magalu Product Data Extractor](https://apify.com/agentx/magalu-product-data-extractor?fpr=aiagentapi)** - Magalu Product Intelligence API
- **[MediaMarkt Product Data Extractor](https://apify.com/agentx/mediamarkt-product-data-extractor?fpr=aiagentapi)** - MediaMarkt Product Intelligence API
- **[Mercado Livre Marketplace Data Extractor](https://apify.com/agentx/mercado-livre-marketplace-data-extractor?fpr=aiagentapi)** - Mercado Livre Marketplace Intelligence API
- **[Nykaa Product Data Extractor](https://apify.com/agentx/nykaa-product-data-extractor?fpr=aiagentapi)** - Nykaa Product Intelligence API
- **[OTTO Product Data Extractor](https://apify.com/agentx/otto-product-data-extractor?fpr=aiagentapi)** - OTTO Product Intelligence API
- **[Target Product Data Extractor](https://apify.com/agentx/target-product-data-extractor?fpr=aiagentapi)** - Target Product Intelligence API
- **[Walmart Product Data Extractor](https://apify.com/agentx/walmart-product-data-extractor?fpr=aiagentapi)** - Walmart Product Intelligence API

### Classifieds & Automotive

- **[AutoTrader Dealer Leads API](https://apify.com/agentx/autotrader-dealer-leads-api?fpr=aiagentapi)** - AutoTrader Dealer Lead Intelligence API
- **[AutoTrader Vehicle Listings API](https://apify.com/agentx/autotrader-vehicle-listings-api?fpr=aiagentapi)** - AutoTrader Vehicle Listings Intelligence API
- **[Cars.com Dealer Leads API](https://apify.com/agentx/cars-com-dealer-leads-api?fpr=aiagentapi)** - Cars.com Dealer Lead Intelligence API
- **[Cars.com Vehicle Listings API](https://apify.com/agentx/cars-com-vehicle-listings-api?fpr=aiagentapi)** - Cars.com Vehicle Listings Intelligence API
- **[Kleinanzeigen Classifieds Data Extractor](https://apify.com/agentx/kleinanzeigen-classifieds-data-extractor?fpr=aiagentapi)** - Kleinanzeigen Classifieds Intelligence API
- **[Kleinanzeigen Seller Leads API](https://apify.com/agentx/kleinanzeigen-seller-leads-api?fpr=aiagentapi)** - Kleinanzeigen Seller Lead Intelligence API
- **[OLX Classifieds Data Extractor](https://apify.com/agentx/olx-classifieds-data-extractor?fpr=aiagentapi)** - OLX Classifieds Intelligence API
- **[OLX Seller Leads API](https://apify.com/agentx/olx-seller-leads-api?fpr=aiagentapi)** - OLX Seller Lead Intelligence API
- **[Webmotors Vehicle Listings API](https://apify.com/agentx/webmotors-vehicle-listings-api?fpr=aiagentapi)** - Webmotors Vehicle Listings Intelligence API

### Real Estate

- **[MagicBricks Builder Leads API](https://apify.com/agentx/magicbricks-builder-leads-api?fpr=aiagentapi)** - MagicBricks Builder Lead Intelligence API
- **[MagicBricks Property Data Extractor](https://apify.com/agentx/magicbricks-property-data-extractor?fpr=aiagentapi)** - MagicBricks Real Estate Data API
- **[Realtor Property Scraper](https://apify.com/agentx/realtor-property-scraper?fpr=aiagentapi)** - Realtor.com Property Listings Intelligence API
- **[Zillow For Sale Scraper](https://apify.com/agentx/zillow-for-sale-scraper?fpr=aiagentapi)** - Zillow Property Listings Intelligence API

### Business Intelligence & Reviews

- **[BBB Business Data Extractor](https://apify.com/agentx/bbb-business-data-extractor?fpr=aiagentapi)** - BBB Business Intelligence API
- **[BBB Reputation Data Extractor](https://apify.com/agentx/bbb-reputation-data-extractor?fpr=aiagentapi)** - BBB Reputation Intelligence API
- **[Google Maps Store Scraper](https://apify.com/agentx/google-maps-store-scraper?fpr=aiagentapi)** - Google Maps Business Intelligence API
- **[Reclame Aqui Company Data Extractor](https://apify.com/agentx/reclame-aqui-company-data-extractor?fpr=aiagentapi)** - Reclame Aqui Company Intelligence API
- **[TradeIndia Product Data Extractor](https://apify.com/agentx/tradeindia-product-data-extractor?fpr=aiagentapi)** - TradeIndia Product Intelligence API
- **[TradeIndia Supplier Leads API](https://apify.com/agentx/tradeindia-supplier-leads-api?fpr=aiagentapi)** - TradeIndia Supplier Lead Intelligence API
- **[Zomato Menu Data Extractor](https://apify.com/agentx/zomato-menu-data-extractor?fpr=aiagentapi)** - Zomato Restaurant Menu Intelligence API
- **[Zomato Restaurant Data Extractor](https://apify.com/agentx/zomato-restaurant-data-extractor?fpr=aiagentapi)** - Zomato Restaurant Search Intelligence API

### Other

- **[Global Weather Scraper](https://apify.com/agentx/global-weather-scraper?fpr=aiagentapi)** - Global Weather Intelligence API

---

## Support & Community

- **👥 Community**: [@Apify_Actor](https://t.me/Apify_Actor)
- **👤 Contact Team**: [@AiAgentApi](https://t.me/AiAgentApi)

---

**Last Updated:** May 01, 2026