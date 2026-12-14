![Lighthouse Worship Tracker · Service planning](assets/header.svg)

# Lighthouse Worship Tracker

I used to keep track of our Sunday setlists in a spreadsheet. It was handy for looking up what we’d played three weeks ago. It was considerably less helpful when it came to figuring out what we’d play next Sunday and who’d be there to play it.

I built Lighthouse Worship Tracker so we could plan the service together, from our phones, with everyone’s availability and the song history in front of us.

## Who’s available on Sunday?

<a href="assets/demo.png"><img src="assets/demo.png" alt="Sample calendar with a rehearsal, a volunteer’s time off, and upcoming Sunday services" width="764"></a>

*Here, a volunteer’s time off starts on Sunday. We can open that service’s setlist directly from the calendar.*

There’s a difference between having the week off and being out of town. If we’re short a drummer, for instance, it helps to know which of the two applies.

The service view shows who’s scheduled, who’s off, and who’s away. When we assign a musician or choose someone to lead a song, the app flags time off, overlapping events, and conflicts with their usual availability. We can review the conflict before confirming the assignment.

<a href="assets/team.png"><img src="assets/team.png" alt="Assigned service roles with two scheduling warnings" width="860"></a>

<a href="assets/warning.png"><img src="assets/warning.png" alt="Unavailable drummer and the choice to assign anyway or cancel" width="560"></a>

The calendar includes rehearsals and special events. If someone edits an event in Google Calendar while someone else changes it in the app, an administrator can compare the two versions and decide which to keep.

## How the app suggests a setlist

Some songs work just about anywhere in a service. Others only work in one spot. If there’s only one song available for the fourth spot, I don’t want the app using it up as the opener.

I used the team’s notes on where each song fits to narrow down the choices. The app looks for four different songs, giving preference to ones we play less often or haven’t played lately. It also considers key and tempo. The suggestions run locally in the browser.

<a href="assets/suggestions.png"><img src="assets/suggestions.png" alt="A suggested setlist of fictional songs alongside the current selections, dates last played, tempos, and keys" width="542"></a>

*We can swap individual songs, ask for another combination, or close the preview and keep the original setlist.*

**Use This Setlist** saves all four selections and leaves the closing song alone. If someone else has changed one of those four songs since I opened the preview, the app stops me from overwriting their work.

## How I fixed a problem with the song history

I found a problem with the way the app recorded Sunday’s setlist. It could report a successful save as soon as it queued the request. If the save failed, the next set of suggestions could include a song we’d just played.

I moved the scheduled save into PostgreSQL. The service and its songs now save together in a single transaction. If any part fails, none of it gets recorded.

![The app uses song history and placement rules to suggest a setlist. Approved selections become part of the history used for future suggestions.](assets/workflow.svg)

The history reflects what we scheduled. If we change a song on stage, someone still needs to update the setlist.

**Version 1.2.1** · We use the app weekly. It’s a progressive web app available in English and Spanish. I used React, TypeScript, Vite, and Tailwind CSS for the interface, and Supabase for sign-in, PostgreSQL storage, live updates, and Google Calendar sync.

---

[Chad Ruppert](https://www.chadruppert.com) · [More projects](https://github.com/sirchad89)
