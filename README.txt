Sprint 4 build with updated cursive L&A logo.

SPRINT 3 - LUFUNO & ALUWANI WEDDING CELEBRATION WEBSITE

What is ready now
- Email RSVP to Lufunokevin@gmail.com through FormSubmit
- Redirect to thanks.html after a successful RSVP
- Updated venue: The Valley, Nandoni Riverview, Mutoti, Thohoyandou
- Clear Lufuno & Aluwani logo
- Gift registry and EFT details updated

Important note about Google Sheets
A normal Google Sheet share link cannot receive website form submissions directly.
To record RSVP responses in your Google Sheet as well, you need one small Google Apps Script step.

How to connect your Google Sheet
1. Open your Google Sheet
2. Click Extensions > Apps Script
3. Replace the default code with this:

function doPost(e) {
  const sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();
  const data = JSON.parse(e.postData.contents);
  sheet.appendRow([
    new Date(),
    data.guestName || '',
    data.attendance || '',
    data.submittedAt || '',
    data.source || ''
  ]);
  return ContentService
    .createTextOutput(JSON.stringify({result: 'success'}))
    .setMimeType(ContentService.MimeType.JSON);
}

4. Click Deploy > New deployment
5. Choose type: Web app
6. Execute as: Me
7. Who has access: Anyone
8. Deploy and copy the Web app URL
9. Open assets/js/script.js in this website build
10. Replace GOOGLE_SHEET_WEB_APP_URL = '' with your Web app URL
11. Upload the site again

After that
- RSVP submissions will still email you
- RSVP submissions will also be written into your Google Sheet

Files to upload
Upload the full folder contents to your host, not just one file.
