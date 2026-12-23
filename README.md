<p align="center"><img src="assets/icon.png" width="160" alt="Canopy icon"></p>

# Canopy

*A voice-controlled cockpit companion for Elite Dangerous: Odyssey.* Formerly Cockpit Radio.

> **© 2026 Noble Irish. All rights reserved.** Free to download and play. The code and content may not be copied, modified or redistributed. See [LICENSE](LICENSE).

Canopy puts three extra displays around your view and a two-voice crew at your command. Say **"Computer, …"** for the screens and **"E.D., …"** to fly the ship.

- **Cockpit Radio:** music on the right (SoundCloud, Spotify, YouTube Music, local files) that changes playlist when you jump, enter supercruise, dock, mine or come under fire.
- **Viewscreen:** YouTube on the left, plus Inara galaxy searches from your current system, exobiology pictures for the planet you're on, and voice-dictated chat with a spell check before sending.
- **E.D., ship control by voice:** supercruise ("engage"), hyperspace ("warp"), autopilot, landing gear, hardpoints, subsystem targeting and a self-destruct sequence with confirmation.
- **Combat:** red alert, Predator (bounty hunter) mode, a live target readout with shields and hull, and a skull emblem with a one-liner for every kill.
- **The look:** HUD colour themes for every activity, Christmas lights and a New Year countdown, and a pre-flight launcher that starts your tools in order.

Music sources: **SoundCloud**, **Spotify**, **YouTube Music**, **internet radio** (thousands of FM and online stations) and **local files** (MP3, FLAC, WAV, OGG, Opus, M4A, AAC; WMA, AIFF, APE and more with the optional format pack), plus playlist files (.m3u, .pls). **Velrian**, the music of Canopy's maker, comes built in and plays with no account.

E.D. hears what's playing and comments by genre, finds a genre on request (*"E.D., play some rock"*), and in a cargo ship talks trucking: *what are we hauling today?* Canopy's own voice can be any voice installed in Windows, with speed and pitch.

**The cockpit console:** Cockpit Radio is a console in Elite amber (cover art in a round progress dial, a volume gauge, a waveform scrubber, hex keys) and the viewscreen sits between two instrument columns; Classic is in Systems → COCKPIT LINK → PANEL FRAMES. **ED Atmospheres:** works with CMDR Killer Tofu's [ED Atmospheres](https://edatmospheres.com/#downloads) (planet atmospheres, weather and terrain): Canopy starts its Climate Helper when Elite runs, shows its state in Systems, and checks his site for updates: UPDATE ED ATMOSPHERES fetches the new build, checks it against his published SHA-256 and opens his setup. **Pre-flight** starts crew apps minimised, and on Steam launches Elite through Steam so you don't retype your login. **Black holes:** carries CMDR FEEDMEWEED's EDBF (Elite Dangerous Blackhole Fix) unchanged with its licence, installs and switches it from Systems, and finds the nearest black hole (also in Explore, beside planets with air). The **black hole tuner** gives every EDBF setting a slider (visible from distance, size, colour, jets, bloom, particles), live in flight, for all black holes or just one. **Flick through stations** with ‹ › beside the station name, a random station with its shuffle key, or *"Computer, next station"*; free TV has a channel bar with channel up/down, random channel, pause, mute and volume. **VR status:** VR is still in testing and isn't working yet (Elite is still crashing in VR). Use Desktop mode for now. **VR by voice**: *"Canopy, bring the radio closer"*, *"make the TV bigger"*, saved layouts, a glass menu in front of you or on your wrist, *"Canopy, pick"* to click where you look, and glowing hologram frames behind the panels. Tap a wrist in VR for a panel on that hand (viewscreen menu on the left, Cockpit Radio and Preflight on the right), and see EDCoPilot and SrvSurvey mirrored live in the cockpit. **Free TV** on the viewscreen: around 300 free, ad-supported live channels (classic movies, westerns, sci-fi, docs, kids, news, sports, music), from official free-TV networks only. *"Computer, TV guide"*, *"watch classic movies"*, *"next channel"*. In a cargo ship E.D. prices the hold at each market, calls out the profit on every sale, reads other commanders' chat like a CB radio and has a trucker's wit for interdictions.

It only *reads* the journal files the game writes for third-party tools. Nothing in the game is modified or injected.


## The manual

- **In the cockpit:** say *"Computer, help"*, *"E.D., manual"*, or *"help"*, or press the **?** button on the viewscreen. The crew manual opens on the viewscreen, with every instruction and command in 13 sections and a search box.
  - *"Help with combat"* or *"manual music"* jumps straight to that section.
  - *"Next section"* and *"previous section"* page through it.
  - *"Close the manual"* (or Esc) shuts it.
- **On paper:** **Canopy Manual.pdf** sits next to Canopy.exe in the Canopy folder. The **OPEN PDF** button in the manual opens it.

Both come from the same file (`src/renderer/manual-data.js`). After editing it, `npm run manual` rebuilds the PDF.

## Install

1. Download **Canopy-Setup-x.y.z.exe** from the [latest release](https://github.com/nobleirish/canopy/releases/latest) and run it. Windows SmartScreen may warn because the app isn't code-signed: choose **More info → Run anyway**.
2. Pick where to install it (it installs just for you, no admin rights needed). It adds **Canopy** to the desktop and the Start menu, and an uninstaller in Windows' Apps list. Coming from the zip version? Your settings carry over; you can delete the old folder.
   From then on Canopy **updates itself**: it checks this GitHub page when it starts and every six hours, downloads a new version in the background and installs it when you close Canopy (or now, from pre-flight).
3. Run Elite in **Borderless** (or windowed) mode so the panel can sit on top. Exclusive fullscreen will cover it.

## First flight

1. Press the **⌄** button to expand the panel.
2. **LIBRARY** tab: paste a link and press ADD.
   - SoundCloud: a track, a set (`soundcloud.com/artist/sets/name`) or a profile.
   - YouTube Music: any `music.youtube.com/playlist?list=…` link (regular YouTube playlists work too).
   - Spotify: any `open.spotify.com/playlist/…` link, or **SPOTIFY ⇣** to import all your playlists.
   - **FOLDER +** adds a folder of your own tracks; **M3U +** adds a playlist file from another player; **RADIO +** finds an internet radio station.
   - WMA, AIFF and other formats: **Systems → Music files → GET FORMAT PACK** (FFmpeg, downloaded once).
3. **FLIGHT MODES** tab: pick a playlist for each mode. A mode left on "keep current" leaves the music alone. After a hyperspace jump, music returns to whatever played before it.
4. Make several **presets** (Exploration run, Combat zone, Mining trip…) and switch between them.

The panel remembers the last playlist and where you were in it.

## Glass display and cockpit link

The panel is built to feel like part of the ship rather than an extra window.

- **Glass tint** (SYSTEMS → DISPLAY): 0% is clear glass and you see space behind it. Up to 92% is a solid screen. Text keeps a dark outline so it stays readable over bright planets.
- **Idle fade:** after a few seconds the panel fades to a faint ghost. It wakes when you hover over it, a new track starts (a scan line sweeps across like an incoming transmission), your flight mode changes, or you use a hotkey. Set *Idle visibility* to 100% to turn fading off.
- **Three layouts:** *Slim strip* (a thin bar with the track and controls), *Compact* and *Expanded* (library and settings). Use `Ctrl+Alt+M` to cycle or the ▭ button. YouTube needs its player shown at full size, so YouTube sources always use Compact.
- **Your HUD colours:** if you've recoloured your HUD (via `GraphicsConfigurationOverride.xml`, or tools that edit it), the panel uses the same colour matrix and matches your cockpit.
- **Right-hand panel:** open your ship's internal (right) panel in game and this display powers up: brighter and more solid while you look at it.
- **Maps and scanners:** the panel hides in the galaxy map, system map, orrery, FSS, surface scanner and codex, then comes back.
- **Ship effects:**
  - Signal static while jumping through witchspace.
  - A red alert edge in combat.
  - A glitch when you take hull damage or are interdicted.
  - A blackout flicker when shields collapse.
  - A flicker when overheating.
  - Dimmed systems in silent running.
  - Green phosphor in night vision.
  You can turn these off.

Put the panel in Borderless mode on the right side of your view, set the glass low, and press `Ctrl+Alt+L` to lock it. Clicks then pass through to the game, and hovering still wakes it.

## Desktop or VR, themes and glass

When Canopy starts, the launcher asks how you're flying: **Desktop** (the panels as windows on your monitors, as before) or **VR** (the panels inside the headset, round the cockpit). Pick a theme there too, and tick *Remember my choice* to skip it next time. `Canopy.exe --vr` or `--desktop` skips the launcher (that's what Steam's launch options will use).

**Themes:** Elite, Code Rain, Christmas, Nebula, Black Hole, Hex Neon, The Fatherhood and The Fuel Rats. Any of them can take your own colour: pick one in the launcher (colour picker or hex code), or say *"Computer, theme colour hot pink"* or *"Computer, hex zero zero E five F F"*. Shields stay blue and danger stays red whatever the colour.

**Glass:** *"Computer, glass mode"* makes the panels see-through; *"solid mode"* makes them opaque. *"Clearer"* and *"darker"* step through clear, light, medium, heavy and solid, or say *"glass tint 40 percent"*.

> VR mode is still in testing and isn't working yet: Elite is still crashing in VR. Use Desktop mode for now.

**VR mode** puts the viewscreen 45° to your left, the radio 45° to your right, ship status on the dash below Elite's panels and a one-line glance strip on the canopy frame. Look at a panel and it grows to full size; look away and it shrinks. Say *"Computer, recentre panels"* after you move your seat, *"bring it closer"* / *"push it back"* / *"bigger"* / *"smaller"* for the panel you're looking at, and *"hide panels"* / *"show panels"* for all of them. It works with any headset SteamVR runs, but **Elite has to be running through SteamVR** (Quest and Rift owners: start Elite from SteamVR, not the Oculus app on its own).

**VR hands:** point a controller at a panel and a glowing flight-suit fingertip, a thin HUD beam and an Elite-style targeting reticle show where you're aiming, in your theme's colour. Pull the trigger to click, or poke the panel with the controller tip; the thumbstick scrolls. Hold grip on a panel to grab it and move it anywhere; grip + thumbstick up/down resizes it, or grab it with both hands and pull apart or push together. Panels stay where you leave them (*"Computer, reset panels"* puts them back). **Ctrl+Alt+H** hides every panel, and pressing it again brings them all back and forces them back into the game.

**Canopy on your Quest:** say *"Computer, Quest link on"*. The viewscreen shows an address on your home Wi-Fi and a 6-digit PIN. Open the address in the Quest's browser, accept the one-time certificate warning, and type the PIN. The Quest gets a remote for the radio, themes and glass tint, and **Enter VR** puts the radio, ship status and Canopy panels round you in deep space (grip a panel to move it). It only answers on your home network, needs the PIN, and *"Quest link off"* disconnects every headset. Windows asks once whether Canopy may use private networks: allow it.

**Click both sticks:** say *"Computer, set up stick buttons"*, then press a button on one stick and one on the other. From then on: tap both to talk without saying "Computer", hold both for a second to show or hide the panels, hold for three seconds to recentre. Canopy only reads the buttons; the game still gets every press.

## Science officer

Arrive at a star or approach a planet or moon and the crew gives you one short, real fact about it, using the numbers from your own scan: the star's temperature, mass and age, a moon's gravity, temperature, air and make-up, why black holes bend starlight, what a neutron jet actually is. With a dry joke and, now and then, a nod to old sci-fi films. Ask any time: *"Computer, tell me about this star"*, *"what is this planet"*, *"science fact"*. *"Science officer off"* mutes it; *"movie quotes off"* keeps the facts and drops the film nods.

## Explore menu

The compass button on the viewscreen (or *"Computer, explore"*) puts every finder on one screen as buttons: **planets with air**, **Guardian sites**, **Thargoid sites**, **lore sites**, **fleet carriers** (missing ones marked), **settlements**, **tech brokers**, **Jameson Memorial**, **where to buy the Rhino**, **an SRV** or **a Scorpion**, **nearest neutron star**, and a **neutron route** box with quick picks (Colonia, Sagittarius A*, Beagle Point, Jackson's Lighthouse, Explorer's Anchorage, Sol, Shinrarta Dezhra, the Eagle Nebula). Voice commands still work.

**Lore sites** (*"Computer, find lore sites"*): the nearest places with a story from the [Galactic Encyclopedia of Commanders](https://edastro.com/gec/): Guardian ruin fields, Project Dynasty, megaship wrecks, memorials, tourist beacons, historic bases and deep-space outposts, each with its story.

**Shopping and services** (2.18): *"Computer, find tech brokers"* (Human and Guardian), *"Jameson Memorial"* (Pilots Federation HQ, Shinrarta Dezhra, permit needed), *"where can I buy the Rhino"* (stations selling the Mk II Large Planetary Vehicle Hangar), *"where can I buy an SRV"* (Planetary Vehicle Hangar, Scarab included) and *"where can I buy a Scorpion"* (stations don't publish which SRVs they stock, so Canopy lists military ports with vehicle hangars, the usual place).

**Search from anywhere**: the SEARCH FROM box at the top of Explore, or *"Computer, search from Colonia"*, makes every search start from that system instead of where you are. BACK TO HERE (or *"set location here"*) puts it back.

## Guardian and Thargoid sites

*"Computer, find Guardian sites"* or *"find Thargoid sites"* lists the nearest ones you can land at, from [Spansh](https://spansh.co.uk/): from Inti, the nearest Thargoid site is HR 1358 AB 9 e (108 ly) and the nearest Guardian site is HIP 22460 10 b (321 ly). The nearest is copied for the galaxy map. When your own scans pick up Guardian or Thargoid signals, the science officer tells you.

## Neutron highway

*"Computer, plot a neutron route to Colonia"* (or Sagittarius A*, Beagle Point, Jackson's Lighthouse, Explorer's Anchorage, or any system) plots a route through neutron stars with [Spansh](https://spansh.co.uk/plotter), using your ship's jump range from the journal. From Inti to Colonia that's about 224 jumps instead of 441. The first waypoint is copied for the galaxy map; as you arrive at each one, E.D. says what's next and copies it. *"Next waypoint"*, *"nearest neutron star"*, *"show the neutron route"*, *"cancel neutron route"*. The route card on the viewscreen marks the neutron stars; click any waypoint to copy it.

## Canopy Skies

Canopy's own weather layer, drawn over the game: snow and sleet streaming past, flakes and raindrops on the canopy glass, fog banks, lightning, ash and blowing dust, tinted by the planet's air. It follows your altitude from Elite, strongest near the ground and gone in supercruise, and needs no graphics mod. Settings → Planet weather; *"Computer, skies off"* / *"skies on"*. Elite must be in borderless or windowed mode.

## Atmosphere finder

*"Computer, find landable atmosphere planets"* (or *"where can I see clouds"*) lists the nearest landable worlds with a thin atmosphere, the only places with clouds and exobiology, from [Spansh](https://spansh.co.uk/) (with [EDSM](https://www.edsm.net/) as the fallback). The nearest system is copied for the galaxy map; if it's a long supercruise, a quicker one is suggested and copied instead. Click any row to copy its system. When you jump into a system that has one, or your scan finds one, the science officer says so.

## Planet weather: clouds, storms, aurora, snow

**Since Elite's 4.5 update EDworld no longer draws clouds.** For planet visuals, use the **EDCAS client** ([edcas.de](https://edcas.de/client)): its shader mods add planet clouds, ground fog, wind-blown dust, ground tint and detail, and canopy frost. Canopy gets it for you from **pre-flight → GET IT**, checks its SHA-256 against the one published on edcas.de, keeps it updated, and starts it in the pre-flight line-up. First time in EDCAS, with Elite closed: **Settings → Game Graphics**, set the game folder, then **Shader Mods → Install**, and switch on the effects you want. Keep EDCAS running while you play. Canopy won't install EDworld over EDCAS's shader mods.

The EDworld notes below are kept for when it is fixed.

Canopy can install **EDworld** (by arturbac, free, MIT licence) for real volumetric clouds, cyclones, auroras and snow on worlds with an atmosphere. **Settings → Planet weather → INSTALL** (with Elite closed). It finds the game folder for Steam, Frontier and Epic, and a graphics mod already there (EDHM, ReShade, EDVR) keeps working behind it. **UNINSTALL** puts the folder back as it was.

| Say | Does |
|---|---|
| *"Computer, clear skies"* · *"fair weather"* · *"overcast"* · *"storms"* · *"hazy"* | Sky presets |
| *"Computer, more clouds"* / *"less clouds"* | Cloud amount (live) |
| *"Computer, match the planets"* (on by default) | Each atmospheric world gets its own weather: snowstorms on icy worlds, geomagnetic storms with bright aurora on metal worlds, clear or cloudy skies on rocky ones, haze on volcanic ones |
| *"Computer, living weather on"* | Calm spells, building fronts, storms that roll through and clear; the crew calls each change |
| *"Computer, aurora storm"* / *"aurora auto"* / *"aurora off"* | Night-side auroras (auto = each planet's own field) |
| *"Computer, let it snow"* / *"heavy snow"* / *"snow off"* | Snowfall |
| *"Computer, how's the weather"* | Reads out the current sky |

Airless moons get no weather: EDworld draws on the game's own atmosphere layer. Cloud amount, storms, aurora and snow change within a second or two. Cloud cover, wind and quality apply the next time Elite starts. Canopy Quest has a **Planet weather** panel above you in VR and on the flat remote.

## Viewscreen: YouTube on the left, by voice

A second cockpit display for watching YouTube while you fly. Open it with the screen button on the radio panel or `Ctrl+Alt+Y`. It starts on the left of your view and shares the glass, idle fade, HUD colours and ship effects. Witchspace static even washes over the video.

**Hands-free:** just say **"YouTube"** followed by what you want, for example *"YouTube, Thargoid war documentary"*. Or say *"YouTube"*, wait for the two-tone chime, then *"space ambient"*. Any subject without a command word is played straight away. The app only reacts when the wake word comes *first*, so "I saw it on YouTube" won't set it off. Use headphones so a video saying "YouTube" can't wake it. You can switch to "Viewscreen" or "Computer" as the wake word, or turn hands-free off, in gear → Voice.

**Push to talk:** press `Ctrl+Alt+V` (or the mic button), speak, and stop. You can start talking straight away. It works out when you've finished, or you can press again to stop. If your PC has more than one microphone (headset, webcam, VR headset), pick yours in **gear → Microphone**, then press **TEST MIC**: it shows the level as you speak and the exact words it heard. While you talk, video and music volume dip so the mic hears you. Speech is recognised **on your PC** by Whisper. Nothing you say is sent online. The first use downloads the voice engine once (about 75 MB; a 40 MB *Fast* option is in viewscreen settings).

Things you can say:

| Say | Does |
|---|---|
| "play *anything*" | Searches YouTube and plays the top result |
| "play *anything* playlist" | Finds and plays a playlist |
| "search *anything*" | Shows 10 numbered results |
| "channel 3" / "play number 3" / "the second one" | Plays that result from the channel directory |
| "next page" · "more channels" · "page 3" · "previous page" | Another 10 channels. After channel 10, auto-play carries on into the next page |
| "save this" · "show saved" · "remove this" | Your **logged transmissions**: keep videos to come back to (up to 50) |
| "resume" · "resume the last video" | Picks up the last video where you left it, even after a restart |
| "pause" · "resume" · "next" · "previous" | Video if one is playing, otherwise your music |
| "skip ahead 30 seconds" · "rewind a minute" · "restart" | Moves through the video |
| "volume up" · "mute" · "unmute" | Video volume |
| "make it bigger" · "smaller" · "hide the screen" | Viewscreen size and visibility |
| "pause the music" · "next song" · "play my combat playlist" | Controls the music |

You can also type into the bar at the bottom: a search, a pasted YouTube link, or any command above.

**YouTube search key (one time, free).** Searching needs your own YouTube Data API key. Pasted links work without one.
1. Go to <https://console.cloud.google.com/> and create a project.
2. Find **YouTube Data API v3** and press **Enable**.
3. Go to **Credentials → Create credentials → API key**. Optionally restrict it to the YouTube Data API.
4. Paste the key into **viewscreen settings (gear) → YouTube search key**.

The free quota allows roughly **100 searches a day**.

**True colour:** the video always shows in its real colours. The panel's HUD colour, scanlines, night-vision and silent-running tints only touch the frame and bars, never the picture.

**The signal follows where you are,** just like a real comms link:

| Where you are | Signal | Picture |
|---|---|---|
| On foot on a planet | 1–2 bars | Fuzzy and washed out, with drop-outs that cut the picture and sound for a moment |
| In the SRV, or gliding in through atmosphere | 2 bars | Light noise |
| Flying above a surface, or landed | 3 bars | Clean |
| Supercruise | 4 bars | A faint band drifts through. Now and then the ship hands off to a new relay beacon ("RELAY HANDOFF · BEACON K42-317") with a blip |
| Fuel scooping | 2 bars | The star floods the screen: bright, flickering, red edge, **HEAT WARNING** and an alarm. Overheating turns it into **HEAT CRITICAL** |
| Deep space, docked, or on foot inside a station | 5 bars | Clean. The readout shows **LOCAL NET · station** when docked |
| Witchspace | none | A **NO TRANSMISSION** comms terminal in your cockpit's HUD colour, until you arrive |

**Hits knock it offline.** Taking hull damage, losing shields, being shot, or being knocked out of supercruise (an emergency drop or interdiction) flashes the screen red. Then the feed cuts to a **SIGNAL PROCESSOR FAULT · COMMS ARRAY REBOOTING** terminal with a progress bar. About five seconds later it's back with "SIGNAL RESTORED". For 20 seconds after a reboot, further hits only flicker the screen, so long fights stay watchable.

**Ship systems feel.** Both panels boot with a short system log. They show a channel banner when switching ("CH 02", "SUPERCRUISE"). A **signal meter** and **relay** readout ("RELAY · COLONIA", "LOCAL NET · <station>" when docked) sit in the viewscreen's top bar. A faint holographic sweep crosses the panels now and then. The music panel shows carrier-wave bars over the artwork (a real spectrum for your own files).

**Ship sounds,** all generated by the app, at a level you choose:
- A comms chime when the wake word is heard.
- An acknowledge tone or a deny buzz after a command.
- Static between channels.
- Power-down and power-up whines.
- A low witchspace hiss during jumps.
- A three-note lock-on at arrival.

Only one panel plays them at a time, so they never double up.

**Signal effects** (gear → *Signal effects*; also on the radio panel → SYSTEMS). Each can be switched off:
- **Channel flick:** the screen collapses to a bright line, crackles and comes back. This happens when a new video starts and when you enter or leave supercruise.
- **Supercruise distortion:** now and then the picture tears, rolls or flickers.
- **Hyperspace:** the picture goes fuzzy and washed out (and the sound thins) for the whole jump. When you arrive at the next star the signal locks back in, showing **RELAY ACQUIRED · system name**. The screen reads **NO CARRIER · WITCHSPACE** during the jump.
- **Banners** for what's happening around the ship: DOCKING GRANTED · PAD 07, DOCKED · station, APPROACHING body, TOUCHDOWN, LIFTOFF, SUIT COMMS when you step out.
- **Interdiction:** the feed jams (heavy distortion and a red **SIGNAL JAMMED**) while you're being interdicted.
- **Power:** the screen powers off if your ship is destroyed and boots back up when you respawn or load in.
- **Strength:** Subtle, Medium or Strong. The music panel always runs at about half strength so it stays readable. **Preview** buttons let you try each effect without flying.

**Linked to the cockpit:**
- Music pauses while a video plays and comes back when it stops.
- Video is held in combat and resumes when it's over.
- Opening your **left-hand** ship panel powers the viewscreen up.
- It hides on the galaxy and system maps along with the radio.
- Each of these can be turned off in viewscreen settings.

**VoiceAttack, EDCoPilot or Stream Deck.** Anything that can run a command can drive the viewscreen. For example, in VoiceAttack: *Other → Windows → Run an application* with `curl.exe` and these arguments:

```
-X POST -H "X-Cockpit: 1" --data "play elite dangerous exploration guide" http://127.0.0.1:8888/api/command
```

The text is any phrase from the table above. Requests must be `POST` with the `X-Cockpit` header, so websites you visit can't send commands to it.

## The brief

Each Canopy update brings fresh Elite Dangerous news, plus a short item on what's new in Canopy itself. A new brief is offered once: E.D. asks **"Commander, there is a new brief. Would you like to hear it?"** and a **yes** (no wake word needed) reads just the stories you haven't heard; **not now** and it won't ask again. **"Computer, news"** plays the whole brief any time; **"Computer, upgrades"** (or "patch notes", "new features") plays what's new in Canopy. Untick "Ask me when there's a new brief" in the viewscreen settings → VOICE to stop being asked.

The news lives in `src/news.json` and ships with each Canopy update. Items have an id (each is offered once), a date range, and can carry a countdown to a date on the commander's own clock that switches to an "after" message once it passes. The item marked `"canopy": true` is the what's-new item.

## The quiz: easy, normal, legacy or live fire

**LEGACY** (*"Computer, legacy quiz"*): ten from 54 hard questions for veterans. HARD now mixes them in.

Elite Dangerous trivia. Say **"Computer, quiz"** and choose a difficulty (or say "Computer, easy quiz", "normal quiz", "hard quiz"):

| | Strike limit | E.D. roasts you | Your ship |
|---|---|---|---|
| **Easy** | none | no | safe; play anywhere, even docked |
| **Normal** | 4 strikes before the end of the set = game over | yes, from 2 strikes | safe |
| **Hard** | 4 strikes before the end of the set arms the **self-destruct** | yes | at stake: terms and conditions first, E.D. ship control on, in space |

**E.D. reads every question aloud:** "Question 3. What does FSD stand for? Is it A, Frame Shift Drive? Is it B, …? Or is it C, …?", with any roast in front of it. Answer once it has finished (the mic ignores E.D.'s own voice), or click any time. Say **"repeat"** to hear the question again. Once the self-destruct is armed the reads get quicker. E.D. only speaks if its voice is on (E.D. · SHIP CONTROL → speak replies).

Everything below about terms, the countdown and the hand-over applies to **Hard** only.


- **Terms first, every game:** a warning screen names your ship and its rebuy. Nothing starts until you say **"I accept"** (or click). "Decline" walks away.
- **The set:** 10 questions from a bank of 235, with adult humour (ships and makers, ranks, engineers and their bribes, rare goods, docking, community slang, Odyssey on foot, fleet carriers, Powerplay, Thargoids and Guardians, Elite history back to 1984). Canopy remembers what you've been asked, even after a restart, and works through the whole bank before any question comes round again. Three answers per question in quiz-show lozenges: say **A, B or C**, "alpha/bravo/charlie", "option two", or the answer itself (no wake word while the quiz is up). Your choice locks in orange, then the reveal: a right-answer sting, or the buzzer.
- **Two strikes and E.D. turns on you:** from the second wrong answer it roasts you out loud and on screen ("You call yourself a Commander?", "I'm warming up the escape pod. Just for me."), and it gets worse during the countdown.
- **Four strikes before the set is finished:** the self-destruct arms, with the klaxon and the countdown on the radio panel. You have **60 seconds to get 3 more right**. Do it and the sequence aborts. There's no quitting once armed.
- **Fail:** at zero E.D. opens your right panel, and "abort" is refused because you agreed to the terms. The final press, Ship › Functions › Self Destruct, is yours to honour: Elite has no key for self-destruct, and Canopy won't click through menus blind. If you press it, the game logs it and the screens play the explosion.

## Comms: text chat by voice

Talk to commanders nearby or across the galaxy without typing. Say the message, check it on the viewscreen, then send it.

- **Live, in Elite's comms panel:** open the comms panel and Canopy starts listening (the viewscreen shows **COMMS LIVE**). Say **"message"** and your words are typed straight into the chat box as you speak, phrase by phrase; say **"send"** and it's sent. No "Computer" needed. "Message wing …", "message local …", "message system …" and "message squadron …" pick the channel first; otherwise it goes to the tab that's open. **"Scratch that"** removes the last phrase, **"cancel"** the whole message. Words the spell checker doubts are underlined on the strip. Canopy only types while the comms panel is open (it checks before every phrase), because the same keys in the cockpit would fly the ship. Turn it off under viewscreen settings → VOICE.
- **From the cockpit, with a spell check first:** "Computer, message local: anyone selling tritium?", "message system …", "send to wing …", "message squadron …", "message commander Jameson: see you at the CG", "reply thanks for the help".
- **Check it:** the composer shows your words in an editable box. Misspelled words are listed with suggested fixes (click to fix, ＋ to add a word to the dictionary, or right-click in the box), plus the exact line that will be typed, e.g. `/sy Anyone selling tritium near Sol?`. Elite terms like o7, CMDR and FSD are already in the dictionary.
- **Send it:** press SEND (Ctrl+Enter) or say **"Computer, send it"**. Nothing is sent without that. "Cancel", "clear" and "add …" also work, and anything else you say while it's open is added to the message.
- **How it's sent:** Canopy brings Elite to the front, opens chat with your Quick Comms key (Enter by default), types the line with Elite's channel prefix (`/l` local, `/sy` system, `/w` wing, `/s` squadron, `/d <name>` direct, `/r` reply) and presses Enter. It won't type while a map or menu is open, and stops if Elite loses focus.
- **Incoming:** messages from other commanders (from the journal) pop up on the viewscreen; click one to reply directly.

## Exobiology pictures

Land on, approach or target a planet with life, and the viewscreen shows a picture of every genus on it: what you're looking for on the ground.

- **What it knows:** the FSS gives the number of biological signals; mapping with the DSS probes names the genera; sampling (`ScanOrganic`) adds the species and colour, Log/Sample/Analyse progress, and the colony range to move before the next sample. Mapped planets are remembered between flights.
- **By voice:** "Computer, exobiology", "what's on this planet", "show the alien vegetation"; "Computer, hide exobiology". Clicking a picture opens its ed-dsn.net page.
- **Setting:** Systems → EXOBIOLOGY PICTURES (pop up automatically, or only when asked).
- **Pictures:** loaded live from the [ed-dsn.net exobiological flora](https://ed-dsn.net/en/exobiological-flora/), contributed by CMDRs of the Artemis Biological Survey. They aren't copied into this app or repository.

## Inara galaxy search

Inara opens on the viewscreen, with searches that start from **the star system your ship is in** (taken from the journal, so it follows every jump).

- **Open it:** say **"Computer, Inara"**, or click the ringed-planet button at the top of the viewscreen. The menu has Search nearest, Nearest stations, Trade routes, Commodities, Components trading, Outfitting search, Material traders, Engineers, Blueprints & upgrades, Components, Experimental effects, Synthesis, Ships, Modules & equipment and Technology broker.
- **By voice:** "Computer, nearest material trader", "trade routes", "commodity prices", "outfitting search", "where can I buy a ship", "nearest stations", "what's near me", "engineers", "blueprints", "tech broker". Say "Inara" first for ships, modules and components ("Computer, Inara modules") so they don't clash with the ship screen.
- **Close it:** "Computer, close Inara" or "back to YouTube". A video that was playing carries on.
- **FROM box:** type another system to search from there; clear it to follow your ship again.
- Inara's forms open with your system filled in; choose filters and press Search. ↗ opens the page in your web browser. Inara runs sandboxed: it can't reach the app, and links to other sites open in your browser.

## Pre-flight: one button starts everything

**New in 2.22: updates before you fly.** The top of pre-flight lists Canopy, SrvSurvey and EDCoPilot with their versions and an **UPDATE** button when there's something new, plus **UPDATE ALL**. Canopy updates itself from this GitHub page (in the background; it installs when you close Canopy, or now with RESTART & UPDATE). SrvSurvey updates through the Microsoft Store or from its own GitHub releases. EDCoPilot updates through its own launcher. Say *"Computer, check for updates"* or *"update everything"*.

When Canopy opens, the pre-flight terminal opens with it. Press **BEGIN PRE-FLIGHT** (or Enter) and it brings your crew online one program at a time, so your PC isn't hit by everything at once:

| Order | Program | Waits after it starts |
|---|---|---|
| 1 | EDCoPilot | 10 s |
| 2 | VoiceAttack | 6 s |
| 3 | SrvSurvey | 5 s |
| last | Elite Dangerous | (you press the button) |

How it works:

- **Minimised.** Crew programs start on the taskbar, not in front of Canopy; windows that open late are tucked away once. Turn it off in ⚙ Configure → START CREW APPS MINIMISED.
- **Already running?** Any program that's already open is marked ALREADY ONLINE and skipped.
- **Each program is checked.** Pre-flight waits until the program's process actually appears, then waits its settle time before starting the next one. If a program doesn't appear within 60 to 90 s, it shows NO RESPONSE and moves on.
- **Elite comes last.** When the crew is up, the button turns into **▶ PRESS TO LAUNCH ELITE DANGEROUS**.
  - Steam installs: it starts Elite through Steam (`steam://rungameid/359320`), so Steam signs the Frontier launcher in and you don't retype your login. To skip the Play button too, set Elite's launch options in Steam once (right-click Elite Dangerous → Properties → Launch Options): `/autorun /autoquit /edo`.
  - Frontier installs: it runs `EDLaunch.exe /autorun /autoquit /edo`, which goes straight into Odyssey without you pressing Play in the launcher.
  - Epic: point it at your Elite desktop shortcut.
- **When Elite is running,** the window says o7 and closes itself. EDCoPilot also announces "All systems nominal".
- **⚙ Configure** lets you:
  - turn programs on or off
  - browse to a program that wasn't found
  - change settle times
  - reorder the list with ▲▼
  - add any other program (EDDiscovery, a HOTAS tool, OBS…)
  - pick the Elite launcher and its arguments
  - **Open pre-flight when Canopy starts** (on by default)
  - **Launch Elite automatically when all systems are online** (a 5 s countdown you can still stop)
- **Reopen it** at any time with the rocket button on the music panel's top bar.

Tip: make Canopy your one desktop shortcut. Double-click it, press Enter, then press Enter again when the launch button lights up.

## Christmas lights

Both screens (the radio and the viewscreen) get an animated pine garland, with baubles in the corners and fairy lights woven through that twinkle and flash little sparkles. If you'd rather have something lighter, a plain string of bulbs is also an option.

- **When:** automatically from 1 December to 6 January, or set it always on or off in Systems → **CHRISTMAS LIGHTS**.
- **Light colours:** multicolour, warm white, blue, red, green, gold, purple and pink, or ice white, chosen in Systems → **LIGHT COLOURS**.
- **Decoration:** pine garland with baubles and lights, or just the string of lights.
- **By voice:** say *"E.D., blue Christmas lights"* (any of the colours), or *"E.D., Christmas lights off"*.

## New Year countdown

- **Turning it on:** say *"E.D., New Year countdown"* or set Systems → **NEW YEAR COUNTDOWN**. It also comes on by itself from 26 December.
- **What you see:** a countdown to midnight on the viewscreen (top left) and the radio, using your PC's clock. It shows the in-game year, so 2027 is NEW YEAR 3313.
- **At midnight:** the last ten seconds count down big on both screens, then fireworks fill them with **HAPPY NEW YEAR**. E.D. wishes you a happy new year through EDCoPilot.
- **More orders:** *"E.D., how long until New Year"* tells you the time left. *"E.D., fireworks"* (or the TEST button) sets them off now.
- **Christmas lights by voice:** any festive word works (*Christmas*, *Xmas*, *season*, *festive*), even when the speech recogniser mishears "Christmas". Plain *"lights"* is always the ship's lights.

## HUD colour studio

Open it from **Systems → HUD COLOUR STUDIO**, or say *"E.D., open the HUD studio"*. It uses the same 3×3 colour matrix as the arkku.com and newp.io editors (out = R×MatrixRed + G×MatrixGreen + B×MatrixBlue).

**Themes**
- **Built-in themes:** Default (Frontier orange), Exploration (ice blue), Mining (prospector green), Predator (hunter red), Dashboard (white light), Deep space violet and Imperial gold.
- **Your own:** press **NEW** or **DUPLICATE**, or just move a slider on a built-in theme (you get your own copy, so the built-ins never change).
- **Importing from the web editors:** paste the three `<MatrixRed>`/`<MatrixGreen>`/`<MatrixBlue>` lines (or nine numbers) and press **IMPORT**. **COPY XML** copies a theme back out.
- **The preview:** a mock cockpit shows the HUD orange, shields blue, hostile red, friendly green, the bounty yellow and white text, all recoloured live. Tick *show Frontier default* to compare. Because it's one matrix for everything, a theme that turns orange blue also changes the hostile red. The preview shows that before you fly with it.

**In the game.** Elite only reads its HUD colours when it starts, so the game uses one theme per session:
- **Choosing it:** pick it under *In-game cockpit HUD*, then press **APPLY TO GAME**, or say *"E.D., set the HUD to mining"*.
- **What gets written:** only the colour block of `GraphicsConfigurationOverride.xml`. Your other graphics settings stay as they are.
- **Your original file:** a backup is made the first time, and **RESTORE MY ORIGINAL FILE** puts it back.
- **Pre-flight:** it writes your chosen game theme just before it launches Elite. You can turn that off.

**On Canopy's own panels** (radio, viewscreen, pre-flight, the studio), colours change live as you fly. Each flight mode gets its own theme: exploring, supercruise, hyperspace, combat, mining, docking, docked and on foot, plus one for Predator mode. Turn *change colour with flight mode* off and the panels go back to matching the game's HUD.

## Lock on and fire

**Lock on.** Say *"E.D., lock on"*. E.D. selects whatever is in front of you; if nothing is, it takes the highest threat. In Predator mode, any new lock also runs the **targeting sequence**:
1. **ACQUIRING:** a hex frame spins down and its three nodes fly in along their lines.
2. **FOCUS:** the brackets snap in.
3. **TRACKING:** the reticle hunts around the contact and settles onto it.
4. **ZOOM:** a lens opens on the contact, counting up to ×8.
5. **TARGET LOCKED:** the triangle slams into the centre, and the pilot, ship and wanted status come up.

**Fire.**
- *"E.D., open fire"* or *"fire"* holds the primary trigger for 1.5 seconds.
- *"fire at will"* holds it for 4 seconds.
- *"fire missiles"* uses the secondary trigger.
- *"alpha strike"* or *"fire everything"* uses both triggers together.

E.D. puts the hardpoints out first if needed (and switches to combat mode). On screen, the triangle flashes white with shock rings on every shot.

**E.D. won't fire on a clean ship.** It tells you firing would be a crime. Say *"fire anyway"* if you mean it.

**Where the animation plays.** It plays on the viewscreen. On the viewscreen it's a small reticle at the top, with the pilot's name to its right. A larger version can also play over the middle of the game (off by default). The overlay needs Elite in **borderless** or **windowed** mode, because a fullscreen game draws over everything. To turn that over-the-game overlay on, set `predator.overlay` to `true` in the config. Aiming itself is down to you, or to gimballed and turreted weapons, which track your locked target on their own. Canopy can't see where ships are on screen, and auto-aiming would be cheating.

## Skull emblem and kill one-liners

Destroy a ship and a weathered-metal skull-and-crossbones emblem slams onto the viewscreen: a blur-to-impact hit with a screen shake, an octagon shockwave, a glint across the metal and rising embers. Then **TARGET DESTROYED** and a one-liner type out underneath ("Scratch one Python.", "Rebuy screen incoming.", "48,500 credits. Pleasure doing business."), with the ship, the bounty and your Predator-mode tally. E.D. says the line out loud. A small version shows on the radio.

- **Kills it reacts to:** bounties (`Bounty`), combat zone kills (`FactionKillBond`) and commanders (`PVPKill`). Lines never repeat back to back, and ones that need a pilot name or a reward only appear when the game gives one.
- **Heavy weapons:** firing missiles, torpedoes or plasma flashes the cyan emblem with TORPEDO AWAY, MISSILES AWAY or PLASMA AWAY: for E.D. fire orders, and for the joystick or gamepad button bound to that trigger, when the hardpoints are out and those weapons are fitted.
- **Settings:** Systems → RED ALERT · PREDATOR MODE → **SKULL EMBLEM** (kills plus secondary fire, kills plus primary, kills plus both, kills only, off) and **E.D. SAYS A ONE-LINER AFTER EACH KILL**. TEST, or say **"E.D., show the skull"**.
- **Limit:** mouse and keyboard fire are invisible to other apps, and Elite doesn't log weapon fire, so only joystick/gamepad buttons and E.D. orders can trigger the heavy-weapons flash. Kills always work.
- The emblem artwork was supplied by Noble Irish.

## Self-destruct

E.D. makes sure you mean it:
1. **"E.D., self-destruct"**: E.D. tells you what you'll lose: the ship by name, the cargo, unsold exploration and bio data, and the rebuy in credits. Then it asks *"Are you sure, Commander?"*. Say **"yes"**. E.D. listens for your answer, so you don't need to say "E.D." first.
2. **"Authorisation omega one"**: the second confirmation. Set your own code in Systems. Two wrong tries cancel the sequence.
3. **The countdown:** 30 seconds by default (10, 20 or 60 in Systems). The klaxon sounds, hazard stripes and a giant countdown cover the screens, and E.D. calls out the time and the last five seconds.
4. **At zero:** E.D. opens the right panel. **The final press is yours: Ship › Functions › Self Destruct.** Elite has no key for self-destruct, so nothing happens to the ship unless you press it. If you do, the game logs it, and the screens flash white, burn out and show SHIP LOST · o7.

**"E.D., abort self-destruct"** (or just "abort") stops it at any point. It's locked out while docked.

## Status report and enemy targeting

**Status report** (since 2.26 it replaces the separate ship systems window). Say *"E.D., status report"* or *"Computer, status report"*, press **Ctrl+Alt+S**, or use the ship button on the viewscreen. The viewscreen shows your own ship, and E.D. reads it out:
- **Ship:** hull, shields, fuel, and anything damaged.
- **Cargo:** each commodity and how many tonnes, how full the hold is, with **STOLEN** and **MISSION** cargo marked. *"E.D., cargo"* or *"what are we carrying"* shows just the hold.
- **Missions:** most urgent first, with time left, the job, the destination station and system, what it needs and the reward. Under two hours is red and **URGENT**, under twelve is amber, and missions that have run out of time sit at the bottom. *"E.D., missions"* shows just the board. Missions accepted before Canopy started are picked up from your older journals.

*"E.D., damage report"* reads out what's hurt, and *"Computer, close the report"* hides it.

**Enemy subsystems.** These need a target locked and fully scanned:
- **Target one subsystem:** *"E.D., target their power plant"*, *"aim for the thrusters"*, *"target their FSD"*, *"knock out their weapons"*, *"target the power distributor / life support / sensors / fuel tank / cargo hatch"*. E.D. steps through the target's subsystems one tap at a time, all the way round. Big ships carry 13 or more, often with several of the same weapon, so a repeated name doesn't make it stop early. It reads the game's log straight after each tap so it never skips past a module. If the ship has no such subsystem, E.D. lists the ones it does have.
- **List them all:** *"E.D., scan their modules"* goes round every subsystem once and reads out which are damaged.

**Target card.** Outside Predator mode, *"E.D., show target"* (or *"who is that"*) reads out your locked target, and a wanted or hostile one gets the hostile card on the viewscreen. In Predator mode the full card comes up on the viewscreen. It shows:
- **Shields** as a four-segment bar.
- **Hull.**
- **The subsystem you're aiming at**, with its health.
- **Every other subsystem seen so far.**

Each hit flashes the bar, and the lost chunk stays white for a moment before draining away. When shields collapse, the bar shatters and **SHIELDS DOWN** stamps across the card. While shields recharge, the bar pulses.

**How the shield bar stays live.** The game only writes the target's health when you lock on or change subsystem, not as it takes damage. So during a fight (hardpoints out, or Predator mode) Canopy taps *next subsystem* then *previous subsystem* every 2.5 seconds. That gets a fresh reading without changing what you're aiming at.
- **When it runs:** only while Elite is the active window, no panel or map is open, and you have a subsystem targeted. Target one ("E.D., target their power plant") to start it.
- **Freshness:** the card shows **● LIVE** while readings are fresh, and the age of the last scan otherwise.
- **Keys needed:** *Cycle next subsystem* and *Cycle previous subsystem* must have keyboard keys in Elite's controls.

## Red alert and Predator mode

**New in 2.23:** The Fuel Rats theme, in black, white and fuel amber, with their crest on the viewscreen and a rescue-run intro (*"Computer, Fuel Rats theme"*). **New in 2.25:** Hostile scan. When a scan shows a wanted, enemy or hostile ship, the viewscreen strobes red and blue, a target card shows the ship (with its picture where Canopy has one), and E.D. says who it is. One-press buttons for weapons and modules; Canopy never arms, locks or fires by itself. **New in 2.26:** The science officer, rewritten: hundreds of lines that don't repeat, quieter on the neutron highway, black holes and wormholes, anomalies, Thargoids, stations, settlements and jokes about the ships you scan, all in E.D.'s one voice. Coming up to a station, a docking terminal types out on the viewscreen with what to say: *"E.D., dock"*. And *"E.D., status report"* shows your own ship, cargo and missions on the viewscreen, replacing the separate ship systems window. Your ship drawings project as holograms: your own ship comes online at login, and scanned ships build up behind their cards. Lock a Thargoid and the viewscreen glitches with a WARNING · ALIEN VESSEL · UNKNOWN SPECIES alarm, and E.D. tells you if your loadout can take it on.

**New in 2.24:** the Elite theme opens with the cockpit powering up and Canopy's own emblem, and there's a history of the game from 1984 (*"Computer, Elite history"*) and of each community: *"Computer, Fuel Rats history"* or *"Fatherhood history"*.

**New in 2.22:** Canopy comes as an installer and updates itself, and pre-flight updates SrvSurvey and EDCoPilot too, one click each, before you launch Elite.

**New in 2.21:** The Fatherhood theme, for the squadron, with their crest on the viewscreen and a ten-second animated intro (*"Computer, Fatherhood theme"*).

**New in 2.20:** in Predator mode the viewscreen blacks out everything but the fight (first attacker, lock threat, aim points, fire, and the target's name, wanted status and health), and kills come with a snobby eulogy for the pilot.

**New in 2.19:** Predator switches itself on when you're shot at or interdicted (screens, music and callouts only: Canopy presses no keys for it), with a command panel on the left of the viewscreen (lock threat; aim for shields, armour, thrusters, power plant, FSD, weapons, distributor; fire; defences; pips) and Halo-style kill streaks: DOUBLE KILL, TRIPLE KILL, OVERKILL and beyond, sprees and PAYBACK, as animated medals on the skull.

**Red alert** goes off by itself when the ship takes a beating:
- **Shields down:** your shields collapse.
- **Big hull hit:** the hull drops 15% or more in one go, or falls below 50%.
- **Canopy breach:** the canopy cracks.

When it goes off, both screens go to **ALERT · CONDITION: RED**. They flash neon red and blue, show the reason, your shield state, hull % and the hostile's name, and the klaxon sounds. After five seconds it settles into a flashing frame and banner, so you can still fly and watch. It clears itself once your shields are back and nothing has hit you for 20 seconds. Docking, jumping out or dying also clear it.

To control it:
- **Stop it now:** say *"E.D., stand down"*.
- **Raise it yourself:** say *"E.D., red alert"*.
- **Settings:** Systems → **RED ALERT · PREDATOR MODE** has the on/off switch, klaxon and volume, and a TEST button.

**Predator mode** is for bounty hunting. Turn it on with *"E.D., predator mode"* (or *"bounty hunter mode"*) or the button in Systems. It:
- **Readies the ship:** combat mode, hardpoints out, and power set to 2 pips systems, 4 weapons.
- **Changes the music:** switches the radio to your combat playlist for the whole hunt.
- **Turns the HUD red:** both screens, with a strip showing **CMDR name · ship type · ship name · ship ID** and your kills and bounty total.
- **Shows your locked target:** the viewscreen gets a **target card** with the pilot's name, ship, rank, faction, a flashing WANTED badge, bounty, and live shield and hull bars. With nothing locked, it scans for prey.
- **Marks each kill:** **TARGET ELIMINATED +285,000 CR**, and E.D. says the total.

More predator orders:
- *"E.D., who is that"* reads the target out.
- *"E.D., how many kills"* gives the tally.
- *"E.D., stand down"* ends the hunt and reads the final count.

## E.D.: fly the ship by voice

Canopy listens for two wake words, so each command goes to one place only:

- **"Computer…"** controls the viewscreen. This used to be "YouTube"; you can change it in viewscreen settings.
- **"E.D.…"** (said as two letters, "ee-dee") gives the ship an order.

Say it in one breath ("E.D., engage supercruise") or in two ("E.D.." … "jump").

| Say | E.D. does |
|---|---|
| E.D., engage (or engage supercruise) | Retracts the hardpoints, raises the landing gear and closes the cargo scoop if needed. Waits out a mass lock or the drive's cooldown. Then engages the frame shift drive. |
| E.D., warp (or go to warp / jump) | The same preparation. If nothing is targeted, targets the next system on your plotted route first. |
| E.D., plot my next course | Targets the next system on your route. With no route plotted, opens the galaxy map. |
| E.D., drop out / cancel the jump | Exits supercruise / stops the drive charging |
| E.D., deploy weapons / weapons cold | Hardpoints out (switching from analysis to combat mode first) or back in |
| E.D., launch collectors / fire a prospector | Selects your limpet fire group, opens the cargo scoop for collectors, then fires |
| E.D., request docking | Uses the left panel's Contacts tab to request docking, then reads the station's answer (granted, pad number or denied) |
| E.D., autopilot / take us in | Flies you to the destination you've targeted (a station or planet in this system). It checks your supercruise assist module is fitted and switched on. From normal space it stows everything and engages supercruise first, then turns flight assist on if it's off and sets 75% throttle so the assist takes over. If you're already close (mass locked), it requests docking so your docking computer can land you. A target in another system becomes a warp. Leave the throttle alone afterwards: moving a HOTAS throttle axis hands control back to you. |
| E.D., landing gear / cargo scoop / lights / night vision / silent running / flight assist off | Switches it, and knows if it's already on or off |
| E.D., heat sink / chaff / shield cell / boost | Uses it |
| E.D., full stop / half throttle / full throttle | Sets the throttle |
| E.D., full power to shields / balance power | Changes the power distribution |
| E.D., target the highest threat / next target | Targeting |
| E.D., honk | Discovery scan, using the fire group you set |
| E.D., status | E.D. reads out the ship's state |

**How it works:**
- E.D. reads the ship's live state from the game's Status.json, route and journal before every order. It refuses orders that can't work: hardpoints in supercruise, a jump while docked, any ship order while you're on foot.
- E.D. presses your own keyboard keys from Elite's controls. Systems → **E.D. · SHIP CONTROL** lists any action that has no keyboard key, for example when it's bound only to your HOTAS. Add a keyboard key as that action's secondary binding and E.D. can use it.
- E.D. answers in EDCoPilot's voice when EDCoPilot is running, otherwise in Windows' own voice.
- In in-game chat you can type `.ed supercruise` instead of speaking.
- Set your collector, prospector and discovery-scanner fire groups in **Systems → E.D. · SHIP CONTROL**.
- Request docking opens the left panel, goes two tabs right to Contacts, and requests docking on the station you have targeted. It then goes back to the first tab. Keep the left panel on its first tab (Navigation) between uses.
- E.D. has to bring the Elite window to the front before pressing keys. If it can't, it tells you to click into the game.

## Crew Link: EDCoPilot and SrvSurvey

Canopy is built to fly alongside **EDCoPilot** (your copilot's voice) and **SrvSurvey** (surface survey overlays). Both are detected automatically; see **SYSTEMS → CREW LINK**.

**With EDCoPilot**
- **The copilot gets the floor.** When your copilot speaks, video and music dip by the same percentage you set in EDCoPilot (*Reduce music volume when there are announcements*), then come back when it finishes.
- **Comms subtitles.** The copilot's line appears on the viewscreen ("COPILOT ▸ Frame shift drive charging…").
- **It won't mistake your copilot for you.** Hands-free listening ignores anything said while the copilot is talking.
- **The copilot announces what you asked for** in its own voice, when you used voice, chat or VoiceAttack: "Patching *Thargoid War Documentary* through to the viewscreen, Commander", "I found 10 channels for…", "Switching ship audio to Combat Mix", "We lost the feed. Rebooting the comms array." That's at most one line every 20 seconds, and never for things that happen on their own. Press **TEST VOICE** to hear it.
- How it works: EDCoPilot's own files. Canopy reads `working\EDCoPilot.SpeechStatus.json` and writes `SpeakThis:` lines to `EDCoPilot.request.txt`. It reads two music settings from `EDCoPilot.ini` and never changes that file. If EDCoPilot is installed somewhere unusual, press **EDCOPILOT FOLDER** and pick the folder with `EDCoPilot.exe`.
- If EDCoPilot's own music player is switched on, SYSTEMS warns you, so the two don't play over each other.
- Hotkeys don't clash: EDCoPilot uses **Alt**+key, Canopy uses **Ctrl+Alt**+key.

**With SrvSurvey**
- **Stepping back on planets.** SrvSurvey puts its survey overlays at the left and right middle of the screen when you're near a planet's surface, in the SRV, or on foot. That's exactly where the viewscreen and music panel sit. While SrvSurvey is running and you're there, the viewscreen fades right back ("SURVEY SUITE ACTIVE · VIEWSCREEN STANDING BY") and Canopy tucks into its slim strip. Point at the viewscreen and it comes forward. Lift off and both return.
- **In-game chat commands,** the same way SrvSurvey takes its own. Type into any in-game chat:

| Type | Does |
|---|---|
| `.yt thargoid war documentary` | Plays it on the viewscreen (anything you can say works: `.yt next page`, `.yt channel 3`, `.yt save this`) |
| `.tv` · `.tv on` · `.tv off` | Shows or hides the viewscreen |
| `.radio` · `.radio next` · `.radio pause` · `.radio up` | Controls the radio |
| `.radio combat` | Tunes to the station in your library whose name matches |

None of these clash with SrvSurvey's commands (`.kill`, `.map`, `.site`, `.target` and so on), and ordinary chat is never touched.

## SoundCloud

**No setup needed for public music.** Paste any public SoundCloud track, set (`soundcloud.com/artist/sets/name`) or profile link into the Library and it plays through SoundCloud's official embedded player.

**Optional: connect your account** to import your **likes**, your **uploads (including private tracks)**, your own **playlists (including private ones)** and **playlists you've liked**, all in one click.

1. SoundCloud only lets **Artist Pro** subscribers register API apps. Go to <https://soundcloud.com/you/apps> and create an app.
2. Set its redirect URI to `http://127.0.0.1:8888/callback/soundcloud`.
3. In **SYSTEMS → SOUNDCLOUD LINK**, paste the **Client ID** and **Client Secret**, press **CONNECT**, and approve in the browser.
4. In **LIBRARY**, press **SOUNDCLOUD ⇣**.

The Client Secret and your login tokens are encrypted with Windows' own data protection and stay on your PC. SoundCloud's embedded player can't open a "likes" page directly. So *My SoundCloud likes* and *My uploads* are fetched through the API and played as a queue. Shuffle, repeat, next/previous and resume all still work.

## Spotify setup (one time)

Spotify only lets apps *remote-control* playback for **Premium** accounts. The music plays through your normal Spotify app, so keep it open (minimised is fine).

1. Go to <https://developer.spotify.com/dashboard> → **Create app**.
2. Redirect URI: `http://127.0.0.1:8888/callback`. Tick **Web API**.
3. Copy the app's **Client ID** into **SYSTEMS → SPOTIFY LINK** and press **CONNECT**. Then approve in the browser.

No client secret is needed (the app uses PKCE). Your sign-in stays on your PC.

## Flight modes

| Mode | Triggered by |
|---|---|
| Hyperspace | `StartJump` (hyperspace) until arrival — switches instantly |
| Combat | Under attack, interdiction, hull damage, shields down, "in danger", or hardpoints out (not when mining or using analysis mode) — instant, holds 45 s |
| Docking | Docking request granted, until docked |
| Docked | Docked at a station / carrier |
| Supercruise | In supercruise |
| Mining | Prospecting / refining, holds 3 min |
| On foot | Odyssey on-foot |
| Exploration | Everything else in normal space |

Calm modes wait 4 seconds before switching, so the music doesn't flicker. **SYSTEMS → SIMULATE** lets you test each mode without the game running.

## Hotkeys (work while in game)

| Keys | Action |
|---|---|
| Ctrl+Alt+Y | Show / hide the viewscreen |
| Ctrl+Alt+V | Voice command for the viewscreen and music (push to talk) |
| Ctrl+Alt+E | Push to talk straight to E.D. (ship orders, no wake word needed) |
| Ctrl+Alt+P | Play / pause |
| Ctrl+Alt+← / → | Previous / next track |
| Ctrl+Alt+↑ / ↓ | Volume |
| Ctrl+Alt+M | Cycle layout: strip → compact → expanded |
| Ctrl+Alt+L | Lock (clicks pass through to the game) / unlock |
| Ctrl+Alt+H | Hide / show |

## Known limits

- **YouTube Music:** playback runs through YouTube's official embedded player, which stays visible in the artwork square. Some tracks are blocked from embedding by their label; the app skips them. Your private "Liked music" list can't be embedded. Copy the songs into a normal playlist.
- **SoundCloud:** plays anything public without signing in. Private content needs the account connection above. Region-blocked or removed tracks won't load. SoundCloud's docs don't say whether they accept a `127.0.0.1` redirect address. If their app page rejects it, tell me and I'll switch the login method.
- **Spotify:** Premium only for playback control.
- **Viewscreen videos:** some uploaders block playback inside other apps; those are skipped automatically. YouTube's own ads and player controls stay as they are.
- **Microphone:** if voice says the microphone is blocked, open Windows **Settings → Privacy & security → Microphone** and allow desktop apps.
- **"Microphone is silent":** the app is listening to the wrong input or a muted one. Choose your headset in gear → Microphone and use TEST MIC.
- **VR:** this is a desktop overlay. In VR you'd need a desktop-mirror tool (for example OVR Toolkit or XSOverlay) to pin the window into the cockpit.
- Port **8888** must be free. The app uses it for its own interface and the Spotify login.

## Build from source

```
npm install
npm run vendor     # copy the voice engine files into src/renderer/vendor
npm start          # run
npm test           # flight-mode engine + voice command tests
npm run pack:win   # build the Windows folder in dist/
```

## Licence

**Copyright © 2026 Noble Irish. All rights reserved.** Canopy is not open source. You may download an official release and use it for your own personal play. You may not copy, modify, redistribute or reuse any part of the code, artwork or content without written permission. See [LICENSE](LICENSE) for the full terms. Third-party components keep their own licences, as listed there.

Unofficial fan-made tool for Elite Dangerous; not affiliated with or endorsed by Frontier Developments.

Third-party parts keep their own licences: the TV player uses [hls.js](https://github.com/video-dev/hls.js) (Apache-2.0; licence in `src/renderer/vendor/hls.js-LICENSE.txt`), and the free TV channel list comes from the [iptv-org](https://github.com/iptv-org/iptv) directory (public domain), kept to official free-TV networks. Channel names and logos belong to their owners.
