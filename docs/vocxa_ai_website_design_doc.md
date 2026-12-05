# Vocxa AI Website --- Design & Implementation Specification

## 1. Project overview

Build a simple, professional, responsive website for **Vocxa AI**.

The website has two goals:

1.  Explain what Vocxa AI does and establish a credible online presence
    for potential business customers.
2.  Provide the public business information and policy pages required
    when submitting a Meta app for review.

The site should be a lightweight static website. Avoid unnecessary
frameworks, animations, dashboards, backend services, and complex UI.

## 2. Confirmed business positioning

**Vocxa AI builds affordable AI voice agents for businesses.**

The service helps businesses automate customer calls using AI voice
agents. Typical use cases include:

-   Answering incoming customer calls and common inquiries.
-   Providing customer support outside normal business hours.
-   Handling appointment and booking inquiries.
-   Responding to frequently asked questions.
-   Helping businesses manage routine call interactions.

Present these as capabilities/use cases, not as claims that every
feature is already available in every deployment.

## 3. Contact

-   Public contact email: **vocxa.ai@gmail.com**
-   Use this email as the only contact method in the pricing section.
-   Do not display prices, plans, subscriptions, rates, or price ranges
    anywhere on the website.

## 4. Technical requirements

Keep the implementation simple and suitable for GitHub Pages.

  Area                Requirement
  ------------------- ---------------------------------------------------------
  Hosting             GitHub Pages
  Repository          `vocxa-ai.github.io`
  Domain              GitHub Pages URL is acceptable initially
  Backend             None
  Responsive design   Mobile, tablet, and desktop
  Deployment          Push to the `main` branch and publish with GitHub Pages

### 5.1 About / What We Do

**Heading:** AI-powered conversations for businesses.

**Body:**\
Vocxa AI builds affordable AI voice agent solutions that help businesses
handle routine customer conversations. Our goal is to make
conversational AI more accessible to businesses and help teams spend
less time on repetitive calls.

Keep the description clear and understandable to a non-technical
business owner.

### 5.2 Solutions / Capabilities

Show capabilities in simple cards:

**AI Call Answering**\
AI voice agents can answer incoming calls and respond to common customer
questions.

**Customer Inquiries**\
Provide information about services, operating hours, and other
frequently requested details based on information provided by the
business.

**Appointments and Bookings**\
Support appointment or booking workflows where the required business
process and integrations are configured.

**Customer Support**\
Help handle routine support conversations and direct customers to the
appropriate next step when needed.

**After-hours Assistance**\
Allow customers to make inquiries outside normal business hours, subject
to the configured service and telephony availability.

Avoid implying that all integrations or capabilities are universally
available by default.

### 5.3 Industries

Introduce these as potential use cases rather than claiming existing
customers:

-   Healthcare providers and clinics
-   Restaurants and hospitality
-   Retail and service businesses
-   Professional services
-   Other businesses that receive regular customer calls

Use neutral wording such as: "AI voice agents can be configured for a
range of industries and business workflows."

Do not display fabricated customer names, logos, case studies, or
performance statistics.

## 6. Privacy Policy page

Create `privacy-policy.html` with a clear, readable privacy policy page.

The page must explain, in plain language and only to the extent accurate
for the actual implementation:

-   What information may be collected through the website.
-   How people can contact Vocxa AI about privacy questions.
-   How information is used.
-   Whether information is shared with service providers or third
    parties.
-   How long information is retained, or the criteria used to determine
    retention.
-   How users can request access, correction, or deletion where
    applicable.
-   How the website handles cookies or analytics, if any are used.
-   How policy updates will be communicated.
-   A contact email: `vocxa.ai@gmail.com`.
