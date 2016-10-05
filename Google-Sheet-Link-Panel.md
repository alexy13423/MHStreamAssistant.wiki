

![Google Sheet Link Panel](https://i.gyazo.com/6db80bc28fc744d2e6bec3b40c1a287c.png)

This page explains how to use the Google Sheet Link to allow viewers to see the queue itself!

**Start Sheets Service:** Clicking this button, if it's your first time using it, will open a page in your browser, asking you to give permission to MHStreamAssistant to access your Google Account. This is to allow the program write access to the Google Sheet that you provide the ID to.

**Spreadsheet ID:** This is the ID for the Google Sheet that the bot will write to.

The ID for the spreadsheet is the string of characters found after the /d tag in the URL for the spreadsheet:
![Spreadsheet ID Example](https://i.gyazo.com/545800576a1fa4178e09fd2365a88cb5.png)

After starting the service, paste in that string into this text box, and press **Get Sheet**. If a sheet is found, the program will notify you that the sheet has been found, and the queue will be printed to that sheet!

From there, viewers can use the !list command to obtain the link to the sheet.

**Important Note:** Make sure that the sheet is set to viewable by anyone that has a link! The Sheets API can't set this by default, so you have to set this yourself.

![Sharable Link button.](https://i.gyazo.com/1964497f26513adedd6b169196bedd3d.png)