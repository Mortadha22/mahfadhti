Capacitor Online Setup for محفظتي
==================================

1. Deploy the updated `index.html` to your online host (e.g. Netlify).
2. Edit `capacitor.config.json` and replace `https://YOUR-SITE-NAME.netlify.app` with your real live HTTPS URL.
3. Run in terminal inside `mahfoudhti_capacitor_online`:
     npm install
     npx cap sync android
     npx cap open android
4. Build the APK in Android Studio (Build -> Build Bundle(s) / APK(s) -> Build APK(s)).
