<div align="center">

# Ali Ashraf

<a href="https://github.com/ao307">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=19&duration=2600&pause=900&color=58A6FF&center=true&vCenter=true&width=800&height=46&lines=Mobile+Software+Engineer;12%2B+apps+live+on+the+App+Store+%26+Google+Play;Flutter+%C2%B7+Native+Android+%C2%B7+AI+in+the+loop" alt="Mobile Software Engineer" />
</a>

<br>

Cairo, Egypt &nbsp;·&nbsp; 50+ projects delivered end to end

<a href="https://linkedin.com/in/ao307">LinkedIn</a>
&nbsp;·&nbsp;
<a href="https://mostaql.com/u/ao307">Mostaql</a>
&nbsp;·&nbsp;
<a href="mailto:aliashrafshahen@gmail.com">Email</a>

</div>

<br>

Flutter is my depth — architecture, offline-first data, real-time features, payments and store releases. I drop to native when the platform demands it — Kotlin on Android, Swift on iOS — for background services, platform channels, anything the framework cannot reach on its own.

I work with AI models as part of the delivery cycle: spec-driven development, agentic coding, AI-assisted review. That is what lets me carry a product past the app itself, into the web and backend around it, without waiting on another team. Comfortable owning a project alone, and equally comfortable inside a cross-functional team.

<br>

## How I build

Every app above is the same shape underneath. The UI never reaches a network
or a database directly — it asks a use case, and the use case asks an
interface. That is what keeps a feature testable, and what lets a screen go
on working with the phone in flight mode.

```mermaid
flowchart LR
    UI["UI<br/>slivers · RTL"] --> BLOC["BLoC<br/>one state per screen"]
    BLOC --> UC["Use case<br/>pure Dart"]
    UC --> REPO["Repository<br/>an interface"]
    REPO --> SRC["REST · Sockets<br/>SQLite · Firebase"]

    classDef p fill:#0969DA22,stroke:#0969DA,stroke-width:2px
    classDef d fill:#8250DF22,stroke:#8250DF,stroke-width:2px
    classDef s fill:#1A7F3722,stroke:#1A7F37,stroke-width:2px
    class UI,BLOC p
    class UC,REPO d
    class SRC s
```

<br>

## Shipped

| App | What it is | Get it |
| :-- | :-- | :-- |
| **Ajirly** | Property rental and reservations — separate apps for owners and renters, with listings, availability calendars, bookings and in-app messaging. | [iOS](https://apps.apple.com/us/app/id6499079101) · [Android](https://play.google.com/store/apps/details?id=com.ao307.ajirly.user.iq) <br> [Provider iOS](https://apps.apple.com/us/app/id6499032520) · [Provider Android](https://play.google.com/store/apps/details?id=com.ao307.ajirly.provider) |
| **Ahjizly** | Travel booking marketplace across Iraq — one Flutter codebase serving three roles: travellers book seats and redeem coupons, agencies publish trips and read finance dashboards, supervisors work inside the same app. | [iOS](https://apps.apple.com/us/app/id6824547698) · [Android](https://play.google.com/store/apps/details?id=com.companyah.ahjizly) |
| **Jayek** | On-demand barber platform — real-time booking and chat over WebSockets, live tracking on Maps, secure in-app payments. | [iOS](https://apps.apple.com/us/app/id6751446398) · [Android](https://play.google.com/store/apps/details?id=com.client.jayek) <br> [Barber iOS](https://apps.apple.com/us/app/id6751446201) · [Barber Android](https://play.google.com/store/apps/details?id=com.ao307.provider.jayek) |
| **Driving Education** | Driving school for women — lesson booking with certified instructors, interactive theory tests, progress tracking. | [iOS](https://apps.apple.com/us/app/id6744862262) · [Android](https://play.google.com/store/apps/details?id=com.ao307.drivingeducation) |
| **Tamen Qalbak** | Islamic lifestyle app — prayer times, audio Quran, Azkar, Qibla compass. Offline-first on SQLite, native Kotlin modules, in-app subscriptions. | [Android](https://play.google.com/store/apps/details?id=com.ao307.qalbk.tamn) |

<details>
<summary><b>What I built in each</b></summary>

<br>

**Ajirly** — Built and maintained the Flutter apps for both the owner and the renter side over a shared core. Reservation flows, property management, ratings, media handling and API integration. Supported production releases on both stores for a multi-app marketplace.

**Ahjizly** — Built the marketplace and the provider back office into a single Flutter codebase with role-based access, rather than shipping a second app. Trip publishing, seat booking, coupons, multi-currency pricing, delegation to supervisors and partners, revenue dashboards and deep linking.

**Jayek** — Built the customer and barber apps. Integrated real-time chat, live maps with background location, Firebase notifications and secure local storage. Implemented booking, service management, navigation and the provider's earnings workflow.

**Driving Education** — Developed the booking, learning, testing and progress-tracking flows. Built accessible UI for beginner learners and instructor-driven learning paths. Published and maintained production builds on Android and iOS.

**Tamen Qalbak** — Clean Architecture with BLoC. SQLite for offline access, native Kotlin modules for FCM and Android system-level operations, plus localization, in-app subscriptions, AdMob and push notifications.

</details>

<br>

## Toolkit

<p>
  <img src="https://cdn.simpleicons.org/flutter/02569B" height="30" alt="Flutter" />&nbsp;&nbsp;
  <img src="https://cdn.simpleicons.org/dart/0175C2" height="30" alt="Dart" />&nbsp;&nbsp;
  <img src="https://cdn.simpleicons.org/kotlin/7F52FF" height="30" alt="Kotlin" />&nbsp;&nbsp;
  <img src="https://cdn.simpleicons.org/swift/F05138" height="30" alt="Swift" />&nbsp;&nbsp;
  <img src="https://cdn.simpleicons.org/androidstudio/3DDC84" height="30" alt="Android Studio" />&nbsp;&nbsp;
  <img src="https://cdn.simpleicons.org/firebase/FFCA28" height="30" alt="Firebase" />&nbsp;&nbsp;
  <img src="https://cdn.simpleicons.org/socketdotio/25C2A0" height="30" alt="Socket.IO" />&nbsp;&nbsp;
  <img src="https://cdn.simpleicons.org/sqlite/003B57" height="30" alt="SQLite" />&nbsp;&nbsp;
  <img src="https://cdn.simpleicons.org/anthropic/D97757" height="30" alt="Claude" />&nbsp;&nbsp;
  <img src="https://cdn.simpleicons.org/googlegemini/8E75B2" height="30" alt="Gemini" />&nbsp;&nbsp;
  <img src="https://cdn.simpleicons.org/git/F05032" height="30" alt="Git" />&nbsp;&nbsp;
  <img src="https://cdn.simpleicons.org/githubactions/2088FF" height="30" alt="GitHub Actions" />&nbsp;&nbsp;
  <img src="https://cdn.simpleicons.org/figma/F24E1E" height="30" alt="Figma" />
</p>

| Area | What I use |
| :-- | :-- |
| **Mobile** | Flutter · Dart · Kotlin · BLoC & Cubit · Provider · GetX · Clean Architecture · SOLID |
| **Real-time & data** | Firebase · Socket.IO · Pusher · Dio & HTTP · RESTful APIs · SQLite · Offline-first · Maps |
| **AI in the delivery loop** | Claude · GPT · Gemini · Agentic coding · Spec-driven development · AI-assisted code review |
| **Delivery** | Git · CI/CD · App Store & Play Console releases · Arabic / English localization · Unit testing |

<br>

## Experience

| Company | Role | When |
| :-- | :-- | :-- |
| **Const-Tech** | Software Engineer · Mobile | Nov 2022 — present |
| **Mostaql** | Senior Software Engineer · Mobile — 50+ freelance projects | Nov 2023 — present |
| **Webtek Digital** | Software Engineer · Mobile | Sep 2022 — Nov 2024 |
| **Orange Digital Center** | Flutter Developer, trainee — hackathon 1st place | Jun 2022 — Sep 2022 |

<br>

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=ao307&hide_border=true&background=00000000&stroke=30363D&ring=58A6FF&fire=58A6FF&currStreakNum=C9D1D9&sideNums=C9D1D9&currStreakLabel=8B949E&sideLabels=8B949E&dates=6E7681" />
  <source media="(prefers-color-scheme: light)" srcset="https://streak-stats.demolab.com?user=ao307&hide_border=true&background=00000000&stroke=D0D7DE&ring=0969DA&fire=0969DA&currStreakNum=1F2328&sideNums=1F2328&currStreakLabel=656D76&sideLabels=656D76&dates=8C959F" />
  <img src="https://streak-stats.demolab.com?user=ao307&hide_border=true" alt="GitHub contribution streak" />
</picture>

</div>
