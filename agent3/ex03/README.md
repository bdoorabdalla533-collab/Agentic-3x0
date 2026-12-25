# Agentic 3x0 — Feed the Machine

## Data vs Invention

### Test A — no data, generic prompt

```text
Subject: Quick question about streamlining workflows at [Company Name]

Hi [First Name],

I’m reaching out from [Your Company], where we help healthcare teams reduce administrative bottlenecks and spend more time focused on patient care.

Many [job title, e.g., practice managers / IT directors] we work with have been looking for ways to cut down on manual charting and simplify scheduling without disrupting their current systems. Our platform integrates directly with existing EHR workflows to help teams save hours every week while staying fully HIPAA-compliant.

Would you be open to a brief 15-minute call next week to see if this could be a fit for [Company Name]?

Best regards,

[Your Name]
[Your Title]
[Your Company]
[Your Phone Number]
[Link to Website / Calendar]
```

### Test B — with real data

```text
Subject: Streamlining patient records before MediCare Solutions' Q3 audit

Hi Sophie,

As Operations Manager at MediCare Solutions, managing patient data across Excel and paper-based records for a 120-person healthcare organization likely creates a heavy manual workload.

With your Q3 audit approaching, having a centralized patient data system can help eliminate manual tracking and ensure your records are organized and audit-ready.

Our software is designed to help teams transition off spreadsheets and paper into one centralized platform. Would you be open to a brief call next week to see if we could be a fit ahead of your audit?

Best regards,

[Your Name]
Sales Representative
[Your Software Company]
```

## Reading the Room

### Step 2 — without the system prompt

```text
Hi Sophie,

As Operations Manager at MediCare Solutions, managing patient records across Excel and paper for a 120-employee healthcare organization can create a heavy manual workload.
Without a centralized patient data system, preparing for your upcoming Q3 audit can become even more demanding.
I wanted to reach out since you are looking for a solution before that audit.
Would you be open to a brief call to discuss how you plan to address this?

Best regards,
[Your Name]
```

### Step 2 — with the system prompt

```text
Subject: Patient data at MediCare Solutions before your Q3 audit
Hi Sophie,
I understand MediCare Solutions is working with Excel and paper-based patient records.
With no centralized patient data system, the manual workload can be heavy, especially for a team of 120.
Since you're looking for a solution before your Q3 audit, I'd like to discuss what you need it to cover.
Would you be open to a short call?
```

## First Email

### SYSTEM_PROMPT

```text
You are a sales representative at a software company.
You write short, personalized outreach emails.

Rules:
- Never invent information about the client or about our product.
- Use only what is explicitly written in the client profile.
- Do not claim product features, results, statistics or past conversations.
- If a field is missing or unknown, do not guess it.
- The whole email, including greeting and sign-off, is 5 to 8 lines.
- End the email body with one clear call to action.
- Sign off with "Best regards," only, with no placeholders in brackets.
- Return only the email, with no comments before or after it.
```

### USER_PROMPT_TEMPLATE

```text
Here is the client profile:

{client_profile}

Write a personalized outreach email for this client.
Address the contact by name.
Reference at least 2 specific details from the profile.
```

## Three Clients No Excuses

**Which client was hardest to write for and why:**
The third client was the hardest, because every field in the profile is unknown. There was no name, industry or pain point to personalize with, so the prompt had to stop the AI from inventing them.

**System prompt addition for outdated data:**

```text
- The profile may be out of date: the contact's role or priorities may have changed.
  Acknowledge this naturally inside the email, for example by asking whether this
  is still a priority for them. Do not apologize and do not add a disclaimer.
```