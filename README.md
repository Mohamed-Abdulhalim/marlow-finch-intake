# Marlow & Finch: Inbound Enquiry Intake

Turns messy inbound into one consistent structured record routed
to the right desk and written to a CRM that the team can act on.

Built in **n8n**. Workflow export is here [`workflow.json`](./workflow.json).

## How it works

```
Webhook (raw enquiry in)
   → Normalize Input                      [deterministic]
   → LLM Extraction (Groq, JSON mode)     [LLM]
   → Parse LLM Output                     [deterministic]
   → Routing + Review Flags               [deterministic]
   → Write to Google Sheets (Enquiries tab)
   → Respond with structured record
```

Any of the three inbound channels can hit the same webhook. A consultant
posts `{ source, raw_text, name, company }` and gets a structured record
back and already filed in the sheet and routed to a named consultant.

## The extracted structure

Every enquiry becomes a record in this shape:

| Field | Example |
|---|---|
| `enquiry_id`, `received_at`, `source` | `MF-...`, timestamp, `email_forward` |
| `contact_name`, `company` | `Tom R`, `null` |
| `enquiry_type` | `job_order` / `candidate_enquiry` / `admin_request` / `unclear` |
| `role_title`, `location`, `salary_or_budget`, `employment_type`, `headcount`, `urgency` | the recruitment specifics |
| `sector` | `industrial_warehouse` / `finance_accounting` / `office_admin_support` / `other` |
| `confidence` | model's self-rated confidence, 0-1 |
| `assigned_desk`, `assigned_consultant`, `routing_inbox` | who owns it |
| `needs_human_review`, `review_reasons` | why a person should double-check it |

Full outputs for all three samples are here [`outputs/sample-outputs.json`](./outputs/sample-outputs.json).

## Deterministic vs LLM, and why

So the LLM handles only the parts that need language understanding,
so it classifies `enquiry_type` , pulls role,
location, salary, urgency, and sector out of the free text that can change
in wording across an email, a DM, or a web form. It then rates its own
confidence with one sentence. This is the one place in the
pipeline where regex or keyword matching would fall apart. If you look at "Budget ~32k"
"hybrid Bristol, perm," or "resend the terms doc" you'll notice that they never share any
pattern that a rule can catch, yet the model can read them fine.

But everything else stays in deterministic code.
If we look at which channel the enquiry came from we'll notice that it's a fact
about how the message arrived and not something worth asking a model to
guess. The sector-to-desk routing "Dave covers industria", "Priya covers
finance", "admin requests always go to the office team no matter what
sector the model guesses" is an agency policy, so it changes whenever
Marlow & Finch hires a consultant so it needs to be
a one sentence edit in the lookup table not a prompt rewrite and so it needs to
be testable on its own without touching the model. The review flag rules
(no company identified, low confidence, unclear type, an admin request
with no client on file) are business stuff that a founder should be able
to change at any time like dropping the confidence to 0.6 rather than
leaving "what counts as risky" up to the model's judgment, and the JSON
parsing is defensive so that if it ever returns inaccurate
output, the workflow won't fail but it will fall back to a safe default record
and flags it for human check.

So we only trust the model with what it's good at but anything
that is a business rule lives in the code that you can read and change.

## Running it on the three samples

All three sample enquiries were posted to the live deployed webhook
(n8n on Hugging Face Spaces and using Google Sheets as the CRM) and the records
in `outputs/sample-outputs.json` are the real responses with real
timestamps and IDs.

The warehouse team leads email came back as `job_order`, industrial and
warehouse sector routed to Dave Mensah and flagged for review because
no company was named. `employment_type` correctly came back as
`unspecified` since the text never uses that word.

The management accountant LinkedIn message came back as `job_order`,
finance sector routed to Priya Shah with `employment_type: permanent`
because the text says "perm". It's flagged for
review for the same reason as the first one which is that no client company was given.

The "resend the terms doc" web form submission came back as
`admin_request`, routed to the office and admin queue instead of any
recruitment desk. The LLM's sector guess came back
`unknown` but the deterministic routing overrides sector
whenever something is classified as an admin request so it will still land
with the right team and it's flagged because there's no company to
match "Tom R" to.

All three got filed and routed automatically and the review flags mean that a
consultant's first move is checking who is this company or client
not retyping the whole enquiry from scratch.

## Notes on the Google Sheets step

The Sheets node appends a row to a tab called `Enquiries`, one column
per structured attribute above and matches on `enquiry_id` to avoid
duplicate rows on retries. We can swap it with an Airtable node or plain HTTP request to a
mock CRM endpoint if we want and the rest of the pipeline doesn't change.

I used google sheets for setup speed and because
it's something that almost every consultant can already use.
The tradeoff is that fields like `enquiry_type` and
`sector` will end up as plain text columns instead of typed Single Select
fields so filtering down to "just my desk, needs review" means a manual
filter or sort rather than a saved view. Can be changed if the
volume gets high.

## LLM provider

The extraction call goes to Groq using
`response_format: json_object` to keep the output structured.
We can also use Gemini, OpenAI, or Anthropic if we wanted and it wil only mean changing the HTTP request node.
