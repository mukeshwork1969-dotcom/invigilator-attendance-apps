INVIGILATOR ATTENDANCE — PWA PACKAGE

This repository hosts two independent installable PWA wrappers:
- /admin/ — Admin app
- /portal/ — Invigilator Portal

Registration is intentionally excluded and remains on its existing independent link.

Apps Script integration:
- Replace only code.gs in the existing Apps Script project with the separately supplied updated code.gs.
- That change enables ALLOWALL only for page=admin&embed=1 and page=portal&embed=1.
- Normal routes and Register retain their prior frame behaviour.
- Do not replace Backend.gs, DutyAllocation.gs, PdfExport.gs, Admin.html, Portal.html or Register.html.
- Do not run setupDatabase() or change Script Properties, secrets, spreadsheet, or existing deployment URL.

Security: ALLOWALL permits framing of the two embedded routes by other sites; embed=1 is a routing switch, not an origin security boundary. Keep existing authentication and server-side authorization enabled.

GitHub Pages: Settings > Pages > Deploy from a branch > main > /(root). Save and wait for deployment.

The wrappers use network-only service workers. They do not cache authenticated Apps Script pages, login state, or attendance data. Internet is required.

After deployment, test Admin login, Portal login, attendance loading and safe submission, and PDF import/export/preview/download. No Apps Script production deployment is performed by publishing this repository.
