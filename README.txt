LIFT LOG — OFFLINE WORKOUT TRACKER

WHAT IT DOES
- Automatically saves every set's weight, reps and completion status.
- Keeps separate records for every workout date (Monday, Wednesday, Friday).
- Tracks daily weight, weekly waist measurements, and historical trends.
- Works offline after its first visit when hosted as a PWA.
- Exports complete JSON backups and CSV spreadsheets.
- Restores complete JSON backups.
- Can archive old text from your Notes app.

BEST WAY TO INSTALL ON ANDROID (as a real home-screen app)
1. Publish all files in this folder together on a static HTTPS website.
   For example, make a GitHub repository, upload these 5 files to its root,
   and enable GitHub Pages under Settings > Pages (deploy from main branch/root).
   Alternatively, use a static site hosting service that accepts folders.
2. Open the resulting HTTPS website URL in Chrome on your Android phone.
3. Open the three-dot Chrome menu, choose "Add to Home screen" / "Install app".
4. Launch "Lift Log" from the home screen. It will work without ChatGPT.
5. After workouts, back up occasionally using Backup > Download full backup.
   Keep the JSON file in a safe place (e.g., your own Google Drive).

QUICK TEST WITHOUT HOSTING
Open index.html in a browser. The tracker may work and save locally, but
installability, origin consistency, and long-term storage are more reliable
when hosted via HTTPS. The folder's source files are not an Android APK.

PRIVACY AND RELIABILITY
No third-party requests, tracking, or sign-in. Workouts stay on the device.
Browser/device storage can be cleared, so no purely local app can promise
zero data loss. JSON backups protect against device replacement/data cleanup.
Storage does not automatically sync between devices.

HOW TO MOVE PREVIOUS NOTES
Open Backup > "Bring in your old Notes app entries" and paste text.
They are stored under History as read-only archives. They do not automatically
populate individual set fields.
