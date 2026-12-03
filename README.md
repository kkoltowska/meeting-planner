# Meeting Planner

A single-page meeting planner for collaborators in different time zones. No server, no accounts: everything runs in the browser.

- **Time zones**: add participants by city or time zone, with their working hours. A 24-hour grid shows working, early/late, and night hours for everyone, and suggests the best times. Click a time to see it in every zone, then copy invite text, download an `.ics`, or open it in Google Calendar or Outlook.
- **Poll**: pick several days on a calendar and give each day its own start times (or add the same times to every day at once). Each time shows whether it fits everyone's working hours. Then create a poll link. Participants see the options in their own time zone, mark Yes / If needed / No, and send back a short response code.
- **Results**: paste the response codes to get a tally with the best option highlighted.

Your participants and polls are saved in your browser (localStorage). Poll data travels inside the link itself.
