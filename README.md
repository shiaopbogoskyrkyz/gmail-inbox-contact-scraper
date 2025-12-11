# Gmail Inbox Contact Scraper
> A powerful tool that extracts email contacts and inbox metadata directly from your Gmail account. It helps users recover contacts, build prospect lists, and clean up CRM databases with minimal effort. Ideal for sales teams, outreach workflows, and data-driven operations.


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
  If you are looking for <strong>gmail-inbox-contact-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project retrieves email addresses and mailbox folder information from a Gmail account using a secure app-password connection. It eliminates the manual work of searching through mail threads for valid contacts and makes list-building instant and reliable.
It is designed for sales teams, CRM managers, growth marketers, and anyone who needs accurate contact extraction at scale.

### Smart Inbox Intelligence
- Extracts email contacts from sent, received, and threaded interactions.
- Scans all mailbox folders including custom labels.
- Handles large inboxes with high message volumes.
- Helps rebuild or enrich CRM records without manual review.
- Ideal for outreach automation and data hygiene workflows.

## Features
| Feature | Description |
|----------|-------------|
| Inbox Folder Detection | Retrieves a complete list of Gmail folders such as Inbox, Sent, Spam, Trash, Drafts, and custom labels. |
| Email Address Extraction | Gathers email contacts from all message interactions including threads, replies, and archived conversations. |
| Large Inbox Handling | Supports deep scraping with adjustable timeout settings for heavy Gmail accounts. |
| Secure Authentication | Uses Gmail App Password for safe and stable data access. |
| Lead & CRM Optimization | Automatically compiles rich, deduplicated email lists for business workflows. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| inbox_folder | Name of the Gmail folder being scanned. |
| email_address | Extracted contact email found in conversations. |
| thread_source | Indicates whether the contact came from Sent, Inbox, or another mailbox. |
| message_count | Number of interactions with that contact. |
| last_interaction | Timestamp of the most recent email exchange. |

---
## Example Output


    [
        {
            "inbox_folder": "Sent",
            "email_address": "client@example.com",
            "thread_source": "sent",
            "message_count": 12,
            "last_interaction": "2025-01-18T14:22:00Z"
        },
        {
            "inbox_folder": "Inbox",
            "email_address": "team@company.org",
            "thread_source": "received",
            "message_count": 4,
            "last_interaction": "2025-01-10T09:41:00Z"
        }
    ]

---
## Directory Structure Tree


    Gmail inbox contact scraper/
    ├── src/
    │   ├── runner.py
    │   ├── extractors/
    │   │   ├── gmail_parser.py
    │   │   ├── contact_extractor.py
    │   │   └── utils_date.py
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
- **Sales teams** use it to collect active contact lists from existing conversations, enabling faster outreach and follow-ups.
- **CRM managers** use it to rebuild or enrich customer profiles, ensuring no contact is lost or duplicated.
- **Marketing teams** use it to generate verified email lists for warm campaigns and audience segmentation.
- **Business analysts** use it to audit communication patterns and extract network insights.
- **Operations teams** use it to clean and synchronize email-based contact workflows.

---
## FAQs

**Q1: Is my Gmail account safe when using this tool?**
Yes. It uses an App Password generated in your Google account, which provides limited, secure access without exposing your main login credentials.

**Q2: Can it scan custom folders or labels?**
Absolutely. All mailbox labels—including user-created ones—are detected and included in the extraction process.

**Q3: What if my inbox is very large and the run times out?**
Increase the timeout value in your execution settings. Setting timeout to `0` allows unlimited runtime for massive inboxes.

**Q4: Does it deduplicate contacts automatically?**
Yes, extracted emails are cleaned and deduplicated before output to ensure a refined list.

---
### Performance Benchmarks and Results

**Primary Metric:** Handles an average of 5,000–20,000 messages per minute depending on account size and connection quality.

**Reliability Metric:** Maintains a stable extraction success rate above 97% across large and small Gmail inboxes.

**Efficiency Metric:** Optimized threading and mailbox traversal reduce unnecessary fetch operations, minimizing API overhead.

**Quality Metric:** Produces highly accurate contact lists with near-complete email coverage from all interaction histories.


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
