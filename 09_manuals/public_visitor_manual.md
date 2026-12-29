# Public Visitor Manual

## Opening the system

Open the application URL in a browser. During development this is
`http://localhost:5173/`; the deployed URL is TODO (to be supplied by the team).
No account is needed for Time In, Time Out, or the satisfaction survey.

The landing page shows two choices: **Time In (log my visit)** and
**Time Out (leaving)**. The top bar also has a **Client Satisfaction Survey** link
and a **Staff Login** button for office personnel.

## Time In (recording your visit)

1. Make sure **Time In (log my visit)** is selected.
2. Fill in:
   - **Date** — shown for information; the system records today's date
     automatically.
   - **Name** — required.
   - **Gender** — Male, Female, or Others.
   - **Purpose** — choose from the list (for example PSA Appointment, eGovPH app
     Assistance, NBI Appointment, SSS assistance, or Others). If you choose
     **Others**, a **Describe the purpose** field appears and is required.
   - **Contact number** — Philippine mobile format `09XXXXXXXXX` or
     `+639XXXXXXXXX` (for example `09XXXXXXXXX`).
3. Click **Save** or press Enter. The system records the time in automatically.
4. A confirmation message appears. You may click **Answer our short client
   satisfaction survey** to open the survey.

If a field is missing or invalid, a message appears under that field and the entry
is not saved. If the system cannot be reached, an error message is displayed.

## Time Out (leaving)

1. Select **Time Out (leaving)**.
2. Enter the **Name** and **Contact number** exactly as used during Time In.
3. Click **Continue to survey**.
4. If the system finds your open visit, it opens the Client Satisfaction
   Measurement survey (see below). Time Out is recorded only after you submit the
   survey.
5. If no matching open visit is found — or more than one match is found — the
   system shows the same message: "We could not find an open visit with those
   details." Check that the name and number match your Time In entry and that you
   are timing out on the same day.
6. If your checkout session expires or the page is reloaded, start Time Out again
   from the landing page.

Your visit remains open until Time Out is completed or office staff close it. A
public visitor cannot close a visit without completing the survey; staff can close
a visit without a survey only by entering a reason.

## Client Satisfaction Measurement (CSM) survey

The survey opens from the **Client Satisfaction Survey** link or after a Time In or
Time Out. Fields marked with `*` are required:

- **Date (Petsa)** — defaults to the current date; future dates are not accepted.
- **Age (Edad)** — choose an age group; if you choose **Other**, enter a short
  description.
- **Sex (Kasariang bayolohikal)** — Male, Female, or Prefer not to say.
- **Gender (Kasarian)** — Masculine, Feminine, Non-Binary, Prefer Not to Say, or
  Other; if Other, enter a short description.
- **Region of residence (Rehiyon ng Tirahan)**.
- **Type of Service (Uri ng Serbisyo)** — External/Serbisyong Panlabas or
  Internal/Serbisyong Panloob.
- **Office visited/concerned** — options depend on the selected service type.
- **Comments or suggestions** — optional, up to 1,000 characters. Please do not
  include your name or contact details in the comment.

The survey displays the confidentiality notice in English and Filipino plus
contact points for ARTA, PACe, and the CSE Contact Center ng Bayan. The survey does
not ask for your email address.

After a successful submission, a confirmation screen thanks you. For a Time Out
survey, the confirmation also shows the recorded time out in Asia/Manila time.

## If something goes wrong

- **"Too many visitor submissions…" / "Too many survey submissions…" /
  "Too many checkout attempts…"** — wait about 15 minutes and try again.
- **Field error** — correct the indicated field and resubmit.
- **Session/page reload at the checkout survey** — the checkout token is kept only
  in the open page; return to the landing page and repeat Time Out.
- **Contact number error** — use 11 digits starting with `09` (for example
  `09XXXXXXXXX`) or `+639` followed by 9 digits.

## Privacy while using the public pages

Your visitor entry contains your name and contact number. These are available to
authorized office staff. The CSM survey is separate and does not store your name,
contact number, or a link to your visitor log row. See
[`../08_security_and_privacy/privacy_and_consent.md`](../08_security_and_privacy/privacy_and_consent.md).
