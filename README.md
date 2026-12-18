 # WarmHands: Community-Driven Winter Relief Coordination Platform

**Live Application:** http://warmhands-winter-relief-mk.s3-website-us-east-1.amazonaws.com/

WarmHands is a cloud-native, bilingual (English & Hindi) web platform built for **Winter Hacks 2026** to connect everyday citizens with local NGO volunteers during harsh winter conditions. When someone spots individuals outdoors without warm clothing or blankets, they can submit a geo-tagged alert in seconds, allowing nearby relief teams to prioritize and respond quickly.

---

## Core Capabilities

- **Instant Citizen Reporting:** Simple submission form capturing exact landmarks, headcount, photo verification, and specific winter essentials (blankets, warm clothing, hot meals, or night shelter).
- **Automated Google Maps Routing:** Generates one-click navigation links from landmarks or GPS coordinates so field volunteers can reach the exact spot quickly.
- **Urgency-Based Triage Queue:** Automatically elevates alerts involving children, elderly individuals, or medical distress (`HIGH PRIORITY`) to the top of the NGO dashboard.
- **English & Hindi Interface Toggle:** Built-in client-side localization (`EN` / `हिंदी`) so both volunteers and local residents can navigate the platform comfortably.
- **Real-Time Impact Metrics & Filtering:** Live counters for total alerts, pending requests, fulfilled cases, and individuals assisted, paired with instant keyword and status filtering.

---

## AWS Cloud Architecture

| Layer | AWS Service / Technology | Purpose |
| :--- | :--- | :--- |
| **Frontend UI** | Semantic HTML5, Custom CSS3, Vanilla ES6+ JavaScript | Fast, zero-dependency responsive interface |
| **Static Web Hosting** | Amazon S3 (Static Website Hosting) | Publicly accessible cloud hosting for the web client |
| **Serverless Compute & API** | AWS Lambda (Python) + Lambda Function URL | Stateless REST endpoints (`GET`, `POST`, `PUT`) with CORS enabled |
| **Primary Database** | Amazon DynamoDB | Low-latency NoSQL storage for relief tickets and real-time status updates |
| **Access & Security** | AWS IAM | Fine-grained execution role policies connecting Lambda to DynamoDB |

---

## End-to-End Workflow

1. **Alert Creation:** A citizen submits a relief request with landmark details, headcount, and urgency level on the S3-hosted web app.
2. **Cloud Persistence:** The frontend sends a `POST` request to the **AWS Lambda Function URL**, which validates the payload and stores the record in **Amazon DynamoDB (`WarmHandsRequests`)**.
3. **Volunteer Dispatch & Fulfillment:** NGO coordinators view prioritized alerts on the dashboard, open the location in Google Maps, and mark requests as **Helped**, triggering a `PUT` request that updates the item status in DynamoDB.

---

## License

This project is open-source and available under the [MIT License](LICENSE).
