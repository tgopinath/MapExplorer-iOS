# Map Explorer for iPhone

A native SwiftUI shell (WKWebView, iOS 17+) around the live web app at https://india-map-explorer-two.vercel.app, generated from the
[Kolam iOS shell template](https://github.com/tgopinath/kolam-design-system/tree/main/ios/shell-template).
Inside this app the page switches to Apple's Human Interface Guidelines look (Kolam iOS kit: large titles,
Liquid Glass tab bar, back + centred title, sheets, haptics); in Safari or any other browser it keeps its Kolam look.
Web app source: https://github.com/tgopinath/india-map-explorer

The app is light-only (as on the web). The navigation bar keeps the read-aloud, voice (EN / Tamil) and More buttons; the icon is drawn from the Gaju mascot.

<img src="screenshots/home.jpg" width="200" alt="Home"> <img src="screenshots/explore.jpg" width="200" alt="Explore"> <img src="screenshots/districts.jpg" width="200" alt="Districts"> <img src="screenshots/puzzle.jpg" width="200" alt="Puzzle"> <img src="screenshots/quiz.jpg" width="200" alt="Quiz">

## Run it

```sh
xcodebuild -project MapExplorer.xcodeproj -scheme MapExplorer \
  -destination 'platform=iOS Simulator,name=iPhone 17 Pro' -derivedDataPath build CODE_SIGNING_ALLOWED=NO build
```

Then install `build/Build/Products/Debug-iphonesimulator/MapExplorer.app` with `xcrun simctl install booted …`.
Debug builds accept `-KolamStartURL "<url>"` (open another route) and `-KolamJS "<line>"` (run one line of
JavaScript after the first load) on `simctl launch`, for screenshots.
Installing on other people's iPhones needs TestFlight or the App Store (Apple Developer Program).
