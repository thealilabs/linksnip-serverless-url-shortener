# LinkSnip — Serverless URL Shortener

Week 1 of my AWS Cloud internship at SkillMe focuses on building a static landing page and hosting it on Amazon S3.

## Live demo
[Website](REPLACE_WITH_S3_WEBSITE_URL)

## Screenshot
![Landing page](screenshot.png)

## Features
- URL input and HTTP/HTTPS validation
- Placeholder short link without page reload
- Copy button
- Responsive HTML, CSS and JavaScript frontend

## Architecture plan
```mermaid
flowchart LR
 U[User] --> S[Amazon S3 static website]
 S -. Future API call .-> A[API Gateway]
 A --> L[AWS Lambda]
 L --> D[Amazon DynamoDB]
```
Week 1 implements only the frontend. The generated links are placeholders and do not redirect. In future weeks, API Gateway will receive requests, Lambda will generate short codes, and DynamoDB will store URL mappings.

## Run locally
Open index.html in a browser.

## Deployment
Upload index.html, style.css and script.js to an S3 bucket configured for static website hosting and public read access to these website assets only.

## AWS safety checklist
Verify root MFA, MFA-protected IAM access, and an AWS Budget email alert before submission. Budget alerts do not cap spending.
