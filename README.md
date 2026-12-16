Fursuit Pattern Studio 1.1.0
==============================

The app take your real life tape measurement then it build a shell body suit that fit your real life size. Then you can customize it and export it into pattern papers.

START
  Double-click "Fursuit Studio.exe". The first start on a computer prepares the body model
  (about 1 minute); after that it starts in a few seconds.

NEEDS
  Windows 10 or 11, 64-bit. The Microsoft Edge WebView2 Runtime (already on Windows 11 and on
  most Windows 10 PCs; if the app says it is missing, install the "Evergreen" runtime from
  https://developer.microsoft.com/microsoft-edge/webview2/ ). No Python, no internet needed.

MOVING TO ANOTHER COMPUTER
  Copy the whole "Fursuit Pattern Studio" folder (a USB stick works). Your projects, printer
  calibrations and exports are inside it (user_data\ and exports\), so they move along.
  Re-calibrate the printer on the new computer (Print step > Printer calibration).

WHERE THINGS ARE
  user_data\projects\   your saved projects (.fursuit)
  exports\              PDFs and other exports
  user_data\logs\       studio.log (send it along if something goes wrong)
  User Guide.html       the user guide (also the Guide button in the app; change it with Edit guide)
  app\docs\STUDIO_GUIDE.md   quick reference of every setting
  licenses\             licences of the software inside
  If this folder cannot be written to (e.g. under Program Files), the app keeps your data in
  %LOCALAPPDATA%\Fursuit Pattern Studio instead.

UNINSTALL
  Delete the folder.

The app is made to fit a real human body size, but make sure to do a muslin mock-up test first
before you do any fur cutting.
