# Aynivra · Real Estate landing page (V3)

The page goes live at **https://aynivra.ai/realestate/**.

## What's in this folder

```
realestate/
  index.html             the whole page (HTML, CSS and JS in one file)
  assets/                images, video, logo, favicon, OG image
  assets/audio/          add stage-1.mp3 … stage-5.mp3 here (see below)
```

- Upload the `realestate` folder as it is.
- There is no build step. The page only loads Google Fonts from outside the site.
- The page is set to `noindex`. Remove that meta tag in `<head>` when we want it in Google.

## 1. Footer (web host)

- Find the `<footer>` near the bottom of `index.html`. It is marked **SITE FOOTER (placeholder)**.
- Replace the whole `<footer>` with the aynivra.ai site footer.
- Keep the thin disclaimer strip at the top of the page.
- Keep the note under the dashboard image.

## 2. Webhook (builder)

At the top of the last `<script>` in `index.html`, set:

```js
var WEBHOOK_URL = "https://<your-n8n>/webhook/realestate-demo";
```

- Until this is set, the form still works on the page, but nothing is sent. The payload is logged to the browser console instead.
- The n8n webhook must allow CORS from `https://aynivra.ai`.

Every request is a `POST` with a JSON body. There are two events.

### `demo_setup`: sent when the visitor clicks "Set up my demo agent"

| Field | Example | Notes |
|---|---|---|
| `event` | `demo_setup` | |
| `submission_id` | `5f0c…` | Same ID on all later triggers from this visit |
| `page` | `realestate` | |
| `salutation` | `Mr` | |
| `name` | `Govind Jaidhara` | required |
| `mobile` | `+919876543210` | required, validated as an Indian mobile number |
| `email` | `govind@…` | optional |
| `company` | `Reliable Builders` | optional |
| `role` | `Founder / Director` | Founder / Director · CMO / Head of sales · CFO / Head of accounts · Channel partner · Other |
| `project_name` | `Balaji Kripa` | required |
| `developer_group` | `Reliable Builders` | Falls back to `company` if left blank |
| `configurations` | `2 BHK (650 sq ft carpet), 3 BHK (890 sq ft carpet)` | Text version, ready for the agent prompt |
| `configurations_list` | `[{"type":"2 BHK","carpet_sqft":"650"}]` | Array version |
| `starting_price` | `78 lakh onwards` | optional, free text |
| `amenities` | `Swimming pool, Gym, Clubhouse` | Up to 5. Text version |
| `amenities_list` | `["Swimming pool","Gym"]` | Array version |
| `locality` | `5 min to Kharghar metro…` | Free text |
| `website` | `https://…` | optional |
| `language` | `Hindi` | Only Hindi at launch |
| `consent` | `true` | The form can't be sent without it |
| `source` | `qr` | From `?src=` or `?utm_source=`; `direct` if neither |
| `utm_campaign` | | |
| `page_url` | | |
| `submitted_at` | ISO time | |

**n8n should:**
- create or update the lead in the CRM, matching on `mobile`;
- add a row to the dashboard sheet;
- return `200`.

If the webhook returns an error, the visitor sees an error message and a WhatsApp link.

### `demo_trigger`: sent when the visitor clicks a use-case button

This is the same body as `demo_setup`, plus three fields:

| Field | Values |
|---|---|
| `event` | `demo_trigger` |
| `use_case` | `followup_call` · `emi_reminder` |
| `triggered_at` | ISO time |

**n8n should:**
- `followup_call`: start the outbound follow-up call to `mobile`.
- `emi_reminder`: start the outbound EMI reminder call to `mobile`.
- For both outbound calls, pass `project_name`, `developer_group`, `configurations`, `starting_price`, `amenities`, `locality` and `name` to the agent as call variables.
- Log every trigger against the lead in the CRM and in the sheet, so we can see which journeys each prospect tried.

"Enquire now" has no button, so it sends no `demo_trigger`. The visitor calls in instead (section 3).

## 3. "Enquire now" inbound call (builder)

The card tells the visitor: **Initiate an enquiry by calling +912269986504**. On a phone, the number is a `tel:` link.

The page sends nothing when they call. The agent has to find their project from the caller's number:

1. **Voice platform:** attach the enquiry agent to the inbound number `+912269986504`. Point the platform's call-start (inbound) webhook at a second n8n webhook, for example `/webhook/realestate-inbound`.
2. **n8n, on call start:**
   - take the caller's number from the platform's request, normalised to `+91XXXXXXXXXX` (the same format as `mobile`);
   - look up the most recent `demo_setup` lead with that `mobile`;
   - if found, return `project_name`, `developer_group`, `configurations`, `starting_price`, `amenities`, `locality` and `name` as call variables, so the agent answers as that project's enquiry line;
   - if not found (another phone, or hidden caller ID), return a fallback: the agent asks the caller which project they set up, or runs a generic demo project.
   - Reply fast. Most platforms only wait a few seconds before they answer the call without variables.
3. **n8n, on call end:** log the call against the lead in the CRM and in the sheet with `use_case` = `inbound_enquiry`, so it shows up next to the other journeys.

Only Hindi at launch, same as the outbound calls.

## 4. Call recordings on the buyer journey

- Add `assets/audio/stage-1.mp3` … `stage-5.mp3`.
- A player whose file is missing shows "Recording coming soon" and is disabled. You don't need to change any code.

## 5. Before go-live checklist

- [ ] `WEBHOOK_URL` is set, and a test lead reaches both the CRM and the dashboard sheet.
- [ ] The follow-up and EMI calls ring a test phone within about a minute, speaking Hindi and using the project details.
- [ ] Calling +912269986504 from the mobile used in a test lead reaches the agent, which talks about that lead's project.
- [ ] Calling from a number with no lead gets the fallback, not dead air.
- [ ] The inbound call is logged against the lead as `inbound_enquiry`.
- [ ] The site footer has replaced the placeholder.
- [ ] The QR code points to `https://aynivra.ai/realestate/?src=qr`.
