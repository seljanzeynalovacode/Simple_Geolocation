# Location to Google Maps (BOM Geolocation Web App)
A simple browser-based tool that retrieves your device's GPS coordinates and opens them directly in Google Maps.

🚀 Features

Get your current latitude and longitude with one click
Opens your exact location in Google Maps via a direct link
Clean, responsive UI built with Bootstrap 5
Error handling for denied permissions or unsupported browsers

🛠️ How to Use

Open index.html in any modern browser
Click "Get Coordinates"
Allow location access when prompted
Once coordinates appear, click "Open in Google Maps"


📁 File Structure
index.html      # Main application file (HTML + CSS(Bootstrap) + JS, all-in-one)
README.md       # This file

## ⚠️ Why the Location May Be Inaccurate
The coordinates shown can differ from your real physical location for several reasons:
1. Wi-Fi / IP-Based Positioning (Most Common Cause)
When GPS is unavailable or weak (e.g., indoors), browsers fall back to Wi-Fi triangulation or IP geolocation. These methods are far less precise — accuracy can range from a few hundred meters to several kilometers off.
2. No Direct GPS Access in Browsers
Browsers do not access the device GPS chip directly with full precision. The navigator.geolocation API returns the best available location source, which may not be GPS at all.
3. Indoor / Signal-Blocked Environments
Inside buildings, GPS signals are weak or blocked entirely. The browser then relies on nearby Wi-Fi networks or cell towers, which have lower accuracy.
4. VPN or Proxy Usage
If you're using a VPN, your apparent IP location may point to the VPN server's location, which could be in a completely different city or country.
5. Stale Cached Location
Some browsers cache the last known location and return it instead of acquiring a fresh one, especially if the user previously granted permission.
6. No enableHighAccuracy Option Set
This app does not pass { enableHighAccuracy: true } to the geolocation call. Enabling this option requests the most precise GPS fix available, at the cost of slightly more battery and time.

 ## More accurate version:
navigator.geolocation.getCurrentPosition(successFn, errorFn, {
  enableHighAccuracy: true,
  timeout: 10000,
  maximumAge: 0
});
 git clone: https://github.com/seljanzeynalovacode/Simple_Geolocation.git

Note: Geolocation requires the page to be served over HTTPS in most modern browsers. It may not work when opening the file directly from disk (file://) in some browsers.
