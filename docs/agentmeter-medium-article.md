<!--
MEDIUM PUBLISHING NOTES

Recommended title:
I built a tiny desk display to track my AI coding limits

Recommended subtitle:
What began as a two-day ESP32 experiment became an encrypted Bluetooth device, a native macOS app, and a tool I now use every day.

Canonical URL:
https://prabhavalabs.com/blog/building-agentmeter

Recommended Medium topics:
ESP32, macOS, Bluetooth, AI Coding, Open Source

Featured image:
File: public/images/blog/agentmeter/agentmeter-desk-hero-900.webp
Public URL: https://prabhavalabs.com/images/blog/agentmeter/agentmeter-desk-hero-900.webp

Before publishing:
1. Upload each image manually if Medium does not preserve it during paste.
2. Keep each caption directly below its image.
3. Set the canonical URL in Medium's Advanced Settings.
4. Check that the title and subtitle are not repeated in the story body.
5. Preview on desktop and mobile before publishing.
-->

# I built a tiny desk display to track my AI coding limits

*What began as a two-day ESP32 experiment became an encrypted Bluetooth device, a native macOS app, and a tool I now use every day.*

<!-- IMAGE 1: FEATURED IMAGE
Source file: public/images/blog/agentmeter/agentmeter-desk-hero-900.webp
Use this as the Medium featured image and place it here at the start of the article.
-->

![AgentMeter showing live Codex, Claude, and Cursor usage on a small AMOLED screen](https://prabhavalabs.com/images/blog/agentmeter/agentmeter-desk-hero-900.webp)

*AgentMeter shows live Codex, Claude, and Cursor usage on a compact ESP32 touchscreen built for the desk.*

The first version of AgentMeter existed because I was tired of one small interruption.

When I am deep in a coding session, I sometimes want to know how much of an AI tool I have used and when its allowance resets. The answer is available, but it usually means opening a menu, checking a terminal command, or visiting an account page. Multiply that by Codex, Claude, Gemini, and Cursor, and a simple check starts pulling me away from the work.

I did not need another dashboard on my screen. I wanted the information beside my keyboard, where a glance would be enough.

That idea became AgentMeter, a 2.16-inch touchscreen that displays live usage for the AI coding tools I use. Getting the first numbers onto the screen took roughly two days. Making the device dependable enough to leave running on my desk took me much further into firmware, Bluetooth, macOS development, and background services than I expected.

## The idea started with two open-source projects

I came across [Clawdmeter](https://github.com/HermannBjorgvin/Clawdmeter), which put Claude usage on an ESP32 display. Around the same time, I was already using [CodexBar](https://github.com/steipete/CodexBar) on my Mac. CodexBar knew how to collect usage from several coding assistants. Clawdmeter showed that those numbers could have a physical home.

The combination felt obvious once I saw it. I wanted a version that could support all the tools I use, with settings I could change from the Mac instead of rebuilding the firmware every time.

I searched Amazon Germany and found the Waveshare ESP32-S3-Touch-AMOLED-2.16 for EUR 39.35. It already had Bluetooth, Wi-Fi, capacitive touch, USB-C, power management, buttons, a speaker, and an enclosure. The 480 by 480 AMOLED screen looked large enough to read from my chair without taking over the desk.

So I ordered it.

There was no roadmap. I did not know whether the final result would become a real daily tool. I only wanted to find out whether I could move those usage numbers off my Mac and onto the little screen.

## The two-day prototype was the easy part

CodexBar made the first build practical. I wrote a small background service that collected the relevant usage data, reduced it to what the display needed, and sent it to the ESP32 over Bluetooth.

The first time the screen showed my actual Codex and Claude usage, the idea immediately made sense. The display sat next to my keyboard, updated on its own, and answered the question that had started the project.

Then I began using it.

That exposed everything the prototype was missing. I wanted to choose which assistants appeared on the screen. I wanted brightness, rotation, sleep, alerts, and an always-on option. The device needed to report whether it was connected and powered over USB. Changes made on the touchscreen needed to reach the Mac, while changes made on the Mac needed to return to the device.

The one-way Bluetooth message that worked for a demonstration was too limited for daily use.

Bluetooth headphones gave me a useful model. The hardware can operate as a device, while a companion application identifies it, reports its health, and exposes its settings. AgentMeter needed a similar relationship with the Mac.

The background script gradually became a proper local system.

## A small screen connected to three pieces of software

AgentMeter now has separate responsibilities on the Mac and the ESP32. Keeping those boundaries clear made the project easier to reason about and kept sensitive data away from the device.

<!-- IMAGE 2: ARCHITECTURE
Source file: public/images/blog/agentmeter/agentmeter-architecture.webp
Place after the opening paragraph of this section.
-->

![AgentMeter architecture connecting AI coding providers, CodexBar, the local bridge, macOS app, and ESP32 display](https://prabhavalabs.com/images/blog/agentmeter/agentmeter-architecture.webp)

*Usage stays on the Mac, passes through the local AgentMeter bridge, and reaches the ESP32 over encrypted Bluetooth LE or USB.*

The Mac handles provider authentication, usage collection, normalization, local history, and the Bluetooth connection. A native app talks to that bridge through a private Unix socket. The ESP32 handles the screen, touch navigation, countdowns, alerts, and display preferences.

This arrangement means the device never needs the credentials for Codex, Claude, Gemini, or Cursor. The snapshot sent to the ESP32 is capped at 4096 bytes and contains only what the display needs: provider names, percentages, reset times, quota labels, display settings, and short event identifiers.

It does not contain prompts, source code, file paths, repository names, account identifiers, email addresses, raw provider responses, or billing details.

I also did not want provider helper processes running all day. When AgentMeter needs fresh data, the bridge starts a short-lived CodexBar service on the loopback interface, fetches one authenticated dashboard document, validates it, and stops the supervised process.

Usage data can disappear temporarily even when nothing is wrong. A provider may return a valid percentage during one refresh and omit it during the next. AgentMeter does not turn a missing value into zero, and it does not pretend an old reading is live. Recent data can remain visible for a limited time, but the interface marks it as delayed.

That distinction sounds small until you depend on the number.

## Bluetooth took longer than the display

Sending a short JSON document over Bluetooth LE was straightforward. Keeping the connection reliable through Mac sleep, device resets, partial writes, lost bonds, and reconnection was not.

The ESP32 advertises a private GATT service. Its snapshot, settings, status, and telemetry characteristics require an encrypted, bonded connection. Larger messages are split into ordered frames because they do not fit into a single BLE write.

The firmware collects those frames outside the Bluetooth callback, checks their order and size, rebuilds the candidate document, and validates the result. Only then does it acknowledge the update. If the acknowledgement does not arrive, the host retries the complete message and reconnects after a link error.

That acknowledgement fixed an assumption I made early in the project. A successful BLE write only proves that the bytes reached the Bluetooth stack. It does not prove that the ESP32 received every fragment or accepted the finished document.

USB serial helped me separate display problems from Bluetooth problems. It accepts the same snapshot format, so I could test the data model and interface before pairing was stable. I still keep USB as a recovery and diagnostic path.

The lesson was fairly ordinary: the first successful transfer is the beginning of communication work, not the end of it.

## Designing for 480 by 480 pixels

A 2.16-inch screen gives every layout decision away. Text that looks slightly crowded on a desktop monitor becomes unreadable on the device. Small differences in spacing, hierarchy, and contrast are obvious when the display is sitting at arm's length.

AgentMeter can show between one and eight providers. The overview changes its grid according to how many are visible. One provider gets a large focused card. Four fit into a two by two layout. Larger sets remain scrollable.

Each card shows the most useful quota window, its percentage, the reset countdown, and the current data state. Touching a card opens the other windows reported by that provider. Claude, for example, may expose a session window, weekly usage, and model-specific limits with different reset times.

<!-- IMAGE 3: PHYSICAL DETAIL VIEW
Source file: public/images/blog/agentmeter/device-codex-detail.jpg
Place here after explaining the touchscreen interface.
-->

![Physical AgentMeter displaying Codex weekly usage and reset times](https://prabhavalabs.com/images/blog/agentmeter/device-codex-detail.jpg)

*The Codex detail view shows multiple usage windows and advances each reset countdown locally between Mac updates.*

The countdowns run on the device. Sending a Bluetooth update every second just to move a timer would waste work on both sides. The firmware receives the reset timestamp once and advances the visible countdown itself.

The AMOLED screen also affected the defaults. AgentMeter starts at moderate brightness, can dim or turn off after inactivity, and shifts its content by one pixel over time. An always-on mode is available, but the user has to choose it.

I tested the first physical unit with a 30-minute animated-display soak. It completed 46,800 display flushes at an average of 527 microseconds. Free heap stayed stable, and the device produced no reset, watchdog, or firmware error.

That test could not tell me whether the text looked right from my chair or whether the enclosure felt warm. I still had to sit in front of it and use it.

## The Mac app became useful without the hardware

The original background service did its job, but it was invisible. When something went wrong, I had no friendly way to see whether the bridge was healthy, understand a Bluetooth problem, select a display, or change its settings.

I replaced that setup with a native Swift 6 and SwiftUI application. It has no third-party Swift dependencies. The app handles discovery, signal and power telemetry, provider order, display controls, local usage history, and sanitized diagnostics.

<!-- IMAGE 4: MACOS OVERVIEW
Source file: public/images/blog/agentmeter/macos-overview-connected.png
Place after introducing the native app.
-->

![AgentMeter macOS overview showing device status, a local usage graph, and provider cards](https://prabhavalabs.com/images/blog/agentmeter/macos-overview-connected.png)

*The macOS overview combines live device state, local usage history, and the current windows reported by each coding tool.*

The history view stores bounded, downsampled percentages for up to 30 days. If the bridge was offline, the chart leaves a gap. Drawing a smooth line across missing time would look nicer, but it would invent a reading that does not exist.

The menu-bar interface ended up becoming the part of the app I use most often. I can inspect a provider without opening the main window, expand its quota windows, and see whether the device is connected. Closing the window removes the Dock icon while collection and synchronization continue in the background.

Then people asked for AgentMeter without AgentMeter.

They liked the Mac usage monitor but did not necessarily want to buy the physical display. That request led to desktop widgets and a standalone mode that turns Bluetooth synchronization off while leaving collection, charts, the menu bar, and widgets running.

<!-- IMAGE 5: DESKTOP WIDGET
Source file: public/images/blog/agentmeter/macos-widget-dashboard.png
Place after the paragraph about widgets and standalone mode.
-->

![AgentMeter desktop dashboard widget showing recent usage for Codex, Claude, and Cursor](https://prabhavalabs.com/images/blog/agentmeter/macos-widget-dashboard.png)

*The Dashboard widget keeps provider allowances and recent usage visible even when no physical display is connected.*

That was an unexpected turn. I began with a piece of hardware because I wanted information outside my computer. The companion app eventually became useful enough to stand on its own.

## Where AI coding assistants helped

I used AI coding assistants throughout the project. They helped me explore unfamiliar hardware APIs, compare implementation options, write tests, and move between Python, C++, Swift, and SwiftUI faster than I could have on my own.

They did not decide what AgentMeter should become.

The difficult decisions came from using the object and noticing where it felt dishonest or inconvenient. Should a missing reading appear as zero? No. Should a configured current limit be displayed as measured power consumption? Also no. Should opening the Mac app create another collector and another Bluetooth connection? It should share the existing bridge instead.

Generated code can get a feature onto the screen quickly. It cannot tell me whether the feature belongs there, whether a number can be trusted, or whether the device behaves well after the Mac wakes from sleep for the twentieth time.

I still had to understand each boundary, reproduce failures, test the physical unit, and decide when the result made sense. That gap between producing code and building a dependable object contained most of the real work.

## The details that made me trust it

Looking back, keeping the first version narrow was one of the better decisions I made. The two-day build answered one question: was the physical usage display useful? It did not need polished settings or a native companion app to prove that.

Most of the product emerged later, while I was using it. Revisioned settings, stale-data labels, connection health, bounded history, and Bluetooth acknowledgements were not part of the original idea. I added them at the points where I stopped trusting the device or found myself working around it.

That changed how I think about hardware interfaces. If a sensor cannot measure a value, the screen should say that it is unavailable. If data is old, it should look old. A neat dashboard is not useful when it quietly makes things up.

The smallest details often required the most judgment. A reset countdown, a missing percentage, or a narrow menu-bar scroll area can sound trivial in a project plan. In daily use, those details decide whether the tool feels calm or irritating.

## Building one yourself

AgentMeter is open source under the MIT License. The [GitHub repository](https://github.com/prabhavalabs/agentmeter) contains the ESP32 firmware, Python bridge, native macOS app, versioned schemas, hardware guide, protocol documentation, fixtures, and setup instructions.

The supported hardware is the exact Waveshare ESP32-S3-Touch-AMOLED-2.16 model. The current Mac build targets Apple silicon and macOS 14 or later. You will also need a data-capable USB-C cable and CodexBar configured for the providers you use.

I still want to improve the stand, make the provider adapter boundary easier to extend, and eventually support more hosts and display boards. I would rather document each board after testing it than claim compatibility because another product has a similar screen size.

For now, AgentMeter does what I originally wanted. It sits beside my keyboard, stays quiet, and tells me what I need to know without asking me to leave the code I am working on.

That is enough reason for it to keep its place on my desk.

---

*AgentMeter is built in the open by [Nipun Theekshana](https://github.com/nipuntheekshana) under [Prabhava Labs](https://github.com/prabhavalabs). The complete technical case study is available on the [Prabhava Labs blog](https://prabhavalabs.com/blog/building-agentmeter/).*

<!--
END-OF-ARTICLE CHECKLIST

Recommended publication tags:
- ESP32
- macOS
- Bluetooth
- AI Coding
- Open Source

Suggested social preview line:
I wanted one glance at my AI coding limits, so I built a tiny ESP32 display. The two-day prototype was easy. Making it dependable changed the whole project.

Remember to set this canonical URL before publishing:
https://prabhavalabs.com/blog/building-agentmeter
-->
