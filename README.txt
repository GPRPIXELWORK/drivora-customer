DRIVORA CUSTOMER PORTAL — BLACK & RED CONNECTED FRONTEND
Replace the contents of your existing Website/cars/v6/customer folder with this ZIP.
Files: index.html, css/style.css, js/app.js, README.txt.

Black/red redesign plus customer homepage, rental search/fleet, booking requests, chauffeur, buy/sell marketplace, sign-in/profile, saved cars, document checklist and support.

ADMIN PORTAL FRONTEND DEMO CONNECTION:
Reads available vehicle records from Admin's localStorage key `drivoraDemoDB` (vehicles array) and writes booking requests into its bookings array; it also adds/updates customer records. Both portals must run in the SAME browser profile and SAME origin (same host/port), e.g. localhost:8158/Admin/ and localhost:8158/customer/. Adjust URLs to your folder names.
Admin vehicles with status Available are shown in customer fleet. If Admin DB is not present, fallback sample vehicles appear.
This is browser localStorage demo integration only. It will not sync between different phones/browsers/hosts. Production shared data requires the Node/Express API and MongoDB backend, plus real auth, booking approval workflow, KYC, payments and notifications.
