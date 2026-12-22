# Canopy patch notes

## 2.27.1: the cockpit console, in Elite amber (19 December 2026)

> **VR is still in testing and isn't working yet.** Fly with Canopy in **Desktop** mode for now.

- **The cockpit console**: Canopy no longer looks like a set of windows. In Elite's own amber, **Cockpit Radio** is now a cockpit console: a central housing with the cover art in a round dial (track progress lit round the rim, a tick ring, a ring that turns while music plays), a left wing with a round **volume gauge** (drag across it), your flight mode and STATIONS · FLIGHT MODES · SYSTEMS keys, and a right wing with a **waveform scrubber** (click it to seek), big time readouts, hexagonal play key and the journal lamp. Chevron strips, hex cells, a signal ramp and status lamps light the edges. The **viewscreen** sits in an angled bezel with two instrument columns either side of the picture (turning gauges, rising meters, hex cells), and its controls ride in an angled housing. The full panel and the slim strip get the same treatment, and so does the pre-flight terminal. Everything works as before; the tabs on the console open the full panel at that page. Prefer the old look? Systems → COCKPIT LINK → **PANEL FRAMES → Classic**.
- **ED Atmospheres, by CMDR Killer Tofu**: Canopy now works with CMDR Killer Tofu's ED Atmospheres, his mod for planet atmospheres, weather and terrain. It's free from [edatmospheres.com](https://edatmospheres.com/#downloads); install it with his own setup. Canopy finds it, adds it to pre-flight and starts its Climate Helper as soon as Elite is running (however you started the game). Systems → **ED ATMOSPHERES** shows whether it's installed and whether its mod is in your game folder, opens it and links to his site. If another graphics mod is in its way (EDCAS's shader mods, EDHM, ReShade and its add-ons such as RenoDX and DLSS, leftovers of Canopy's EDworld), **MAKE ROOM FOR ED ATMOSPHERES** moves just those files out of Elite's game folder into a dated backup beside the game (`Elite Dangerous\Canopy graphics backups`), and **PUT THEM BACK** restores them. Nothing is deleted, Elite's own files are never touched, and it waits until Elite is closed. EDCAS leaves pre-flight once its shader mods are moved out. Or just say *"Computer, start atmospheres"* or *"Computer, atmospheres status"*. Canopy ships none of its files and never changes your game folder.
- **Elite amber by default**: Canopy's panels now stay in Elite's amber in every flight mode (they used to turn ice blue when exploring and white when docked). The HUD colour studio still lets you give each mode its own colours.

## 2.27.0: Velrian built in, internet radio, any music format, free TV, VR by voice with a menu and holograms, E.D. talks music, trucking and prices, CB radio, your choice of voice, test deck, ship library and YouTube on/off (17 December 2026)
> **VR is still in testing and isn't working yet.** Elite Dangerous is still crashing in VR with Canopy running, so treat VR mode as unusable for now and fly with Canopy in **Desktop** mode. Everything below about VR (voice layouts, the glass menu, wrist taps, hologram panels, EDCoPilot and SrvSurvey in the cockpit) is built but still being tested, and will be fixed in a later update. Desktop Canopy, the radio and Free TV are not affected.

- **A new brief is offered once**: the brief no longer pops up every day. When an update brings stories you haven't heard, E.D. asks *"Commander, there is a new brief. Would you like to hear it?"* Say *yes* (no wake word needed) and E.D. reads just the new stories; say *not now* and it won't ask again. *"Computer, news"* still plays the whole brief any time.
- **Fresh news in the brief**: Law & Disorder Patch 2 (contraband pays more in high-security markets, carriers stop turning on their owners, login, rebuy and Companion API fixes), and from GalNet, the Pilots' Federation hack that Lady Zi says was hers, and colonisation passing 20,000 light years from Sol.
- **What's new in Canopy, in one word**: each update now adds a short item to the brief about Canopy's new features, read by E.D. Hear it again any time with *"Computer, upgrades"* (or *"patch notes"*, *"new features"*).
- **Ship intros read the ship's description**: when your ship comes online, the hologram shows the ship library's description and E.D. reads it out (*"Velrian online, Commander. Python Mk II. The Python Mk II trades…"*). Once per ship each session; after that just *"Velrian online, Commander."*
- **Velrian, built in**: the radio now comes with Velrian, the music of Canopy's own maker, Noble Irish, licensed by him for Canopy. It's at the top of STATIONS with a ★ and plays straight from SoundCloud, with no account or keys needed. On a fresh install it plays in every flight mode until you pick your own; remove it like any playlist and it stays removed.
- **Your own music, in any format**: FOLDER + now reads MP3, FLAC, WAV, OGG, Opus, M4A and AAC directly, and WMA, AIFF, APE, WavPack, MKA, AC3, MP2, AMR, TTA, CAF and DSD through the new **format pack** (Systems → Music files → GET FORMAT PACK). The pack is FFmpeg's official LGPL build, about 79 MB, downloaded once from GitHub and checked against its published checksum. Each track is converted the first time it plays and kept, so it starts at once after that; the next track is converted while the current one plays. Apple Lossless .m4a files are converted automatically too. An FFmpeg already on your PC is used if you have one.
- **Internet radio**: **RADIO +** searches thousands of FM and online stations by name, genre or country, from the free community Radio Browser directory. ▶ listens, + keeps a station in STATIONS, where it works like any playlist, flight modes included. You can also paste any stream link into the ADD box. The song playing shows on the panel when the station sends it; LIVE replaces the timer, and a dropped stream reconnects by itself. By voice: *"Computer, play jazz radio"*, *"Computer, tune to Radio Paradise"*, *"Computer, play synthwave on the radio"*, then *"Computer, add this station"* to keep it.
- **E.D. knows what's playing**: E.D. now hears the track and works out its genre from the station's tags, SoundCloud's genre or the playlist name (rock, metal, jazz, blues, classical, synthwave, drum and bass, lo-fi, ambient, Celtic, country, hip-hop and more), then says something about it, at most once every 8 minutes so it never talks over the music. Ask *"E.D., what are we listening to?"* any time. Turn it off with *"E.D., music chatter off"*.
- **Ask E.D. for a genre**: *"E.D., play some rock"*, *"E.D., put on jazz"*, *"E.D., find me some classical music"*. E.D. picks one of your own playlists if its name matches, otherwise it tunes to the most popular matching station in the radio directory. Ship orders still come first, so *"switch to modules"* still opens your modules.
- **Trucker talk in haulers**: in a cargo ship (Type-6, 7, 8, 9, Panther Clipper, Cutter, Hauler, Keelback and anything with 200 t or more of cargo space), E.D. asks what we're hauling today, comments on a big buy or sale, reads out the load when you undock, chats on the odd jump with a full hold, and has words for pirates when you're interdicted. Speech only, never a key press. *"E.D., trucker talk off"* to stop it.
- **What the hold is worth**: open the commodities market and E.D. tells you what this station pays for each thing you're carrying, what the whole load would fetch, and the profit over what you paid (when you bought it this session). When you sell, E.D. says what it went for and the profit, as one line even when several goods sell at once. Ask any time: *"E.D., what's my cargo worth?"* Off with *"E.D., prices off"*.
- **Interdicted, trucker style**: in a cargo ship E.D. has something to say when you're pulled over, different for a pirate the game controls and for a real commander (*"I hope you left a gun under your seat"*), when you submit, when you escape and when the hold is empty anyway. It speaks even with Predator up.
- **CB radio**: in a cargo ship E.D. reads out what other commanders type to you, on local, wing, squadron, system or a private line: *"Breaker breaker, Jaxx Halley on local channel: …"*. Answer with *"Computer, reply"* and your message, then *"send it"*, like any chat message. NPC chatter stays off the air. *"E.D., CB radio on"* turns it on in any ship; *"E.D., CB off"* turns it off.
- **Free TV on the viewscreen**: the new TV button, or *"Computer, TV guide"*, opens a guide of about 300 free live channels with adverts, the kind found on Samsung TV Plus, Roku and Vizio: classic movies (ARTFLIX Movie Classics, Cinevault Westerns, RetroCrush, The Archive), Doctor Who Classic, BBC Earth, GREAT! Movies, F1 Channel, Now 80s and more, in tabs for movies, classic, westerns, sci-fi, horror, series, comedy, docs, kids, news, sports, music and lifestyle. Say *"Computer, watch classic movies"*, *"put on westerns"*, *"tune the TV to BBC Earth"*, *"channel 3"*, *"next channel"* or *"channel down"*. Pause, resume, volume and *"back to comms"* work as they do for YouTube. It's kept light: at most 720p, about 20 seconds buffered, and nothing downloads while paused. Channels come only from official free-TV networks (no pirate re-streams), from the public iptv-org directory, and the list refreshes itself weekly. Some channels come and go or only play in some countries.
- **VR by voice, hands on the stick**: start any VR command with *"Canopy"*. Name the panel and say what you want: *"Canopy, bring the radio closer"*, *"push the TV back a bit"*, *"make the TV bigger"*, *"move the radio left"*, *"swap the TV and the radio"*. Save arrangements with *"Canopy, save this layout as combat"*, then call them back with *"combat layout"*. *"Canopy, pick"* clicks whatever you're looking at.
- **The VR menu**: *"Canopy, menu"* brings up a glass menu low in front of you with free TV by kind, your radio stations and playlists, your layouts, and which screens are up. Pick by number (*"number 2"*), by tab (*"radio tab"*), by looking and saying *"pick"*, or with a laser or fingertip. *"Canopy, put the menu on my wrist"* moves it to your left wrist: turn the inside of your wrist toward you to see it, and poke it with your right finger. Over Quest Link that's the left Touch controller; with Steam Link or Virtual Desktop it can be your real hand.
- **Tap a wrist in VR**: tap your **left** wrist with your right fingertip and the viewscreen menu (TV, layouts, screens) opens on your left hand; tap your **right** wrist with your left fingertip for **Cockpit Radio** (now playing, previous, play/pause, next, volume, your stations and playlists) and **Preflight** (*Start everything*, *Launch Elite*, which apps are online). Tap again to close. It works with controllers, and with your real hands when Steam Link passes hand tracking to SteamVR. *"Canopy, taps off"* turns it off.
- **EDCoPilot and SrvSurvey in VR**: their windows are mirrored live into the cockpit as two more panels, EDCoPilot up on your left and SrvSurvey up on your right, whenever they're open (and not minimised). They're view only. Move them like any panel (*"Canopy, move EDCoPilot left"*), or *"Canopy, hide SrvSurvey"* / *"show EDCoPilot"*, or use the SCREENS tab of the menu.
- **Lighter VR**: the viewscreen goes to the headset at 24 frames a second instead of 30, and panels are capped at 1600 pixels wide, so there's less for the PC to copy every frame while Elite and Steam Link are working hard.
- **Hologram panels in VR**: a glowing frame floats a few centimetres behind each panel, in your theme colour, and the glass edges glow, with a dark halo kept round the text so it stays readable over the stars. *"Canopy, hologram off"* for plain glass.
- **A rebuilt VR helper**: the program that puts Canopy into the headset has been rewritten, with everything it did before plus the menu, the hologram frames, two-handed resizing and gaze clicks. It only ever reads where your headset, controllers and hands are; it never takes input away from Elite. It also **never starts SteamVR itself** any more: if SteamVR isn't running, VR mode waits and checks every 10 seconds. If Elite is running through Meta's Link runtime instead of SteamVR, E.D. tells you. Canopy's panels are SteamVR overlays, so Elite has to be running through SteamVR: the Steam Link app on the Quest does that, as does starting Elite in SteamVR mode.
- **TV fix**: video is now decoded on the processor. On some PCs the graphics card's decoder stopped after about 15 frames inside Canopy, freezing the picture and sound. Channels start at 720p or below, and if pictures ever stop for 6 seconds the decoder is restarted. If your processor can't keep up (jerky TV), set **FREE TV QUALITY** to 540p in the viewscreen settings, or say *"Computer, TV quality 540"*. Canopy suggests it if it sees a lot of dropped frames.
- **Pick Canopy's voice**: Systems → E.D. · Ship control now lists every voice installed in Windows, with speed, pitch and a TEST button. **USE THIS VOICE EVEN WHEN EDCOPILOT IS RUNNING** keeps E.D., the science officer and the story reader on that voice instead of EDCoPilot's. EDCoPilot's own voice is still chosen in EDCoPilot; Canopy doesn't change its settings.
- **Playlist files**: the new **M3U +** button adds a playlist made in another player (.m3u, .m3u8 or .pls), with the tracks in its own order.
- **Test deck**: a new drawer on the viewscreen (the deck button, or *"Computer, test intros"*) plays every intro and display with sample data: your ship coming online, the status report, clean, Wanted, Enemy, Hunter and Attacking scans, every Thargoid with fit and unfit verdicts, the docking terminal for every kind of station, and the Fatherhood, Fuel Rats and Elite intros. Demos never press keys or talk; **■ STOP** clears them.
- **Ship library**: every ship in the game, grouped by manufacturer (Faulcon DeLacy, Core Dynamics, Gutamaya, Lakon, Zorgon Peterson, Saud Kruger, plus Guardian fighters and SRVs). Each ship has its hologram, what it's best at, a short description, pros and cons, its pad size and its hardpoints. Open it with *"Computer, ship library"*, or go straight to one with *"Computer, tell me about the Fer-de-Lance"*. Hardpoints and pads come from the game's data; newer ships (Lynx Highliner, Anaconda Mk II, Copperhead) from Frontier's announcements.
- **New Adder, Alliance Chieftain, Anaconda, Asp Explorer, Beluga Liner, Cobra Mk III, Diamondback Explorer, Diamondback Scout, Dolphin, Eagle, F63 Condor, Federal Assault Ship, Federal Corvette, Federal Dropship, Federal Gunship, Fer-de-Lance, GU-97, Hauler, Imperial Clipper, Imperial Courier, Imperial Cutter, Imperial Eagle, Keelback, Krait Mk II, Krait Phantom, Mandalay, Orca, Python, Sidewinder, SRV Scarab, Type-10 Defender, Type-6, Type-7, Viper and Viper Mk IV drawings**: fresh line drawings, now also big behind the cards and in the ship library.
- **YouTube on / off**: *"Computer, YouTube off"* or the YouTube button stops the video and keeps the viewscreen on Canopy's own screens until you switch it back on. **Pausing a video** now brings the comms terminal back until you press play.
- **Out of your face on the side panels**: look left at the navigation panel (contacts, destinations) or right at the ship panel (inventory, modules) and the viewscreen and Canopy's panel step out of the way, then come back as soon as you look forward again. The comms panel leaves them alone. Switch it off with **HIDE WHEN LOOKING AT THE LEFT OR RIGHT PANEL** in settings.
- **Fix**: in 2.26.0 the back-to-comms button had the same id as the chat comms button, so the chat button didn't work. That button is now the YouTube on/off switch, and the chat button works again. *"Computer, back to comms"* still stops a video.

## 2.26.0: The science officer, docking terminal, status report, ship holograms and Thargoid contact (17 December 2026)
- **Displays stay up until the target is gone**: the hostile card, the scan contact and its hologram, and the Thargoid warning no longer time out. They stay until you drop the lock, the target is destroyed, or you jump, go into or drop out of supercruise, dock or die. The docking terminal stays until you dock, leave the no-fire zone or go back into supercruise; once docked it still closes after a few seconds.
- **The screen to themselves**: while a ship, station or Thargoid is on the viewscreen, the comms standby logo and your community crest (The Fatherhood, the Fuel Rats or CE) fade out, and come back when the target is gone: lock dropped, destroyed, out of range or contact lost.
- **Back to comms**: *"Computer, back to comms"*, *"Computer, close YouTube"*, *"stop video"* or *"end transmission"*, or the new **comms** button on the viewscreen bar, stops YouTube and puts the comms screen back, without hiding the viewscreen. *"Computer, hide the screen"* still hides the whole thing.
- **Holograms, polished**: brighter, with a soft glow around the drawing. The ship tilts slowly as if turning in space, every few seconds a scan line sweeps it again, and now and then a slice of it glitches sideways.
- **Thargoids, polished**: the Thargoid unfurls out of the static, its petals opening, with a pulsing green heart and rings of energy rippling out from it.
- **Surface construction site and Ocellus starport**: both now have their own hologram in the docking terminal, so every kind of station has one.
- **New Type-9 Heavy drawing**: a fresh line drawing, big behind the cards and in the scan contact.
- **Ship holograms**: your ship drawings now project onto the viewscreen like a hologram warming up: a bright line sweeps down, the image flickers and colour-splits, then it steadies and drifts, glowing in your HUD colour.
  - **Your own ship comes online** when you log in, swap ships at a shipyard, or launch for the first time in a session: the ship builds up big on the left while VESSEL LINK ESTABLISHED, its name, type and ident, hull, jump range, cargo and rebuy type out on the right, ending ALL SYSTEMS NOMINAL. E.D. says *"Velrian online, Commander."* About eight seconds; a click skips it.
  - **Scanning a ship**: a hostile ship builds up big behind the hostile card in the threat's colour. A clean ship, once its scan completes, gets a short hologram on the right and a CONTACT strip top-left with the ship, pilot, rank, faction and CLEAN, until you drop the lock or the ship is gone. While a video is playing, the clean-scan strip shows without the hologram.
  - *"Computer, scan holograms off"* / *"on"* and *"Computer, ship intros off"* / *"on"*.
- **Thargoid contact**: lock a Thargoid and the viewscreen starts to glitch. The picture tears and shudders, alien static crawls over it, and scrambled glyphs fight their way into **WARNING · ALIEN VESSEL · UNKNOWN SPECIES**, with the Thargoid's class (Scout, Cyclops, Hydra, Glaive and so on). Every few seconds it hits again in a violent burst. It keeps glitching until you drop the lock, destroy it (**TARGET DESTROYED**) or get away into supercruise or a jump (**CONTACT BROKEN**).
  - **E.D. checks your loadout**: anti-xeno weapons (AX and Guardian), a shutdown field neutraliser and caustic protection, shown as ticks and crosses on the screen. *"Warning. Alien vessel. Unknown species. Thargoid Cyclops. We have no anti-xeno weapons. Our guns won't scratch it. Recommend we leave, now, while it lets us."* Under-equipped for what you've locked (no neutraliser against an Interceptor, too few AX weapons against a Medusa or Hydra), E.D. says so and the screen shows **NOT EQUIPPED · WITHDRAW**; fully kitted, **FIT TO ENGAGE** and *"Good hunting, Commander."*
  - **Thargoid drawings**: each class has its own orange line drawing, turned alien green: the Scout (for the Marauder, Berserker, Inciter and Regenerator), Cyclops, Basilisk, Medusa, Hydra and Orthrus. The drawing sits in the warning card and fills the screen behind the static, huge and slowly turning, flaring with each burst.
  - Thargoids don't set off the human hostile card. It presses nothing: what you do about it is up to you.
- **Status report, on the viewscreen**: the separate ship systems window is gone. *"E.D., status report"*, *"Computer, status report"*, Ctrl+Alt+S or the ship button now shows your own ship on the viewscreen, and E.D. reads it out:
  - **Ship**: hull, shields, fuel and anything damaged.
  - **Cargo**: each commodity and its tonnes, how full the hold is, with STOLEN and MISSION cargo marked. *"E.D., cargo"* or *"what are we carrying"* for just the hold.
  - **Missions**: most urgent first, with time left, the job, the destination station and system (marked if redirected), what it needs and the reward. Under two hours is red and URGENT, under twelve amber, and expired ones sit at the bottom. *"E.D., missions"* for just the board. Missions accepted before Canopy started are found in your older journals.
  - It's only about your own ship: targets are on the hostile card, and *"E.D., show target"* reads yours out.
- **Docking terminal**: when you drop out of supercruise at a station or fleet carrier, or approach a settlement, the viewscreen opens a comms channel and types it out like an old terminal. It shows the link coming up, the station's name, class and system, and whether you're in the no-fire zone yet. Then it shows what to say: **"E.D., dock"** or **"E.D., make contact"**. The buttons on the card do the same.
  - It follows your request through: *request transmitted*, then **DOCKING GRANTED** with the pad number lit up big (and *"E.D., gear down"*), or **REQUEST DENIED** and why, in red, with the phrases to try again. It closes once you're docked or you leave, and doesn't greet the station you've just launched from.
  - **Station holograms**: coming up to a Coriolis, an Orbis or Ocellus starport, a Dodec spaceport, an asteroid base, an outpost, a megaship, a planetary port, a surface outpost, an Odyssey settlement, an orbital construction site, a fleet carrier or a squadron carrier, its hologram builds up on the right while the terminal types, from new drawings (fleet carriers, settlements and construction sites alternate between two designs, the same one each time for a given place). The terminal now knows a station's kind the moment you drop out, from what the scanner logged when you entered the system, so it shows CLASS ORBIS STARPORT, SQUADRON CARRIER and so on before you dock. Planetary ports are learned from your recent journals at start-up, so ones you've docked at before are recognised too. Ocellus starports were being reported as Orbis; fixed.
  - New short phrases for docking: *"dock"*, *"make contact"*, *"hail the station"*, *"contact the tower"*, as well as *"request docking"*. They work after **E.D.** or after **Computer**.
  - The viewscreen comes up by itself for it. Settings: `approach.enabled` and `approach.showScreen` in config.
- **More ship pictures**: 24 new drawings in the same orange line-art as the rest, so the card now has a picture for every ship, fighter and SRV in the game, 62 in all. New: Vulture, Cobra Mk IV, Cobra Mk V, Python Mk II, Kestrel Mk II, Asp Scout, Caspian Explorer, Anaconda Mk II, Type-8, Type-11 Prospector, Lynx Highliner, Panther Clipper Mk II, Copperhead, Mamba, Alliance Crusader, Alliance Challenger, Corsair, the Nomad, the Taipan and Guardian fighters (Trident, Javelin, Lance), the Scorpion and Rhino SRVs, and the Viper and Diamondback taxis. Newer ships get their proper names on the card, taxis no longer show the game's placeholder name, and E.D. has scan jokes for them. A ship is matched by its display name too, so the Copperhead finds its picture whatever the journal calls it.
- **Scans read right again after Law and Disorder**: since Elite's December update, the journal writes "Unknown" for a ship the game shows as Clean, "Hunter" for some it shows as Wanted, and the bounty as GlobalBounty. Canopy now shows what the game shows: Clean is CLEAN (not unknown), a "Hunter" with a bounty is WANTED with its bounty, and nothing is labelled until the scan completes. An unconfirmed local bounty doesn't count until it's confirmed.
- **Legal target**: when a scanned ship is Wanted, the hostile card shows **✓ LEGAL TARGET · NO FINE** and E.D. says so: *"Wanted. Petra, Keelback, bounty 75,000 credits. Legal target: no fine and no bounty on you for taking them out."* A hunter with no bounty gets **✕ NOT WANTED · FIRING FIRST IS A CRIME** instead. "Fire" no longer counts a hunter with no bounty as fair game.
- **Docking request, steadier**: E.D. checks each step. It closes any open panel first, waits for the left panel to actually open (and tries the key once more if the game missed it), and gives each press more time. Elite only logs a docking request when the tower answers, which can take several seconds, so E.D. now waits up to 12 seconds for that answer instead of giving up early and wrongly saying the panel was on the wrong tab. If there's still no answer, E.D. closes the panel and tells you. Afterwards it puts the panel back on Navigation, so the next request lands.
- **Scan callouts with the right status**: EDCoPilot's own scan announcement now says "Unknown" for clean ships, because of Frontier's Law and Disorder change, and Canopy can't change EDCoPilot. *"Computer, scan callouts on"* has E.D. read out each completed scan with the status the game shows (*"Dave Knowles, Panther Clipper Mk II, clean, competent."*). Use it with EDCoPilot's scan announcement switched off. Off by default.
- **Hundreds of new lines**: about 90 star facts across every class, plus black holes and wormholes, spatial anomalies, Thargoids, Guardians, stations, settlements, fuel scooping and neutron jets. Real science, a dry joke, and E.D. stays in the cockpit with you.
- **No more repeats**: lines are dealt like a deck of cards. You hear every line once before any comes round again, never the same one twice running, and the deck carries over when you restart Canopy.
- **Quieter on the neutron highway**: the first neutron star gets the full story. After that E.D. stays quiet for two jumps in three, with a short quip (*"Neutron highway, junction 5. No services, plenty of radiation."*) or a new fact on the third. The same goes for any run of one kind of star, like red dwarf after red dwarf. Scooping and jet-cone lines come round now and then instead of in every system.
- **Ship scans**: scan a clean ship and E.D. might crack a joke about it, from the Sidewinder to the Cutter. Never mid-fight, never about a wanted or hostile ship, at most once every three minutes. *"Computer, ship jokes off"* stops them.
- **New places to talk about**: docking at a Coriolis, Orbis, Ocellus, outpost, asteroid base, fleet carrier, megaship or surface port; approaching a settlement; notable stellar phenomena and new codex finds; non-human signals and Thargoid ships you lock.
- **One voice**: everything E.D. says now goes through EDCoPilot one line at a time, and waits for the last line to finish, so lines no longer talk over each other or get dropped. If EDCoPilot is starting up or restarting, lines wait their turn instead of Windows' voice reading them. Windows' voice is used only when EDCoPilot isn't running at all. EDCoPilot's own crew chatter can still add other voices: trim its crew chatter roster to just EDCoPilot if you want only E.D.
- **Cleaner lines**: E.D. no longer starts every remark with "Science officer", and the temperature, mass and age come only now and then instead of every time.

## 2.25.0: Hostile scan (14 December 2026)
- **Hostile scan**: outside Predator mode, a scan that shows a hostile sets off the alert. That's a ship that's wanted, has a warrant, is an enemy or a hunter, or is shooting at you. Red and blue police lights strobe round the viewscreen, then settle to a glow. A target card shows:
  - the ship's picture, or a target bracket if Canopy doesn't have one yet
  - **WANTED / ENEMY / WARRANT / HUNTER / ATTACKING**, **CMDR or NPC**, and **LAWLESS SPACE** in an anarchy system
  - the ship, pilot and rank, faction and bounty
- **E.D. tells you**: *"Wanted. Jax Ruiz, Sidewinder, bounty 24,500 credits. Say weapons hot, then target power plant."* Once per target every few minutes, with a short siren.
- **One-press deck on the card**: WEAPONS HOT, POWER PLANT, DRIVES, SHIELDS, FSD, DISTRIBUTOR, HULL. Each is one command, the same as saying it. Canopy never arms, locks or fires by itself: Frontier doesn't allow automation, so you choose when.
- **Ship pictures**: line drawings of 35 ships, plus the Scarab SRV, show on the card. Ships without one, like the Mamba and the newest ships, show a target bracket.
- **Automatic target refresh switched off**: during a fight, Canopy used to cycle the target's subsystems by itself every couple of seconds to keep shields and hull up to date. That's automation, which Frontier doesn't allow, so it's now off for everyone. Target readings update when the game reports them: when you lock, when the scan advances and when you change subsystem.

## 2.24.1: E.D. reads the whole history, and Canopy Skies switched off (14 December 2026)
- **Canopy Skies switched off**: Canopy's own weather layer didn't look like Elite, so it no longer draws anything over the game. That was the snow, sleet, fog and lightning, with cloud banks rendered in Blender. Planet visuals come from **EDCAS** for now (pre-flight → GET IT), and from ED Atmospheres (Killer Tofu) once it's released. Settings → Planet weather says so, and *"Computer, skies on"* just tells you it's off. The code stays in Canopy, switched off, in case it's ever wanted back.
- The weather voice commands now point to EDCAS instead of asking you to install EDworld, which no longer draws clouds.
- The Fuel Rats intro's status line wraps on a small viewscreen instead of running off the edges.
- **The whole history, read aloud**: E.D. now reads every entry on the history card, from the introduction and motto through every date on the timeline to the closing line. That covers Elite Dangerous, the Fuel Rats and the Fatherhood. Before, E.D. read only a short summary. The reading is built from the timeline itself, so any entries added later are read too.
- **No lines dropped**: through EDCoPilot, Canopy sends one entry at a time and waits for EDCoPilot to finish it before sending the next. With Windows' voice, it waits for each entry to end.
- **Follow along**: the entry being read lights up and scrolls into view.
- **Stop and start**: a **▶ READ / ■ STOP** button on the card. *"Computer, stop reading"* stops it, and so does plain *"stop"* while it's reading. Switching tabs or closing the card also stops it.

## 2.24.0: History, and the Elite power-up (14 December 2026)
- **The Elite theme gets an intro**: the cockpit powers up. A cold-start boot list ticks through power plant, life support, thrusters, frame shift drive, sensors, shields, canopy and HUD. Then the HUD draws itself across the glass and light washes over the canopy. Canopy's own new emblem lights up: a canopy frame with a star in the glass, in a ring of HUD ticks. *"All systems online. o7, Commander."* About ten seconds. It plays when the theme comes on and at start-up, *"Computer, show intro"* plays it again, and a click skips it.
- **Canopy's emblem on the viewscreen** in the Elite theme: faint behind the standby card, and a small badge in the corner over a video, in your HUD colour. It's an original design, not Frontier's logo.
- **The history of the game**, from 1984 to today, as a third tab on the history card: *"Computer, Elite history"*, *"history of the game"*, or *"tell me about Elite Dangerous"*. It covers Braben and Bell at Cambridge, Elite on the BBC Micro, Frontier and First Encounters, the Kickstarter, and launch day at Duxford. Then Horizons, first contact with the Thargoids, Odyssey and the Titans, and the Battle of Sol. It ends with Trailblazers and Operations. In the Elite theme, just say *"history"*.
- **Community history**: *"Computer, Fuel Rats history"* or *"Fatherhood history"* opens a card on the viewscreen. It shows the community's crest and motto, then a timeline from its founding to today, with sources listed at the bottom. E.D. reads a short version aloud, and tabs switch between the two communities. Also *"tell me about the Fuel Rats"*, *"who are the Fatherhood"*, or just *"history"* in a community theme.
  - **The Fuel Rats**: Surly Badger's first post and the three-line code, the first rescue nine days later, the Pilots Federation's backing, the Snickers-bar ransom, Operation Neospike, 36 rescues a day, Operation Beyond the Void (a Guinness world record) and the 70,000th rescue.
  - **The Fatherhood**: TK's idea late one night, the founding on 4 July 3303, Kolaga and Britnev Hub, the day the group went from about 50 members to 164, the Enigma Expedition, the move to Schwann Port in Hajangai, Lost Souls 3, and today's 6,800+ commanders under Wheaton's Law.
- The Fuel Rats intro now shows what the motto means, *locate and save* (as Guinness World Records translates it).

## 2.23.0: The Fuel Rats (14 December 2026)
- **The Fuel Rats theme**, for the Mischief: *we have fuel, you don't*. Their crest, traced to a sharp vector, in white with a fuel-amber glow on near-black. Along the top runs an amber-and-black hazard stripe, and a ratsignal beacon blinks in the corner. The crest sits behind the panels as a watermark: its lettering sways, the rat breathes, and a glint crosses it now and then.
- **The crest on the viewscreen**: big and faint behind the standby card when nothing's playing, and a small badge in the bottom corner over a video.
- **The rescue-run intro**, about twelve seconds:
  - **The rescue**: a stranded commander's FUEL 0.00 T alarm flashes and their O2 counts down. The ratsignal goes out, then a rat drops out of supercruise in a flash: *"Fuel's on the way, CMDR."* A fuel limpet crosses, the transfer bar fills, and the alarm clears to FUEL 1.00 T.
  - **The crest**: its rings and lettering sweep round in opposite directions, the rat lands with a flash, and three shockwaves go out. *"We have fuel."* The motto, COLLOCARE OCCASIONEM LIBERABUNTUR, types out letter by letter, then *"You don't. Any questions?"*
  - **The end**: the crest glides away to the viewscreen. Click the intro to skip it.
- Pick it in the launcher, or say *"Computer, Fuel Rats theme"*. *"Computer, Fuel Rats"*, *"we have fuel"* or *"rat signal"* plays the intro.
- **"Computer, show intro"** plays the intro of the theme you're in, the Fuel Rats or the Fatherhood. You can also type *show intro* in the viewscreen's command box.
- The crest is used with the Rats' blessing.

## 2.22.1: EDCAS for planet visuals (14 December 2026)
- **EDCAS joins Canopy**: EDworld hasn't drawn clouds since Elite's 4.5 update, so Canopy now works with the **EDCAS client** (edcas.de) for planet visuals. Its shader mods add planet clouds, ground fog, wind-blown dust, ground tint and detail, and canopy frost.
- **Pre-flight updates** has a fourth row, EDCAS. **GET IT** downloads it from edcas.de, checks it against the SHA-256 published on edcas.de, gives it a Start menu entry and opens it. **UPDATE** fetches a new build the same way; the old copy is kept as a `.old` file next to it. Close EDCAS before updating.
- **The pre-flight line-up** starts EDCAS after SrvSurvey, so it's running when Elite starts. It's switched on once EDCAS is found or installed.
- **Planet weather** in Settings says when EDCAS's shader mods are in the game folder. Canopy then won't install EDworld over them, so the two can't clash.
- Voice: *"Computer, update EDCAS"*.
- First-time setup in EDCAS, with Elite closed: **Settings → Game Graphics**, set the game folder (the one with EliteDangerous64.exe), then **Shader Mods → Install**, and switch on Planet Clouds and the rest. Keep EDCAS running while you play. After an EDCAS update, press **Update** under Shader Mods if it shows.
- If the updater can't start a program, it now reports that instead of crashing.

## 2.22.0: Installer and updates (14 December 2026)
- **Canopy Setup**: Canopy now comes as an installer (`Canopy-Setup-2.22.0.exe`). It installs for you alone with no admin rights needed, lets you pick the folder, adds Start menu and desktop shortcuts, and comes with an uninstaller. Your settings carry over from the zip version.
- **Canopy updates itself**: it checks GitHub when it starts and every six hours. A new version downloads in the background and installs when you close Canopy, or straight away with **RESTART & UPDATE**. E.D. tells you when one's ready.
- **Pre-flight updates**: the pre-flight window opens with Canopy, SrvSurvey and EDCoPilot listed, each with its version and an **UPDATE** button when there's something new. **UPDATE ALL** does them in turn, Canopy last because it restarts. Everything's up to date before you press launch.
  - **SrvSurvey**: the Microsoft Store build updates through the Store. The GitHub build is downloaded from its official releases, the old version removed and the new one installed, as its author describes. Confirm in its two windows; your surveys are kept.
  - **EDCoPilot**: it fetches its own updates while it runs, and its launcher puts them in when it next starts. When one is waiting, UPDATE starts it through its launcher. Canopy never changes EDCoPilot's files.
- Voice: *"Computer, check for updates"*, *"update everything"*, *"update Canopy"*, *"update SrvSurvey"*, *"update EDCoPilot"*. *"Computer, pre-flight"* opens the pre-flight window.

## 2.21.1: The Fatherhood, longer (13 December 2026)
- **The crest stays on the viewscreen** in the Fatherhood theme: big and faint behind the standby card when nothing's playing, and a small badge in the bottom corner over a video. Other themes don't have it.
- **The intro is longer**, about ten seconds instead of four. Each part takes longer: the star's arrival, the band and lettering sweeps, and the face landing. There are now three shockwaves, and after "o7 COMMANDER" the motto types out letter by letter, followed by the squadron's name. At the end the crest glides down into its place on the viewscreen. Click the intro to skip it.
- Behind the panels the crest's lettering now sways gently instead of turning all the way round, so it always reads.

## 2.21.0: The Fatherhood (13 December 2026)
- **The Fatherhood theme**, for the squadron: *when the kids go to bed, we go to space*. Their crest, traced to a sharp vector, in deep space: orange on black, the blue-white star from their artwork, and an orange horizon line along the top as on their site. The crest sits behind the panels as a faint watermark: its lettering turns slowly, the face breathes, and a glint crosses it now and then.
- **The Fatherhood intro**: the star streaks in to the crest's shoulder, the outer band sweeps round, then the lettering the other way, the face lands with a glitch, a glint and a double shockwave, and *o7 COMMANDER*. It plays when the theme comes on, when Canopy starts with it, and on *"Computer, Fatherhood"*.
- Pick it in the launcher, or say *"Computer, Fatherhood theme"*.
- The crest is used with the squadron's blessing.

## 2.20.0: Predator blackout (13 December 2026)
- **Blackout**: when Predator is on, the viewscreen goes black and shows only the fight: FIRST ATTACKER, LOCK THREAT, SHIELDS, ARMOUR, THRUSTERS, POWER PLANT, WEAPONS, FIRE, MISSILES, ALPHA, and the target's name, WANTED status and health (shields, hull, the module you're aiming at). Bigger buttons, bigger target card, nothing else in the way. FSD, defence, power and stand down still work by voice.
- A playing video pauses for the hunt and picks up again when Predator stands down.
- **Snobby eulogies**: kills in Predator mode get a posh, insufferable remark about the pilot who died, by name when you'd scanned them ("Jax Ransom flew that Python like it was a hire car.", "184,250 credits for Jax Ransom? Somebody overpaid.").
- The kill belongs to the skull: the old TARGET ELIMINATED banner no longer shows through behind it, and the screen goes fully black for the medals.
- Switch the blackout off in the viewscreen's settings (PREDATOR BLACKOUT).

## 2.19.0: Predator 2 and the legacy quiz (13 December 2026)
- **Auto-engage**: Predator protocol switches itself on when you're shot at or interdicted, and E.D. calls it ("Interdiction by Jax Ransom! Predator protocol engaged."). Your interdictor is flagged FIRST ATTACKER, and ATTACKER on the target card once you lock them. It stands down after 90 quiet seconds. Canopy presses no keys for this: the screens change, the ship is yours.
- **Predator panel** on the left of the viewscreen: LOCK THREAT, NEXT HOSTILE; aim for SHIELDS, ARMOUR (hull), THRUSTERS, POWER PLANT, FSD, WEAPONS, DISTRIBUTOR (the one you're on lights up); FIRE, MISSILES, ALPHA; CHAFF, HEAT SINK, SCB, BOOST; WEP, SYS, ENG, BAL; STAND DOWN. Each button is one order to E.D. Folds away.
- **Kill streaks**: DOUBLE KILL, TRIPLE KILL, OVERKILL, KILLSTORM, SUPERNOVA, EXTINCTION EVENT, BLACK HOLE, for kills within 15 seconds. The skull takes the streak colour, earlier skulls fly in behind it, and an animated medal slams in with a skull per kill.
- **Sprees** (kills without dying): HUNTING SPREE, APEX PREDATOR, UNSTOPPABLE, GRIM REAPER, DEATH INCARNATE, ELITE. SPREE OVER when you die. **PAYBACK** for killing the ship that interdicted you.
- Combat bonds and commander kills now count towards the tally and streaks, with bounties (a wanted ship in a combat zone counts once).
- "E.D., target the hull" / "target their armour" clears the subsystem lock.
- Fixed: "cease fire" and "hold fire" were heard as "fire".
- **Legacy quiz**: 54 hard questions for veterans (1984, every rank ladder, shipyards, engineers, the Galnet years, the Thargoid wars). "Computer, legacy quiz". HARD now mixes them in. 235 questions in all.

## 2.18.0: Shopping and services (13 December 2026)
- **Tech brokers** ("Computer, find tech brokers"): the nearest Human and Guardian technology brokers.
- **Jameson Memorial** ("Computer, Jameson Memorial"): the Pilots Federation's own starport in Shinrarta Dezhra, how far it is, copied for the galaxy map. Permit needed.
- **Where to buy the Rhino**: the nearest stations selling the Mk II Large Planetary Vehicle Hangar it needs.
- **Where to buy an SRV**: the nearest Planetary Vehicle Hangars (the Scarab comes with one).
- **Scorpion**: stations don't publish which SRVs they stock, so Canopy points you to the nearest military ports with vehicle hangars, where it usually is.
- **Search from anywhere**: a SEARCH FROM box at the top of Explore (or "Computer, search from Colonia") makes every search start from that system instead of where you are. BACK TO HERE puts it back.
- All on the Explore menu, under SHOPPING & SERVICES.

## 2.17.2: Canopy Skies fix (13 December 2026)
- **Canopy Skies now actually shows.** A typo in 2.17.0 broke the line that tells the weather layer which planet you're on, and a safety catch hid the error, so nothing was ever drawn. Fixed and checked with a real journal: on HIP 50698 A 1 the storm clouds, tinted by the silicate-vapour air, and the sleet now appear.
- The first weather update is no longer lost while the layer is still loading.
- Errors in the weather hooks are now written to Canopy's log instead of vanishing.

## 2.17.1: Blender clouds for Canopy Skies (13 December 2026)
- **Real volumetric clouds**: Canopy Skies now draws cloud banks rendered in Blender (Cycles volume scatter, from the CC0 "Clouds - Volume scatter" scene on Blend Swap). White banks for fog and snow, tinted to each planet's air; back-lit storm clouds with dark bellies on storm worlds.
- **Blender lightning**: branching bolts with a blue glow strike in the distance during storms.
- Clouds stay up in the sky and towards the edges, with a clear window in the middle so the reticle and HUD stay readable.

## 2.17.0: Canopy Skies, fleet carriers and settlements (13 December 2026)
- **Canopy Skies**: our own weather, drawn by Canopy over the game, so it doesn't need a graphics mod. Snow and sleet streaming past, flakes and raindrops landing on the canopy glass, drifting fog banks, lightning, ash and blowing dust, all tinted by the planet's air. It follows your altitude: strongest near the ground, fading as you climb. Settings → Planet weather has a strength slider and wind sound. "Computer, skies off" / "skies on".
- **Fleet carriers** ("Computer, find fleet carriers"): the nearest carriers with when each was last seen. Ones not seen for over three months are marked **missing**.
- **Settlements** ("Computer, find settlements"): the nearest planetary settlements, with their body, air, economy and pads.
- Both are on the **Explore** menu.
- **EDworld**: Elite's 4.5 update (9 December) stopped EDworld's clouds drawing; this has been reported to EDworld's author. Canopy Skies works meanwhile.

## 2.16.0: Explore menu and lore sites (13 December 2026)
- **EXPLORE button** (the compass on the viewscreen's top bar, or "Computer, explore"): every finder on one screen as buttons: planets with air, Guardian sites, Thargoid sites, lore sites, nearest neutron star, and a neutron route box with quick picks (Colonia, Sagittarius A*, Beagle Point, Jackson's Lighthouse, Explorer's Anchorage, Sol, Shinrarta Dezhra, the Eagle Nebula). Voice commands still work.
- **Lore sites** ("Computer, find lore sites"): the nearest places with a story from the Galactic Encyclopedia of Commanders (EDAstro): Guardian ruin fields, Project Dynasty, megaship wrecks, memorials, tourist beacons, historic bases and deep-space outposts, each with its story.
- **Crew manual**: "What's new" and an Explore chapter, in the app ("Computer, help") and the PDF.

## 2.15.0: Guardian and Thargoid sites (13 December 2026)
- **"Computer, find Guardian sites" / "find Thargoid sites"**: the nearest ones you can land at, from Spansh. The nearest is copied for the galaxy map, and a card lists ten with their signals and any biology.
- **Science officer**: calls out Guardian and Thargoid signals as your own scans find them, and says whether you can land there.

## 2.14.0: Neutron highway
- **"Computer, plot a neutron route to Colonia"**: a route through neutron stars from Spansh's plotter, using your ship's real jump range. Inti to Colonia: about 224 jumps instead of 441. Named destinations: Colonia, Sagittarius A* ("the core"), Beagle Point, Jackson's Lighthouse, Explorer's Anchorage, Sol, Shinrarta Dezhra, the Eagle Nebula, or any system.
- **Follows you along it**: each waypoint is copied for the galaxy map as you arrive, and E.D. tells you what's next. If you wander off, E.D. copies the waypoint again.
- **"Next waypoint"**, **"nearest neutron star"**, **"show the neutron route"**, **"cancel neutron route"**. The route survives restarts.

## 2.13.0: Atmosphere finder
- **"Computer, find landable atmosphere planets"** (or **"where can I see clouds"**): the nearest landable worlds with a thin atmosphere, where clouds and exobiology are. If the nearest is a long supercruise, E.D. suggests a quicker one.
- **Science officer**: "we're close to one" when you jump into a system that has one, or your scan finds one.

## 2.12.1
- Weather lines now speak in E.D.'s voice, not Windows' own voice.
- No more weather warnings out in empty space: living weather only speaks near a world with an atmosphere.

## 2.12.0: Weather for each planet
- **Match the planets** (on by default): snowstorms on icy worlds, geomagnetic storms with bright aurora on metal worlds, clear or cloudy skies on rocky ones, haze on volcanic ones. A world keeps its weather when you come back. **"Same weather everywhere"** turns it off.

## 2.11.1
- **Closing Canopy now closes it properly.** Closing the main window used to leave an invisible copy running that you had to end in Task Manager.

## 2.11.0: Science officer and December news
- **Science officer**: real astronomy about where you are, from your own scans: the star's type, temperature, mass and age; a moon's gravity, temperature, air and make-up; scooping, neutron jets, touchdown, codex finds. With a dry joke and the odd nod to old sci-fi films ("movie quotes off" to drop those).
- **Ask any time**: "tell me about this star", "what is this planet", "science fact".
- **Today's brief**: the Rhino for credits, Law & Disorder, the Copperhead and the Anaconda Mk II. The brief now scrolls when there are several stories.

## 2.10.0: Planet weather (EDworld add-on)
- **Real clouds, storms, aurora and snow** on worlds with an atmosphere, by EDworld (arturbac, MIT licence), bundled with Canopy.
- **Settings → Planet weather → INSTALL**: finds Elite's game folder (Steam, Frontier, Epic), keeps EDHM, ReShade or EDVR working, and UNINSTALL puts the folder back as it was.
- **"Clear skies"**, **"overcast"**, **"storms"**, **"hazy"**, **"more clouds"**, **"aurora storm"**, **"let it snow"**, **"living weather on"** (calm spells, fronts, storms that roll through and clear), **"how's the weather"**.
- A Planet weather panel in Canopy Quest.

## 2.9.1
- In VR the panels show only in the headset; the desktop gets a small marker instead.
- VR controller clicks work on every panel, and a joystick log helps sort out HOTAS detection.

## 2.9.0: Canopy Quest
- Canopy on a Meta Quest through the Quest browser, over your own Wi-Fi with a PIN: radio, ship and look controls in VR or on a flat remote. Off unless you turn it on.

## 2.8.1 to 2.8.3: VR
- VR hands with a cockpit-style pointer: point, pull the trigger to press, grip to move panels, both hands to resize.
- **Ctrl+Alt+H** hides the panels, and brings them back if they've gone missing in game.
- A comfort pass based on Meta's VR design guidance: bigger text and buttons, panels at a comfortable distance.

## 2.8.0: Desktop or VR, and themes
- A launcher: choose Desktop or VR (SteamVR overlays) at start.
- Six themes: Elite, Code Rain, Christmas, Nebula, Black Hole and Hex Neon. Your own colours by RGB or hex, and adjustable glass tint.
- Click both sticks together to call up the panels.

---
© 2026 Noble Irish. All rights reserved. Free to download and play; not to be copied, modified or redistributed. See LICENSE.
Unofficial fan-made tool, not affiliated with or endorsed by Frontier Developments.
