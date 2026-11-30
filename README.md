# HTC Panda Weather Live Wallpaper

A starter Android Studio project for a weather-reactive live wallpaper.

## What it currently does
- Registers as an Android live wallpaper.
- Retrieves current weather for Melbourne, Australia from Open-Meteo (no API key).
- Refreshes weather at most every 30 minutes while the wallpaper is visible.
- Draws a simple animated panda, HTC wooden hut, sky, rain, sun, clouds and water.
- Switches between rainy, cloudy, sunny and night scenes based on current weather and local time.

## Build and install
1. Install Android Studio (current stable) and Android SDK 35.
2. Open this folder in Android Studio and allow Gradle sync.
3. Build > Build Bundle(s) / APK(s) > Build APK(s).
4. Transfer the APK to the Samsung S24 Ultra and install it.
5. Long-press the home screen > Wallpaper and style > Change wallpapers > Live wallpapers > HTC Panda Weather.

## Important limitations of this first starter
- This is a working project foundation, not a finished polished commercial app or a prebuilt APK.
- The panda and house are drawn with basic vector-like shapes; the supplied panda-cottage artwork is not automatically animated or included as a cut-out asset.
- The first version switches scenes by weather. The requested story actions (running inside, picking up an umbrella, chasing clouds, waving goodbye, talking to the sun, beach stroll) need custom frame-by-frame or skeletal character animation and additional artwork.
- Weather is currently fixed to Melbourne coordinates. Location permission and automatic travel-location support are not implemented.
- Android may limit background network activity; weather is refreshed when the wallpaper is visible.

## Weather source
Open-Meteo current forecast API: https://api.open-meteo.com/
