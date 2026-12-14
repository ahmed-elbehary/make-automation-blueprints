# Make Automation Blueprints

Five working [Make](https://www.make.com) scenarios that connect Google Forms, Google Sheets, Gmail and Google Drive, some with an AI layer. Every one was built and stress-tested with **sample data**. In the AI workflows, a human reviews every client-facing output before it goes out.

Each `.json` file is a Make blueprint you can import: **Create a new scenario → ⋯ → Import Blueprint**. Personal details are removed: replace `YOUR_SPREADSHEET_ID`, `YOUR_GOOGLE_FORM_ID`, `YOUR_DRIVE_FOLDER_ID` and `you@example.com` with your own, then connect your Google and AI accounts when Make asks.

![Corporate training requests scenario](screenshot-training-scenario.jpg)

## The workflows

| # | Blueprint | Trigger | What it does |
|---|---|---|---|
| 1 | `01-corporate-training-requests.json` | New Google Form response (hourly) | Skips test entries, then routes each company by team size: **small (≤20)** gets a welcome email, **large (>100)** triggers an urgent alert and splits the chosen courses into a training-plan sheet, **medium** goes to the sales team. Each group is logged in its own sheet. |
| 2 | `02-weekly-training-report.json` | Every Sunday, 09:00 | Adds up the trainees requested that week and emails one total. |
| 3 | `03-content-factory.json` | New row in a sheet | AI writes an Arabic caption, an English caption, 5 hashtags and an image prompt; the image is generated, saved to Google Drive, and the row is filled in. |
| 4 | `04-auto-reply.json` | New inquiry in a sheet | AI detects the language, service, urgency and whether a budget was stated, then writes a reply in the customer's language. The reply is saved as a **Gmail draft** for review, never sent automatically. |
| 5 | `05-weekly-reviews-summary.json` | Every Sunday, 09:00 | Reads the last 7 days of reviews and emails the owner a one-page Arabic summary: mood, top praise, top complaints with counts, actions, and reviews worth replying to. |

## Built-in safeguards

- **Error handling**: if the large-company sheet fails, the scenario emails an alert with the error message, keeps the request in *Incomplete executions*, and retries 3 times, 15 minutes apart.

  ![Error handling with retry](screenshot-training-error.jpg)

- **Test filter**: entries marked «تجربة» (test) are ignored, so testing never pollutes real data.
- **No invented facts**: the AI prompts forbid making up prices, deadlines or numbers. Replies stay drafts until a person approves them.
- **Clean JSON from AI**: the AI returns strict JSON that is parsed into fields, so every value lands in the right sheet column.

## Sample data

Fictional sample rows to test each workflow:

- `sample-training-requests.csv`: workflows 1 and 2 (includes one «تجربة» test row)
- `sample-content-ideas.csv`: workflow 3
- `sample-inquiries.csv`: workflow 4 (English and Arabic)
- `sample-reviews.csv`: workflow 5 (for the concept brand Najd Roast)

## Screenshots

| Content Factory | Auto Reply | Weekly Reviews |
|---|---|---|
| ![](screenshot-auto-content-factory.jpg) | ![](screenshot-auto-reply.jpg) | ![](screenshot-auto-reviews.jpg) |

Weekly training report scenario:

<img src="screenshot-training-report.jpg" alt="Weekly training report scenario" width="560" />

## Built by

**Ahmed Elbehary**: AI Video · Web Apps · Automation
Portfolio: https://ahmed-elbehary.pages.dev · LinkedIn: https://www.linkedin.com/in/ahmed-elbehary/

Need a workflow like these for your business? Reach out through the portfolio.
