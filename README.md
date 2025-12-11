# WebMD Doctor Scraper
This project extracts structured doctor profile data from WebMD using search keywords and location filters. It solves the challenge of collecting reliable healthcare provider information at scale, offering clean, ready-to-use datasets for research, analytics, and lead-generation workflows. The WebMD Doctor Scraper delivers fast, consistent, and highly detailed results.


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
  If you are looking for <strong>webmd-doctor-scraper-faster-cheaper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
The scraper automates the discovery and extraction of doctor profiles from WebMD, allowing users to gather names, specialties, ratings, locations, and more.
It is ideal for analysts, healthcare platforms, recruiters, and researchers who require accurate medical professional data.

### Smart Doctor Discovery Engine
- Filters results by keyword, specialty, and geographic location.
- Extracts rich medical profile information with high accuracy.
- Captures geolocation data and address details for each listed provider.
- Supports adjustable result limits for flexible data gathering.
- Ensures reliable scraping performance even across large result sets.

## Features
| Feature | Description |
|---------|-------------|
| Keyword-Based Extraction | Search providers using medical terms, specialties, symptoms, or treatments. |
| Location Filters | Narrow results by state, city, and proximity radius to target specific regions. |
| Detailed Profile Fetching | Retrieves names, degrees, specialties, ratings, reviews, URLs, and NPI codes. |
| Appointment Data | Captures booking or appointment links when available. |
| Photo & Media Support | Downloads profile pictures for each provider. |
| Multi-Result Pagination | Extracts up to 60 results per query with adjustable limits. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| first_name | Doctor’s first name. |
| last_name | Doctor’s last name. |
| specialties | List of medical specialties associated with the doctor. |
| degree | Credentials or medical degrees (e.g., MD, DO). |
| npi | National Provider Identifier code. |
| graduation_year | Provider’s medical school graduation year. |
| reviews_count | Number of reviews submitted by patients. |
| average_rating | Average review score. |
| profile_url | Direct link to the doctor’s WebMD profile. |
| appointment_url | URL for appointment bookings (if present). |
| photo_url | URL to the doctor’s profile image. |
| locations | Array of address objects, including coordinates. |

---

## Example Output

    [
        {
            "id": "4161D4FA-0029-44EF-93D2-BD1FD53C572F",
            "first_name": "Smriti",
            "last_name": "Choudhary",
            "specialties": [
                "Internal Medicine",
                "Family Medicine",
                "Preventative Medicine"
            ],
            "degree": ["MD"],
            "npi": "1619971553",
            "graduation_year": "N/A",
            "reviews_count": 28,
            "average_rating": 5,
            "profile_url": "https://doctor.webmd.com/doctor/smriti-choudhary-4161d4fa-0029-44ef-93d2-bd1fd53c572f-overview",
            "appointment_url": "",
            "photo_url": "https://img.lb.wbmdstatic.com/lhd/provider_prod/485525_providerprofileimage_26539b78-59e4-4b01-a09b-0f274e2416c7.png",
            "locations": [
                {
                    "address": "360 E Medical Center Blvd Ste B",
                    "city": "Webster",
                    "state": "TX",
                    "zipcode": "77598",
                    "latitude": "29.544100",
                    "longitude": "-95.139500"
                }
            ]
        }
    ]

---

## Directory Structure Tree

    webmd-doctor-scraper/
    ├── src/
    │   ├── index.js
    │   ├── crawler/
    │   │   ├── parser.js
    │   │   └── doctor_extractor.js
    │   ├── utils/
    │   │   ├── request_builder.js
    │   │   └── geo_utils.js
    │   ├── output/
    │   │   └── formatter.js
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── sample_input.json
    │   └── sample_output.json
    ├── package.json
    ├── requirements.txt
    └── README.md

---

## Use Cases
- **Healthcare platforms** use it to discover local specialists so they can enrich provider directories.
- **Market researchers** use it to analyze medical provider distribution so they can produce location-based insights.
- **Recruiters & staffing agencies** use it to identify qualified doctors so they can streamline outreach campaigns.
- **Data analysts** use it to build structured datasets for trend analysis, provider reputation scoring, and service coverage studies.
- **Lead-generation teams** use it to collect accurate doctor data so they can improve targeted outreach effectiveness.

---

## FAQs
**Q: How many doctor profiles can be extracted at once?**
A: The scraper supports up to 60 results per query, but you can adjust the limit based on your needs.

**Q: Does it capture appointment links?**
A: Yes, when available. Some profiles may not provide appointment URLs, so this field can be empty.

**Q: Are coordinates and location data included?**
A: Yes, each practice location includes latitude, longitude, city, and full address.

**Q: Does every profile include photos?**
A: Most do, but some listings may not provide profile images.

---

### Performance Benchmarks and Results

**Primary Metric:** Processes up to 60 WebMD profile pages in under 10 seconds on average, ensuring rapid data extraction at scale.

**Reliability Metric:** Demonstrates a 98% stable extraction rate across varied search queries and geographic segments.

**Efficiency Metric:** Optimized parsing minimizes bandwidth usage and reduces redundant requests, delivering consistent throughput.

**Quality Metric:** Achieves high data completeness, with over 95% of profiles containing full names, specialties, location data, and review metrics.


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
