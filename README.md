# Tutorial Tracker: Earnings and Payments Analysis

A payment tracker for private tutoring, built in **Google Sheets** and visualized in **Tableau**. It calculates fees from session times and a rate history, tracks unpaid balances, writes payment reminders, and shows earnings and payment patterns on an interactive dashboard.

🔗 **[Interactive dashboard (Tableau Public)](https://public.tableau.com/app/profile/marvic.kaizz.sobrevi.as/viz/TutorialTracker/TutorialTrackerEarningsandPaymentsMayNov2026)**
🔗 **[Live spreadsheet (Google Sheets, view only)](https://docs.google.com/spreadsheets/d/1YoltnZhgTLZWxXzjNFrDjriGGKYFr0Jatt-nSDT1sRc)**

![Dashboard](images/dashboard.png)

> **Note:** all names and records are fictional sample data (171 sessions, 8 tutees, May–November 2026).

---

## The problem

I was blessed with so many clients (whom I lovingly call tutees) that keeping track of everything by myself became difficult. These were some issues I had:

- **I had to remember each tutee’s rate,** or dig through old conversations to find it, and calculate hours and fees by hand.
- **Finding who owed what took manual scrolling.**
- **I couldn't easily see patterns,** like my busiest months and hours, or which families usually pay late.

## The solution

### 1. Data model

In the past, I recorded everything manually in one table. After studying some data analysis techniques, especially data modeling, I split it into the three tables below:

| Table | Columns | Purpose |
|---|---|---|
| `tutees` | Tutee ID, Tutee Name, Parent/Guardian, Subject, Flat Fee (PHP) | One row per tutee |
| `rates` | Tutee ID, Effective From, Rate (PHP/hr) | Rate history: a new row whenever a rate changes |
| `sessions` | Session ID, Tutee ID, Date, Start Time, End Time, Paid, Date Paid, plus calculated columns | One row per session |

Keeping rates in their own table means a rate change never rewrites history.

![Sessions table with calculated columns](images/sessions-sheet.png)
*The `sessions` table: the data I enter (date, times, paid status) plus calculated columns for hours, rate, fee and days to pay.*

### 2. Calculations (Google Sheets)

In the past, I had to type each tutee’s rate by hand, either from memory or by searching through our old conversations. Other than that, I also calculated the hours, the fee for each session, and how long each tutee took to pay, all by hand. So I applied what I learned in my data analysis journey and wrote these calculations: 

- **Hours:** from start and end times: `(End − Start) × 24`
- **Rate on the session date:** the latest rate that took effect on or before that day:
  ```
  =XLOOKUP(1, (Rates!A:A = B2) * (Rates!B:B <= C2), Rates!C:C, "", 0, -1)
  ```
  The two conditions are multiplied, so only rows that match the tutee **and** started on or before the session date return 1. Search mode `-1` searches from the bottom, so it returns the most recent of those rates.
- **Fee:** Hours × Rate
- **Days to pay:** Date Paid − Session Date

#### Flat-fee consultations

One tutee has a special arrangement. When a regular session can't happen, the student sends homework questions instead and pays a flat PHP 250. These rows have no start or end time, so the Fee formula checks for a blank start time first and looks up the tutee's flat fee instead of multiplying hours by rate.

```
=IF(D2="", XLOOKUP(B2, Tutees!A:A, Tutees!E:E, ""), IF(I2="", "", I2*J2))
```

The flat fee is stored in the Tutees table rather than typed into the formula. If another family asks for a similar arrangement, I only need to enter a number in one cell.

### 3. Outputs (Google Sheets)

Before this, I had to type out every balance reminder to parents and guardians by hand. Now Google Sheets formulas generate the message for me, ready to send.

- **`balances`:**
  - Each tutee's unpaid balance (`SUMIFS`)
  - The earliest and latest unpaid session dates (`MINIFS`, `MAXIFS`)
  - A ready-to-send **payment reminder message** built with `TEXT` and `&`, for example: *"Good day! The current balance for Miguel Santos's sessions from … to … is PHP 7,150.00…"*

![Balances sheet with reminder messages](images/balances-sheet.png)
*Each tutee's unpaid balance, the dates of their unpaid sessions, and a ready-to-send reminder message.*

- **`statement`:** pick a Tutee ID and `FILTER` lists only that family's unpaid sessions, with a total. Useful as a breakdown to send to parents.
- **Pivot tables:** fees by tutee and month, and average days to pay by tutee.

![Statement of unpaid sessions for one tutee](images/statement-sheet.png)
*Select a Tutee ID in the top cell and the statement lists only that family's unpaid sessions, with a total.*

#### Highlighting the day's sessions

Conditional formatting highlights every session on the report date, so I can see the day's schedule at a glance. In my own tracker the rule uses `TODAY()`. This sample is a snapshot, so the date is fixed at 30 November 2026 in a hidden Settings tab. That way the feature still shows on the sample data, whenever someone opens it.

```
=$C2=INDIRECT("Settings!B1")
```

Conditional formatting can't refer to another tab directly, which is why the rule uses `INDIRECT`.

#### When are sessions booked? (weekday-by-hour heatmap)

A grid of weekdays by hour shows when sessions are usually booked. My first version used a pivot table, but a pivot table only shows hours that have sessions. Empty hours disappeared, so the grid had gaps and the busy times were hard to compare. I rebuilt it as a fixed grid with every hour from 8 AM to 10 PM, counting sessions with COUNTIFS so empty slots show as zero. 

```
=COUNTIFS(Sessions!$M:$M, B$1, Sessions!$N:$N, $A2)
```

M and N are helper columns holding each session's weekday and start hour. Hours are shown in 12-hour format for readability, and the 24-hour helper column the formula uses is hidden. Each session is counted at its start hour only, and flat-fee consultations have no time, so they aren't counted.

### 4. Dashboard (Tableau Public)

Finally, I built a dashboard to practice data visualization and to see how my tutoring is going at a glance.

- **KPI cards:** total earnings, hours, sessions, unpaid balance, average days to pay
- **Earnings per month**
- **Earnings per tutee,** with unpaid fees highlighted
- **Days to pay per tutee,** against the overall average
- **Busiest times:** a weekday × start-hour heatmap
- **Filters:** tutee and month. Clicking a tutee's bar filters the whole dashboard.

## Key findings (all tutees, May–Nov 2026)

- **Income follows the school calendar.** Earnings totalled PHP 115,725 from May to November. They peaked during the August and October exam months (PHP 25,100 and PHP 24,075) and were lowest during the May and June summer break.
- **One tutee brings in about a third of the income.** Miguel accounts for PHP 40,050 (35%) over 76 hours, so losing that one family would have a big effect.
- **Two families hold almost all the unpaid fees.** Miguel and Lia take 14.5 and 12.1 days on average to pay (up to 25 and 24 days). Every other tutee averages under 6 days. Together they owe PHP 10,750 of the PHP 11,425 unpaid (94%), and Lia's oldest unpaid session is 80 days old. A reminder after 7 days, starting with these two families, would address most of it.
- **The September rate increases added PHP 2,975.** That's the difference between the new and old rates for the 59.5 hours billed since September 1. Comparing months before and after the increase wouldn't work, because exam season and summer break change the totals more than the rate does.
- **Demand is after school and on Saturday mornings.** The busiest slots are Thursday and Friday at 6 PM (14 sessions each), then Tuesday at 5 PM and Saturday at 10 AM (13 each).

**What I'd do with this:**
- Send reminders sooner to the two slow-paying families, using the generated messages.
- Keep weekday evenings and Saturday mornings open for new tutees, since that's when demand is.

## Challenges and what I learned

- **Rate history:** a plain lookup returned the *current* rate for every session. I switched to a two-condition XLOOKUP that returns the rate in effect on each session's date.
- **Checking numbers against the source:** my first "Unpaid" card showed the same value as total earnings. A filter wasn't applied to that sheet, and I caught it by comparing the dashboard with the spreadsheet.
- **Continuous vs. discrete fields in Tableau:** the start hour had to be discrete to build the heatmap.
- **Titles and filters:** chart titles that state a finding become false once someone filters the dashboard. I kept chart titles neutral and put the findings here instead.

## Tools

Google Sheets (XLOOKUP, SUMIFS, MINIFS/MAXIFS, COUNTIFS, FILTER, TEXT, INDIRECT, conditional formatting, data validation) · Tableau Public (calculated fields, reference lines, dashboard actions)

## Files

```
tutorial-tracker/
├── README.md
├── data/
│   ├── tutees.csv
│   ├── rates.csv
│   └── sessions.csv
└── images/
    ├── dashboard.png
    ├── sessions-sheet.png
    ├── balances-sheet.png
    └── statement-sheet.png
```

## Author

**Marvic Kaizz D.J. Sobreviñas** · Data analyst (career shifter from science teaching)
[LinkedIn](https://www.linkedin.com/in/naisukaizu/) · marvic.kaizz@gmail.com
