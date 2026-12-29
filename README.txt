====================================================
CINE TV - Android TV WebView Wrapper Project
Target URL: https://cine.kalibonco.qzz.io/
====================================================

TANDAAN:
Source project package ito — hindi pa naka-compile na .apk.
May dalawang paraan para ma-convert ito sa ready-to-install
na app-debug.apk:

----------------------------------------------------
PARAAN 1: PINAKAMADALI (Walang Android Studio — Gamit ang GitHub)
----------------------------------------------------
1. I-extract (unzip) ang CineTV-Android-Project.zip sa Windows PC mo.
2. Gumawa o mag-sign in sa libreng account sa https://github.com
3. Gumawa ng bagong repository (hal. "cine-tv-apk", Private o Public).
4. I-upload ang LAHAT ng laman sa loob ng folder na "CineTV/"
   (dapat nasa pinaka-root ng repo ang app/, gradle/, settings.gradle.kts,
   build.gradle.kts, gradle.properties, at .github/workflows/build-apk.yml).

   * TIP sa Windows browser upload:
     Kung hindi naisama ang hidden folder na ".github", pindutin sa GitHub:
     "Add file" -> "Create new file", i-type bilang filename:
     .github/workflows/build-apk.yml
     at i-copy-paste ang laman ng build-apk.yml mula sa extracted folder,
     tapos i-click ang "Commit changes".

5. Pumunta sa tab na "Actions" sa repository mo.
   Kapag natapos ang workflow na "Build Cine TV APK" (karaniwang 2-4 min),
   may lalabas na green checkmark.
   (Kung hindi kusang tumakbo, i-click ang "Build Cine TV APK" -> "Run workflow".)
6. I-click ang completed run -> sa ilalim ng "Artifacts", i-download ang
   "Cine-TV-APK" (zip file ito na may laman na app-debug.apk).

----------------------------------------------------
PARAAN 2: LOCAL BUILD (Android Studio sa Windows PC)
----------------------------------------------------
1. I-extract ang ZIP at buksan ang folder na "CineTV" sa Android Studio
   (File -> Open -> piliin ang CineTV folder).
2. Hintaying matapos ang Gradle sync.
3. Sa top menu, buksan ang Build -> Build Bundle(s) / APK(s) -> Build APK(s)
   (o Generate App Bundles or APKs -> Generate APKs sa newer versions).
4. Makikita ang compiled file sa:
   CineTV\app\build\outputs\apk\debug\app-debug.apk

----------------------------------------------------
PAG-INSTALL SA ANDROID TV
----------------------------------------------------
1. I-copy ang app-debug.apk sa USB flash drive o ipadala gamit ang
   "Send Files to TV" app.
2. Buksan ang APK gamit ang file manager sa Android TV.
3. Kung hihingi ng permission, i-enable ang "Install unknown apps"
   para sa file manager na gamit mo.
4. Pagka-install, lilitaw ang "Cine" banner tile sa Android TV app row.

----------------------------------------------------
TIPS AT MGA PAALALA
----------------------------------------------------
- Gumamit ng air mouse, wireless mouse, o phone touchpad remote kung
  hindi tumutugon nang maayos ang standard TV remote D-pad sa player.
- Kung magbago ang URL ng site balang araw, i-edit lang ang startUrl at
  allowedHost sa app/src/main/java/com/cinewrapper/tv/MainActivity.kt
  tapos i-rebuild ang APK.
- Kasama sa wrapper ang: fullscreen HTML5 video, screen wake lock,
  pop-up ad window blocker, external main-frame redirect blocker,
  custom launcher icon, at 320x180 Android TV banner.
