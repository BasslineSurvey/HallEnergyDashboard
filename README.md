# Hall Energy & Occupancy Dashboard

Google Apps Script project that automatically:
- Fetches half-hourly electricity readings from Glowmarkt daily
- Writes usage into a dedicated google Calendar for everyones visibility  
- Attributes usage to hall Booking Calendar events in google calendar using a ± time buffer  
- Displays a dashboard with allocated, associated, unallocated, and low‑usage events  

This helps us accurately bill users for electricity usage, as our hall is primarly heated with electric heating, as well as identify usage outside of bookings.

<img width="959" height="1358" alt="image" src="https://github.com/user-attachments/assets/c163b876-e78f-4bcb-82fe-37c49bb6ac20" />

---

Assumptions

1. **Exclusive Use of Electricity**
This system assumes hall users have **100% exclusive use** of the metered supply during bookings.  
There is **no apportioning** of electricity overlapping..

2. **No Overlapping Booking Logic**
If two bookings overlap:
- The system cannot decide who used what
- Usage may be attributed incorrectly or left unallocated

3. **Fuzzy “Matching” Is NOT Fuzzy Logic**
The “fuzzy window” is simply:
start − 60 mins   to   end + 60 mins
It captures:
- Warm‑up heating before events  
- Clear down time after event finish time in calendar.  

It does *not* perform scoring, ranking, or intelligent matching.

4. Assumes Calendar Google Calendar Event Name is descriptor of User.
---

**Requirements**

You MUST already have:
- A Glowmarkt/Bright account **with your smart meter visible in the app**
- A Google **Booking Calendar** used for hall hires
- A Google **Energy Calendar** for half-hourly usage entries
- A Google account running Apps Script with:
  - Write access to both calendars  
  - Write access to the user mapping sheet  
  - Permission to enable Calendar API (Advanced Google Services)

---

**Setup Steps**

1. Create a new Apps Script project
- Go to https://script.google.com/
- 'The account you use must have read/write access to your google calendar with bookings 
- Create a project  
- Add:
  - `backend.gs` → paste from `/src/backend.gs`  
  - `index.html` → paste from `/src/index.html`

2. Enable Calendar API
Apps Script sidebar → **Services** → Add **Calendar API**.

3. Set Script Properties
Apps Script → Project Settings → Script Properties:
BRIGHT_EMAIL = your@email
BRIGHT_PASSWORD = your password

4. Update CONFIG in backend.gs
Replace:
- `BOOKING_CALENDAR_ID`
- `ENERGY_CALENDAR_ID`
- `USER_MAPPING_SHEET_ID`
- `GLOWMARKT_APP_ID`

5. Run setup checks
At the top:  
**Select function → `setup_runAllChecks` → Run**

This validates:
- Calendar access  
- Sheet access  
- Glowmarkt credentials  
- Advanced services enabled  
- Daily trigger created  

6. Deploy web app
Deploy → New deployment → type **Web App**  
Select: "Anyone with the link"

---

User Mapping Sheet

Sheet structure:

| keyword | user |
|--------|------|
| bowling | Indoor Bowling Club |
| scouts | Scout Group |

The first matching keyword assigns the event to that “user", such that calendar events like "Bowling Committee Meeting, Bowling League Match, Bowling Competition, etc. are all matched to the same user."

---

How Usage Attribution Works

Power slots are assigned to events if:
slot.timestamp >= event.start - FUZZY_WINDOW
slot.timestamp <  event.end   + FUZZY_WINDOW
Where `FUZZY_WINDOW` defaults to **60 minutes**.

- Slots inside the event are “within event”
- Slots in the fuzzy window are “associated”
- Slots not matched are “unallocated”

---

Troubleshooting

# Unallocated shows large usage
Likely heating or warm‑up outside the booking window → adjust fuzzy window.

# Booking not updated
The day’s Glowmarkt data was incomplete that day.

# “Calendar API required”
Enable it under **Services**.

---

## 🤝 Contributing
PRs welcome — especially for:
- improving the code or logic
- integration with other calendar platforms or invoicing
- suggestions for energy efficiency performance 

## 👋 Happy to Answer Questions
If anyone wants to build their own version, adapt ours, or collaborate on improvements, please jump in!  
Would also love feedback from Glowmarkt devs or other community hall voluntunteers!

---
This project is licensed under the Creative Commons 
Attribution–NonCommercial 4.0 International License (CC BY-NC 4.0).




