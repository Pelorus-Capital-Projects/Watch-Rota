# Watch Rota

A single-file web app for building a monthly crew watch rota on a yacht.
Everything runs in the browser — no server, no accounts, no data leaves the device.

**Build 4 · November 2026**

## Running it

Open `index.html` in a browser, or serve the folder over HTTPS (GitHub Pages works).
On first open it asks you to set a username, password and recovery phrase.

HTTPS is worth it: browsers keep local storage far more reliably on a real origin
than on a `file://` page, and you can add it to an iPhone home screen as an app.

## The rules it follows

- One Saturday **or** one Sunday per person per month. Nobody gets a second
  weekend until everyone aboard has had one.
- When a second weekend is needed, it goes to whoever carried the lighter
  weekend load the month before.
- Minimum six days between any two watches. Never two days running. This is
  absolute — a day is left empty and flagged rather than broken.
- Weekend departments alternate: Deck Saturday / Interior Sunday one weekend,
  then the other way round, continuously across month ends.
- Chief Officer stands Saturdays, Chief Stew stands Sundays. Neither stands a
  Friday. Both cover Monday to Thursday.
- Crew arriving get the first weekend after they land, on their department's day.
  No watch on the travel day itself.
- Crew departing get the day before they fly. The last weekend goes to the crew
  staying on.
- Arrival and departure dates govern eligibility; the Embarked toggle only
  speaks for crew with no dates set.
- Days can be marked Boss On, Underway or At Anchor — nobody stands a watch,
  and the rota carries on around them.

## Saving

Browser storage is a cache, not a filing cabinet — Safari clears it after about
a week of not opening the app, and "clear browsing data" wipes it anywhere.

- **Chrome/Edge on a computer:** Settings → *Keep it in a file*. Every change is
  then written to a real file as well. Put it in iCloud Drive or Dropbox.
- **iPhone:** Share → *Add to Home Screen*, and use it from that icon. Home-screen
  apps are exempt from the weekly clear-out. Take a backup now and then.

`sample-roster.json` is an example crew list using placeholder names, so you can
see the shape of a backup file — load it with Settings → *Load a backup*, then
replace the names with your own. No real crew or vessel details are in this repo.

## Sign-in

Username and password are stored on the device as a PBKDF2-SHA256 hash, never in
the clear, and never inside a backup file. A six-word recovery phrase is the only
way back in if the password is forgotten.

This is a gate, not a vault: it keeps someone who picks up the phone out of the
rota. It does not encrypt the stored data, so someone technical with access to
the browser could still read it.
