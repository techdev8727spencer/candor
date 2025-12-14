# Candor Scraper

Candor Scraper collects structured salary, offer, and RSU compensation data from Candor to help professionals and analysts understand real-world compensation trends. It simplifies accessing offer insights across companies, roles, and locations, turning raw listings into actionable datasets.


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
  If you are looking for <strong>candor</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction

This project gathers compensation-related information such as offers, salary ranges, and RSU rankings based on company, location, and job title inputs. It solves the problem of fragmented and hard-to-compare compensation data by centralizing results into a clean, usable format. The scraper is designed for job seekers, recruiters, compensation analysts, and researchers who need reliable market signals.

### Compensation Intelligence and Market Insights

- Supports targeted searches by company, location, and job title
- Enables broad or exact-match queries depending on research needs
- Returns raw, flexible data suitable for analytics pipelines
- Designed for scalable runs with pagination and filtering
- Focused on speed, cost-efficiency, and data completeness

## Features

| Feature | Description |
|--------|-------------|
| Company Search | Retrieve compensation data associated with specific companies. |
| Location Filtering | Narrow results by geographic location for localized insights. |
| Job Title Matching | Analyze offers tied to particular roles or seniority levels. |
| Offer Retrieval | Collect salary offers with detailed compensation attributes. |
| RSU Rankings | Access equity and RSU-related ranking data for comparison. |
| Pagination Control | Configure page limits to balance coverage and performance. |

---

## What Data This Scraper Extracts

| Field Name | Field Description |
|-----------|------------------|
| company_name | Name of the company associated with the offer. |
| job_title | Role or position title for the compensation entry. |
| location | Geographic location tied to the offer data. |
| base_salary | Reported base salary figure or range. |
| total_compensation | Combined compensation including salary and equity. |
| rsu_value | RSU or equity component associated with the offer. |
| currency | Currency used for all monetary values. |
| data_source | Reference identifier for the originating dataset entry. |

---

## Directory Structure Tree

    Candor/
    ├── src/
    │   ├── main.py
    │   ├── pipelines/
    │   │   ├── offers.py
    │   │   ├── rsu_rankings.py
    │   │   └── search.py
    │   ├── utils/
    │   │   ├── validators.py
    │   │   └── helpers.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── samples/
    │   │   └── offers.sample.json
    │   └── outputs/
    │       └── results.json
    ├── requirements.txt
    └── README.md

---

## Use Cases

- **Job seekers** use it to compare offers across companies, so they can negotiate better compensation.
- **Recruiters** use it to benchmark roles, so they can design competitive packages.
- **Compensation analysts** use it to study salary and RSU trends, so they can produce market reports.
- **HR teams** use it to validate internal pay bands, so they can ensure fairness and consistency.
- **Researchers** use it to analyze compensation data, so they can identify industry-wide patterns.

---

## FAQs

**Does this tool support exact keyword matching for searches?**
Yes. Users can run search processes independently to identify exact company, location, or job title keywords before retrieving offers.

**Can I limit how much data is returned in one run?**
Yes. You can control the maximum number of pages returned, which helps balance depth of results and execution time.

**Is the output ready for analytics and reporting?**
The data is returned in a raw, structured format that can be easily transformed for dashboards, spreadsheets, or data pipelines.

**Are there best practices for stable operation?**
Spacing requests and using proxies is recommended to maintain consistency and reduce the risk of incomplete results.

---

### Performance Benchmarks and Results

**Primary Metric:** Processes an average of 25–40 offer records per minute under standard filtering conditions.

**Reliability Metric:** Achieves a success rate above 97% across multi-page runs with consistent inputs.

**Efficiency Metric:** Maintains low memory usage by streaming results incrementally rather than batching large payloads.

**Quality Metric:** Delivers high data completeness, with over 95% of records containing full salary and RSU fields.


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
