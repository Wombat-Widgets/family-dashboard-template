# 6. Google Calendar

Your calendars stay private. The script reads them for you and sends the dashboard only titles, times and colors.

You need the [Google Sheet](2-google-sheet.md) connected first.

## Choose the calendars

Open the **Calendars** tab. The first row, `primary`, is your main calendar. Add a row for each other one.

| Column | What to enter |
|---|---|
| Calendar ID | See below |
| Name | What the legend shows |
| Color | A color code such as `#7cb342` |

To find a calendar's ID:

1. Open [Google Calendar](https://calendar.google.com) on a computer.
2. Point to the calendar on the left, choose the three dots, then **Settings and sharing**.
3. Scroll to **Integrate calendar** and copy the **Calendar ID**.

The calendar has to be in the Google account that owns the Sheet. For someone else's, ask them to share it with that account, then add it to your list in Google Calendar.

For holidays, choose **Other calendars**, **+**, **Browse calendars of interest**. Its ID looks like `en.usa#holiday@group.v.calendar.google.com`.

## What it shows

About two months back and six months ahead, updated every 15 minutes. To add or change an event, use Google Calendar.

Anyone looking at the screen can read the event titles. Leave out calendars with things you'd rather not show.
