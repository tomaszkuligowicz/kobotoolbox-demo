# KoboToolbox demo: workshop feedback survey

Personal practice project (December 2026), built after completing the **KoboToolbox Essentials** course (KoboToolbox Academy). The form was built in KoboToolbox, deployed on the EU server and tested with 9 sample submissions.

The scenario comes from my NGO work: in the EU-funded projects I ran, workshop feedback was collected on paper and retyped by hand. This form shows how the same survey works as digital data collection, with checks built in.

## Form preview

![Workshop feedback form in KoboToolbox](screenshots/form_preview.png)

*Printed view of the form. Questions shown in grey are conditional: they appear only when their skip-logic rule is met.*

## What the form does

| Feature | Where in the form |
|---|---|
| **Required fields** | Most questions must be answered before submitting |
| **Validation (constraints)** | Workshop date cannot be in the future; age must be 16–99; number of previous workshops must be at least 1 |
| **Skip logic (relevance)** | "How many workshops have you attended before?" appears only if the participant is not new; "What should we change?" appears only when overall satisfaction is 3 or lower |
| **Calculation** | `avg_score` = average of the two 1–5 ratings, shown in a note only once both ratings are given |
| **Choice lists** | Workshop, yes/no and a 1–5 rating scale defined in the `choices` sheet |
| **Privacy by design** | Participants enter a code (e.g. P01), not their name |

## Files

```
form/workshop_feedback_demo.xlsx   XLSForm exported from KoboToolbox (survey, choices, settings sheets)
screenshots/form_preview.png       Printed view of the form
```

## How to use it

In KoboToolbox: **Projects → New → Upload an XLSForm**, choose `workshop_feedback_demo.xlsx`, then preview or deploy.

## Possible next step

Send the open-text answers ("What should we change?", "What did you like most?") through an automated workflow (KoboToolbox API → n8n → LLM) that tags each comment by theme and sentiment and writes the results to a spreadsheet.
