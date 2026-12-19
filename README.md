# Trip tracker

A delivery-driver trip tracker that runs in the phone's browser: https://tjcon2687.github.io/trip-tracker/

- Today's earnings against a $125 daily goal ring, which starts over at midnight
- Time on the job, miles, trip count, $ per hour and $ per mile
- History of past days, with CSV download or copy-and-paste rows for a spreadsheet

## With the Home Screen widget

Tapping the ring on the Trip Tracker widget (in the Claude app) opens this page with the widget's last 10 days in the link. The page saves them on the phone and shows them; trips and pay are changed on the widget. Settings > "Use this page's own tracker" switches back to the page's own GPS and NFC tracker.

## On its own

Open `?nfc=1` from an NFC tag to start a trip, and scan again to end it. GPS counts miles while the page is open. Data stays in this browser only: use Settings > Download backup.

Plain HTML, CSS and JavaScript in `index.html`, with no build step. `sw.js` keeps it working offline.
