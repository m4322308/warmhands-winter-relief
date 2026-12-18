# WarmHands: Community-Driven Winter Relief Coordination Platform

WarmHands is a lightweight, bilingual web platform designed to connect everyday citizens with local NGO volunteers during harsh winter weather. When someone spots individuals sleeping outdoors without warm clothing or blankets, they can submit a geo-tagged alert in seconds, allowing nearby relief teams to prioritize and respond quickly.

---

## Core Capabilities

- **Instant Citizen Reporting:** Simple submission form capturing exact landmarks, headcount, and specific winter essentials (blankets, warm clothing, hot meals, or night shelter).
- **Browser GPS & Direct Map Routing:** Uses the HTML5 Geolocation API to record exact latitude/longitude coordinates and generates direct navigation links for field volunteers.
- **Urgency-Based Triage Queue:** Automatically elevates alerts involving children, elderly individuals, or medical distress to the top of the NGO dashboard.
- **English & Hindi Interface Toggle:** Built-in client-side localization (`EN` / `हिंदी`) so both volunteers and local residents can navigate the platform comfortably.
- **Real-Time Impact Metrics & Filtering:** Live counters for total alerts, pending requests, fulfilled cases, and individuals assisted, paired with instant keyword and status filtering.

---

## Cloud & Technical Architecture

| Layer | Technology Used | Purpose |
| :--- | :--- | :--- |
| **Frontend UI** | Semantic HTML5, Custom CSS3, Vanilla ES6+ JavaScript | Zero-dependency, fast-loading responsive interface |
| **Web Hosting** | AWS Amplify | Automated CI/CD deployment directly from GitHub |
| **Serverless API** | AWS Lambda + Amazon API Gateway | Stateless REST endpoints (`GET`, `POST`, `PATCH`) for relief alerts |
| **Primary Database** | Amazon DynamoDB | Low-latency NoSQL storage for relief tickets and status updates |
| **Media Storage** | Amazon S3 | Scalable object storage for location verification photos |

---

## End-to-End Workflow

1. **Alert Creation:** A citizen submits a relief request with landmark details or live GPS coordinates.
2. **Cloud Persistence:** The frontend sends the payload through API Gateway to an AWS Lambda function, which validates and writes the record into DynamoDB.
3. **Volunteer Dispatch:** NGO coordinators view prioritized alerts on the dashboard, open the pinned location on Google Maps, and update the ticket status once aid is delivered.

---

## Repository Structure

```text
warmhands-winter-relief/
├── index.html      # Complete responsive frontend application & bilingual logic
├── README.md       # Project overview and AWS architecture documentation
└── LICENSE         # MIT License

