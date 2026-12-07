# OBS Companion: user guide

OBS Companion sits next to OBS on your streaming computer and helps direct the stream of a table game: pool, darts, cornhole and similar. It:
- cuts away when someone blocks the table camera, and comes back when the view is clear;
- keeps the score on screen;
- saves a replay when a match is won;
- lets an AI assistant help.

You stay in charge: anything you do in OBS or on the control page takes priority.

---

## 1. Setup (5 minutes)

### Turn on OBS's WebSocket server
1. In OBS (version 28 or newer), open **Tools > WebSocket Server Settings**.
2. Tick **Enable WebSocket server**.
3. Keep **Enable Authentication** on. OBS makes a password for you.
4. Click **Apply**.

**Show Connect Info** in the same dialog shows the server's address, password and a QR code. You don't need them: OBS Companion runs on the same computer and reads the address and password from OBS's own settings. It keeps the password in memory only and never shows, saves or sends it anywhere.

### Start OBS Companion
- **Windows / Linux:** double-click `obs-companion`. A small table icon appears in the system tray, and the control page opens in your browser, already signed in.
- **macOS:** double-click `obs-companion`. The control page opens. There is no tray icon yet; keep the page open and use `obs-companion open` to reopen it.

If the page says **Not signed in**, open it again from the tray icon (**Open control page**) or run `obs-companion open`. For your safety the page only opens through the companion itself (see section 6).

Check what it found: the **Live** tab shows "Connected to OBS", your OBS version and your scenes. To get recommendations for your current setup, run `obs-companion analyze`. It tells you, for example, if there's no fallback scene or only one camera.

### Your OBS setup and the best stream settings (OBS tab)
Open the **OBS** tab and scroll below the scene and audio panels. Three cards help you start from what you already have.

**Which OBS.** The companion looks for OBS Studio on this computer: the installed copy, a Steam copy, and portable copies (a portable OBS keeps its settings inside its own folder, and the companion reads them from there). Each one found is listed with its version; the one marked **in use** is the one whose settings are read. If you have more than one, press **Use this one** next to the one you stream with.
- OBS not found, or you want a different one? Press **Browse…** and pick `obs64.exe` (in OBS's `bin\64bit` folder). The companion checks the file really is OBS Studio before using it, and remembers your choice. It never runs the file you pick.
- Only have a copied OBS settings folder (no OBS installed)? Press **Choose a settings folder…** and pick the folder (usually called `obs-studio`).
- **Find automatically** forgets your choice.
- OBS 27 or older is marked **too old**: update OBS to 28 or newer, which has the WebSocket server built in.
- On macOS and Linux there is no Browse button yet: type or paste the path (for example `/Applications/OBS.app`) and press **Use this path**.
- **Test connection** checks the WebSocket port and password from the selected OBS settings. Restart the companion to connect using those settings.

**Your current OBS setup** shows:
- your current profile: where you stream to, encoder, bitrate, resolution and frame rate, audio, recording, replay buffer and hotkeys;
- this computer as OBS last reported it: processor, graphics card and driver, memory and display;
- the encoders your OBS really has;
- each scene's role (table camera or holding scene).

Your stream key is never read or shown; you only see whether one is set. **Use this setup as the starting point** takes your holding (fallback) and winner scenes from the scene names. It then opens camera setup with the table scenes already picked.

**Best stream settings for this computer** recommends settings and gives the reason for each one:
- **Encoder:** your graphics card's encoder (NVIDIA NVENC, AMD AMF, Intel Quick Sync or Apple VideoToolbox) if OBS has it, with AV1 or HEVC where your platform accepts them (YouTube does; Twitch, Facebook and Kick take H.264). Otherwise x264 on the processor.
- **Bitrate:** constant bitrate within your platform's limit, leaving a quarter of your upload spare. Choose where you stream in **Streaming to**, type your **Upload speed (Mbps)** (measure it at the venue with any speed test), and press **Update**. Until you do, it assumes a typical 6,000 kbps.
- **Picture:** 1080p at 60 fps when the encoder and bitrate allow it. Balls and darts move fast, so it picks 720p60 before 1080p30. If your cameras only send 30 fps, it stays at 30.
- **The rest:**
  - keyframes every 2 s, the encoder's quality preset and B-frames;
  - NV12 and Rec. 709 colour;
  - 48 kHz audio at 160 kbps;
  - dynamic bitrate and network optimizations;
  - Hybrid MP4 recordings that reuse the stream's encoding.
- **OBS process priority** is an OBS-wide setting, marked **set it in OBS**: set it yourself in OBS.

**Connection** (at the top of the card) says whether your connection keeps up while you stream. Every 5 seconds the companion reads OBS's own counters: how much was sent, how many frames were dropped for the network, and how congested OBS says the connection is. Nothing extra is sent anywhere. After about 20 seconds of streaming it shows one of:
- **keeping up:** what got through in the last minute and how few frames were dropped;
- **isn't keeping up:** more than 1 % of frames dropped, or OBS reports heavy congestion. It suggests a lower video bitrate. Nothing changes until you set it yourself in OBS › Settings › Output (or type a lower **Upload speed** here and apply again once you've stopped streaming).
Reopen the OBS tab to see the latest reading.

**Apply as a new OBS profile** puts the settings into a new OBS profile called **OBS Companion recommended** and switches OBS to it, after you confirm with **Apply and switch**. Your own profile is never changed.
- Afterwards you see **What changed** (every setting, before and after) and a check that OBS loaded the settings.
- **Switch back to my profile** returns to your own profile at any time.
- Pressing the button again (**Update the OBS profile and use it**) updates the recommended profile. Its earlier files are kept in a `companion-backup` folder inside that profile.
- The new profile has your stream service and server, but **not your stream key or account sign-in**. After switching, paste your key (or connect your account) once in **OBS › Settings › Stream**.
- Applying and switching back wait while OBS is streaming, recording or running the replay buffer.
- Only a person can apply or switch back. An AI assistant can read the recommendation (MCP tool `get_stream_recommendation`) but can't apply it.

### Ready-made scenes (OBS tab)
**Ready-made scenes**, at the top of the OBS tab's setup area, builds a set of scenes with the same layout everywhere:

| Scene | What it shows |
|---|---|
| **Main camera** | Camera 1, full screen. |
| **Camera 1 (PIP 2)** | Camera 1 full screen, with camera 2 in a framed picture-in-picture (PIP). |
| **Camera 2 (PIP 1)** | Camera 2 full screen, with camera 1 in the PIP. |
| **Be right back** | A holding scene. |

Every one of them shows your **logo** (top left), **sponsor** (top right) and **picture** (bottom right) in exactly the same place and size, because they come from one shared slot set: change the logo once and it changes everywhere.

1. Pick **Camera 1 (main)** and **Camera 2** from your OBS video sources, then press **Set up scenes**.
2. Under **Logo, sponsor and picture**, pick each from your media library (upload them in the Media tab first). An empty slot shows nothing.
3. Under **Picture-in-picture**:
   - Drag the PIP where you want it, or click it and use the arrow keys (Shift for bigger steps).
   - Or use **Bottom left**, **Bottom right**, **Top left** or **Top right**.
   - **Size** makes it bigger or smaller.
   - **Border colour**, **Width**, **Corners** and **Shadow** style the frame; press **Apply border**.
   - The PIP is in the same place in both camera scenes, and the border always moves with the camera. If you move the PIP in OBS itself, the companion copies it to the other camera scene the next time you open this card.
4. **Swap cameras** switches between **Camera 1 (PIP 2)** and **Camera 2 (PIP 1)**, so the main camera and the PIP change places. It follows the usual rules for switching, so an AI may press it too.
5. Each ready-made scene can hold one **LeagueOrbit overlay** on top: **Add LeagueOrbit overlay…** picks one, **Change** replaces it, **Remove** takes it away. This appears once LeagueOrbit sign-in is available (see LeagueOrbit below).

Good to know:
- Your own scenes are never changed. If you already have a scene called "Main camera" (or any of the names above), the companion makes "Main camera (Companion)" instead.
- **Repair scenes** puts back anything missing or moved in the ready-made scenes, and keeps your choices.
- If you haven't chosen a holding scene yet, **Be right back** becomes it (shown when every camera is blocked; change it in Settings › Scenes).
- To have the companion cut away when someone blocks the table, press **Teach it where the table is**: camera setup opens with both camera scenes already picked.
- An AI assistant can swap cameras with the MCP tool `swap_cameras` (same rules as switching scenes).
- OBS's scene list also shows three helper scenes starting with "Companion:" (the shared logo slots and the two PIP frames). Leave them in place; they're what keeps everything identical.
- Setting up and changing the scenes is for a person only. An AI assistant can switch to them but can't change them.

### Filters: copy, paste and import (OBS tab)

On the OBS tab, the **Sources** card has a filter button on each source. It opens that source's filters, where you can add any filter your OBS has, including plugin filters, and switch filters on and off.

- **Copy filters**, then open another source's filters and press **Paste filters…**. Tick the sources and scenes to put them on, then press **Check**.
  - The check shows what will happen before anything changes:
    - filters whose plugin isn't installed in this OBS;
    - names that are already there;
    - which sound devices an **Audio Monitor** filter sends sound to;
    - any files or web addresses the filters use.
  - Then press **Add filters**. You see a result for each filter, and **Undo this paste** removes exactly what it added.
- **Export…** saves a source's filters to a file, and **Import…** pastes them from a file, for instance onto another computer.
  - Settings that look like passwords or keys are left out of copies and files.
  - A file is refused if it's larger than 256 KB, has more than 32 filters, or isn't an OBS Companion filter file.
  - Files on another computer (`\\server\…` or a mapped network drive), paths with `..`, and addresses that aren't http or https are never used. That filter is skipped and the result says why.
- **A filter whose plugin isn't installed is never added silently.** It's listed before you confirm and skipped with the reason. Install the plugin in OBS, then import again. OBS Companion never downloads or installs plugins.
- **Plugins with settings OBS Companion can't list yet** (for example the sound device of an Audio Monitor filter): set the filter up once in OBS, then copy it, or export it and import it elsewhere.
- Filters are for a person only. An AI assistant can't read, add, change or import them, and can't change where sound is monitored.

### OBS plugins (OBS tab)

The **OBS plugins** card shows which plugins your OBS has and what OBS Companion can do with each. OBS can't list its plugins directly, so the companion recognises them from the filters, sources and outputs they add. Press **Check again** after installing one.

- **Audio Monitor:** hear a source on a second device, for example a microphone in the headphones.
  - In the OBS tab's audio mixer, a source with an Audio Monitor filter gets a switch that names the device ("Also on Headset").
  - A source without one gets **Add Audio Monitor…**, which copies a working one from another source, with its device, after you confirm.
  - OBS Companion can't list your sound devices for a brand-new filter yet. Set the first one up in OBS (right-click the source › Filters › + › Audio Monitor), then copy it, or export it and import it on another computer.
- **Aitum Multistream:** stream to more places at once, for example Facebook alongside YouTube.
  - Add each destination, with its server and stream key, once in Aitum's own dock in OBS. OBS Companion never reads, stores or sends stream keys.
  - The plugin's card lists Aitum's outputs by name, with whether each is live. Under **When I go live, also start**, tick the ones to start with your main stream.
  - **Go live** then names every output it starts, for example "YouTube (main) + Facebook (Aitum)". You confirm once, and you see each output's result. If one fails, the others still start, and the failure is shown.
  - **End stream** also stops the outputs you ticked, and says so before you confirm.
  - Only a person can start or stop them. An AI assistant can see their names and whether they're live, nothing more.
- **DistroAV (NDI):** the plugin's card offers three actions.
  - **Add NDI camera…** adds an NDI source to a scene. Type the source's name as NDI shows it (for example in NDI Studio Monitor). Names already used in this OBS are suggested. OBS Companion can't list the NDI sources on your network yet.
  - **Send over NDI…** puts DistroAV's NDI filter on a scene or source, so other computers on your network can receive it under the name you give.
  - **NDI main output / NDI preview output: Start… / Stop…** starts or stops DistroAV's outputs. Starting asks first, because it sends your program to every NDI receiver on your network. Only a person can do this; an AI assistant can see whether they're on, nothing more.
- **Other plugins:** their filter kinds are listed, and their filters can be added, copied and imported like any other.
- Each plugin's card links to its own page. Install plugins in OBS yourself; OBS Companion never downloads or installs them.

---

### Stinger transitions (OBS tab)
*(Not yet checked with real OBS.)*

A stinger is a short video that covers the change from one scene to the next. Its video can come from your media library:

1. In OBS, add a Stinger: **Scene Transitions**, **+**, **Stinger** (OBS Companion can't create one; OBS doesn't allow it from outside).
2. On the **OBS** tab, under **Transition**, pick it in **Type**.
3. Pick its **Stinger video** (upload it in the Media tab first), set **Change scene at (seconds into the video)** to the moment the video covers the screen, and click **Use this video**.

A WebM with transparency plays over both scenes; an MP4 has to cover the whole screen at the change. OBS has to run on this computer, since it plays the file from the media library's folder. The stinger's other settings (audio, track matte) stay as you set them in OBS. A stinger adds its whole length to every automatic cut.

## 2. Cameras: teach it where the table is

Do this once per camera angle, with the table clear of people.

1. Open the **Cameras** tab.
2. **Scene:** pick the OBS scene that shows this camera, for example "Table 1 overhead".
3. **Camera source:** pick the camera input in that scene.
4. Click **Grab frame**. A still from the camera appears.
5. Click the **corners of the playing surface**, inside the rails. Use four clicks for a normal table, or up to 12 points for odd shapes. **Clear corners** starts again.
6. Click **Save camera**. The felt colour is learned automatically from the area you outlined.

Repeat for every angle. The **first camera in the list is the preferred view**: the companion returns to it whenever it's clear. Use ↑ to reorder and **Remove** to delete.

**What it watches**
- Twice a second it takes small snapshots of the selected table’s camera angles and measures how much of the felt each one can see. These checks use a separate OBS connection from the in-page preview when OBS accepts the extra connection.
- A camera counts as **blocked** after about **1.5 seconds** with **20% or more** of the table's felt hidden, for example by a person standing in front of it. It counts as **clear** again after about 4 seconds with less than 10% hidden. Balls, cues and hands don't count.
- "Hidden" is measured against the clear table at **Save camera**, so calibrate with the table clear. Slow lighting changes are followed; someone standing in the view never becomes the new "clear", however long they stay.
- To make it cut sooner or later: **Settings**, **Scenes**, **Count a camera as blocked when this much of the table is hidden**: **20% (default)**, **30%** or **40%**; and **Cut after the table has been blocked for**: **1 second**, **1.5 seconds (default)**, **2 seconds** or **3 seconds**. Cutting back always waits for 4 seconds of a clear view, so the picture doesn't flip back and forth.
- **The transition counts too:** the cut uses OBS's own scene transition. A **Fade** of 0.3 s (OBS's default) barely adds anything; a long fade or a stinger adds its whole length to every cut. **Settings**, **Scenes** shows which one OBS uses, and **Activity** names it with each automatic cut. Change it in OBS (Scene Transitions) or on the **OBS** tab (**Transition**); OBS Companion never changes it by itself.
- **See what it sees:** the **Table cameras** card on the **Live** tab shows each camera as **Clear** or **Blocked** with how much of the table it sees, for example "Clear · 92% visible (blocked below 80%)". The watcher rotates through other tables in the background, one source at a time on a separate OBS connection. Those results are marked **Standby** on desktop and in the phone’s camera health.
- **Why it didn't cut:** when a camera is blocked but it doesn't switch, **Activity** (the list button at the top, or **L**) says why: Automation is **Off** or on **Assist**, **Switch scenes** is off, a scene is on the never-touch list, a person is in control, or there's no clear camera and no fallback scene. The same goes into the log file (`%APPDATA%\obs-companion\obs-companion.log`).
- A black or frozen-colour feed (camera unplugged) counts as blocked.
- Lighting changes are tolerated. If you change the cloth or move the camera, calibrate again.

**What it does (mode On)**
- If the scene on air shows a blocked camera, it cuts to the **clearest other camera**.
- If every camera is blocked, it cuts to your **fallback scene**.
- When the camera it left is clear again, it **cuts back**.
- It only switches between the scenes you set up as cameras and the fallback scene. If you've chosen some other scene yourself, it leaves it alone.

**Cue ball (optional, off by default):** turn on **Settings**, **Scenes**, **Switch when the cue ball is hidden** to cut away from the camera on air when it can't see the cue ball but another camera can, for example when someone leans over the shot. It needs two or more cameras set up here. It waits as long as **Cut after the table has been blocked for**, and goes back once the first camera has seen the cue ball again for 4 seconds.
- **Off the table** (pocketed, ball in hand): when no camera sees the cue ball, it isn't "hidden", it's off the table, and nothing cuts around. To show another scene meanwhile, choose it in **When the cue ball is off the table, show** (default: **Stay on the current camera**); it appears after about 3 seconds and the camera comes back when the ball is on the table again.
- The **Table cameras** card adds **Cue ball: seen**, **hidden**, **off the table** or **looking** to each camera, and the phone shows the same under camera health. **Activity** says why each cue-ball cut happened.
- With cue tracking on, the cameras are checked with 640-pixel pictures instead of 320 (about 7 ms of OBS's time each).

**Record camera frames (for testing):** the **Cameras** tab can save what each camera sees as pictures on this computer so the cue-ball finder can be checked on real play. Press **Start recording camera frames** to capture up to twice a second on the background OBS connection. The size for 10 minutes appears before you start (about 64 MB per camera). The bottom bar shows **Recording camera frames** on every tab. It stops by itself after 10 minutes, and **Stop recording** cancels any pending capture. Each recording gets its own dated folder in `%APPDATA%\obs-companion\camera-frames` with a `cameras.json` describing the cameras. The files stay on your computer for you to share. Only a person at the PC can start recording.

**Camera control (pan, tilt, zoom, focus):** works with NDI, VISCA over IP and ONVIF PTZ cameras; **Test connection** finds the right one. Move a camera from the **Cameras** tab and from the phone, in one of two ways: **through OBS** (an NDI PTZ camera added to OBS as an NDI source with DistroAV), or **directly** by its address (any camera on your network that answers VISCA over IP or ONVIF; most PTZ cameras do). Directly adds speed, focus and the camera's own presets. Use one way per camera, not both.
1. On the PC, **Cameras** tab, **Camera control**: your NDI sources are listed. Press **Control this camera**. This turns on PTZ in that source's DistroAV settings in OBS, and moves are saved there (that's how DistroAV sends them to the camera). Nothing on a source changes until you press this.
2. The pad shows what the camera sees, with **ON AIR: moves are live** when it's on air (you can still move it; it just tells you). Hold an arrow to pan and tilt, hold **+** or **−** to zoom, and set **Speed** (1–7). A quick tap nudges. **⌂** (Home) points it at the middle. With the pad selected, the arrow keys, **+**/**−** and **1**–**9** work too.
3. **Presets 1–9:** tap a number to go there. To save one, type a name if you like (**Preset name (optional)**), press **Save preset…**, then the number. Replacing a saved preset asks first.
4. **Invert pan** / **Invert tilt** if the camera moves the wrong way (a ceiling mount). **Stop controlling** puts the source's PTZ setting back to how it was; the camera stays where it is.
- Through DistroAV there's no focus and the camera moves in small steps.

Switching the camera on the desktop pad clears the previous picture. If updates stop, the pad clears the frozen frame and shows **Camera picture stalled. Retrying…**. The camera controls stay available while the picture retries.

**Adding a camera directly (VISCA or ONVIF):** on the PC, **Cameras** tab, **Camera control**, open **Add a camera by its address (VISCA or ONVIF)**.
1. Type a **Name** and the numeric **Camera address (IP)** from the camera's settings page. Use a private IP address on your network, such as one in the 192.168.x.x, 10.x.x.x or 172.16–31.x.x range. You can also press **Find cameras on this network** to look for ONVIF cameras for two seconds. **Use this camera** fills in the form.
2. **Camera presets start at:** 0 for most cameras, 1 for some. There's no connection type to pick: **Test connection** finds it (below).
3. **Picture from OBS source:** the OBS source that shows this camera, for the pad's picture and **ON AIR**.
4. **Test connection** finds how the camera speaks: it asks for the camera's model and version over VISCA over IP (UDP 52381), then raw VISCA on TCP 5678, then UDP 1259, and keeps the one that answers (asking moves nothing). If none does, it tries **ONVIF**. Then **Add camera**. If the camera's connection setting changes later, **Test connection** on it finds the new one and switches over. A camera that stops answering shows **not answering** next to its name, and the pad says so.
5. **ONVIF cameras** need their own login: if Test connection says **Found an ONVIF camera**, type the camera's **username** and **password** (the ones for its settings page, or an operator account), and Test connection again. The login is checked with the camera, then kept encrypted on this PC for your Windows account (Windows DPAPI). It's never in the settings file, never in Activity, and never sent to the phone or an AI. **Login…** on the camera changes it; **Remove** forgets it, and so does changing the camera's address or port (type it again with **Login…**). Most cameras send ONVIF without encryption on your network, so give Companion a camera account of its own (an operator, not the admin) with a long password, if the camera lets you.
- **Advanced**, under the form, lets you choose the connection by hand (only if the camera's manual says so), and the **ONVIF port** (80 for most cameras; Find cameras fills it in).
- The pad works as above, with **Speed** setting the camera's own speed, and **Focus**: **Auto**, **Manual**, hold **Near** or **Far**, and **One-push** (focus now, then hold that focus: handy once the table is framed, so a player leaning in doesn't pull focus). Over ONVIF there's no One-push, and some ONVIF cameras don't offer focus at all; the pad says so.
- Presets are kept in the camera's memory (VISCA: our 1–9 are the camera's 0–8, or 1–9; ONVIF: saved in the camera as **OBS Companion 1** to **9**). **Remove** takes the camera out of camera control; it stops where it is, and its presets stay in the camera.
- A held button keeps the camera moving; letting go, **Stop**, a phone losing Wi-Fi, or closing Companion stops it.
- Only a person moves a camera: the auto director and an AI never do, and an AI can't see camera positions. The phone can use the pad, but choosing which cameras are controlled stays on the PC.

**A preset in one press (panel button):** on the **Buttons** tab, pick the ready-made **Camera preset** (or add a **Camera preset** step to any button), choose the camera and the preset, and save. The button appears on **Live**, on the phone's **Buttons** tab, and works with hotkeys and a Stream Deck, like any other button. Because it moves a camera, only a person can press it: **AI may press** and the automatic triggers are switched off and locked for that button, and Companion refuses them even if they're set some other way. If the preset isn't saved yet, or the camera has been removed, pressing it says so and nothing moves.

**Rack hints (pool):** the preferred camera also notices when the table has been **cleared** (last ball down) and when a **new rack** is set. These appear as hints on the Live tab and to AI assistants: "the table looks cleared: was a game won?". They **never change the score by themselves**. You, or an AI you've allowed to score, decide who won.

---

## 3. Settings

### What automation and AI may control
These switches decide what the companion may do on its own and what an AI may do. **You can always do everything from the control page yourself.**

| Setting | Default | Allows |
|---|---|---|
| Switch scenes | on | camera cuts, fallback, winner scene |
| Write scores into OBS text | on | updating your score text sources |
| Show/hide sources | on | e.g. a sponsor banner, by AI request |
| Replay buffer | on | saving replays (automatically on a match win) |
| Start/stop recording | **off** | AI or automation recording |
| Audio mute/volume | **off** | AI muting, e.g. bar music |
| AI may record scores | on | an AI recording game wins, setting or undoing the score, starting a match |

**Streaming is never on this list.** The companion never starts or stops your stream, and no AI can.

### Scenes
- **Fallback:** shown when every camera is blocked, for example a wide shot, a scoreboard or "Be right back".
- **Winner scene:** shown for a few seconds when a match is won (set the time with **for this many seconds** next to it), then the companion goes back.
- **After you change something, stay hands-off for (seconds):** how long the companion waits after you last changed something in OBS before it acts again. The default is 60 seconds.
- **Never touch:** scenes the companion and AI will never switch to or away from, for example an interview scene.

### Score text sources
Choose which OBS **text sources** show Name A, Score A, Name B, Score B and the race. The companion writes into them on every score change. To use the built-in score bar instead, add a **Browser source** in OBS with the URL `http://127.0.0.1:8765/overlay/score` at 1920×1080.

### Score files
Some scoreboards, Stream Deck plugins and other tools read the score from text files. In **Settings › Score display**, type a folder into **Also write the score as files into this folder** and press **Save settings**. OBS Companion writes these files there straight away and again on every score change:

| File | Holds |
|---|---|
| `name_a.txt`, `name_b.txt` | the players' names, on one line |
| `score_a.txt`, `score_b.txt` | games won |
| `race.txt` | the race (empty when the match is open-ended) |
| `score.json` | all of the above, plus the winner (`"a"`, `"b"` or empty) |

- The folder must already exist on this computer, given in full, such as `C:\Stream\Score`. Network folders (`\\server\…`, or a drive letter mapped to one) aren't allowed, because opening one can send your Windows sign-in to another computer.
- Only these six files are written; anything else in the folder is left alone. Each file is replaced in one step, so a tool never reads half a file.
- If the folder goes away, the activity list says so once and OBS Companion tries again on the next point.
- Empty the box and save to stop. An AI assistant and paired phones can't change the folder.

### Score overlays you already use

If you already stream with a score overlay that has its own control link, OBS Companion can keep that overlay's score in step, so you score in one place. It works with the **Blue Ridge BCA stream overlay** today.

1. On the overlay's own control page, copy its **control link** (the one you'd open to change the score), not the overlay link OBS shows.
2. In **Settings › Score overlays you already use**, paste it, give it a name if you like, and press **Check and add**. OBS Companion reads the overlay once to check the link and changes nothing.
3. Switch on **Keep in step**. OBS Companion asks first, because it then sends its own score and names over what the overlay shows. From then on every score change goes to the overlay too.

- **Test** reads the overlay again and shows what it says, without changing it.
- Event, table, game type and a handicap race set on the overlay's own page are left as they are. OBS Companion sends names, games and the race, marks the match **Final** when someone wins and **Live** when a new match starts.
- **If someone changes the score on the overlay's own page**, OBS Companion doesn't overwrite it. It stops updating that overlay and asks on the Live tab which score is right: **Use the overlay's score** (OBS Companion takes it) or **Send ours**.
- If the overlay can't be reached, OBS Companion keeps only the latest score and tries again. When the overlay answers, it gets the latest score. If the link stops working (for example the keys were replaced on the overlay's admin page), it says so and stops; remove it and add the new link.
- After OBS Companion restarts, it reads each overlay first. If the overlay shows a different score, it asks before sending anything.
- Up to 4 overlays at once.
- The control link works like a password: anyone who has it can change your overlay. OBS Companion keeps it in this computer's keychain, never shows it again, and never writes it to a log. An AI assistant and paired phones can't add, change or switch overlays, and only ever see their name and whether they're up to date.
- One thing OBS Companion can't change: the Blue Ridge BCA overlay's link carries its key in the address, so it can end up in that website's own server logs.

#### Singular and overlays.uno

Singular.live control apps, including overlays.uno scoreboards, work the same way, with one extra step: every design names its fields differently, so you choose once which fields show the names and the score.

1. Copy the app's **shared token**: in overlays.uno, press the `</>` button; in Singular's dashboard, press **i** and look under **URLs and Token**. A full `https://app.singular.live/apiv2/controlapps/…` address works too.
2. Paste it into **Settings › Score overlays you already use** and press **Check and add**. OBS Companion reads the overlay's fields (it changes nothing) and opens **Choose fields** with its best guess.
3. Check each box: **Name A**, **Name B**, **Score A**, **Score B** and **Race**. Names and race are optional; both scores are needed. Press **Save fields**, then switch on **Keep in step**.

- Only the chosen fields are changed, and only when they need to be; logos, colours and everything else stay as you set them in Singular.
- Singular's free plan allows 25 updates a minute. OBS Companion sends only what changed, and if Singular says to slow down, it waits and sends the latest score.
- If the overlay's design changes and a chosen field disappears, OBS Companion stops updating it and asks you to choose the fields again. Changing the fields switches **Keep in step** off until you switch it on again.
- The token works like a password, like a control link: it's kept in this computer's keychain and never shown again.

### Scoring
On the **Live** tab:
- **New match:** enter the names and the race (games needed to win; 0 for no limit).
- **+1** for a game won by A or B.
- **Undo** reverts the last change.

OBS Companion saves the match on this computer after each change. If it restarts, it restores the players, scores, race length and undo history. Restoring the score by itself leaves OBS on its current scene and skips replay saves, winner commentary and score-triggered buttons.

When a side reaches the race, the winner scene can show and OBS can save a replay if its buffer is running. Undoing the win while the automatic winner scene is still on air returns to the table when automation has control. An operator's later cut takes precedence over the original return timer. OBS keeps replays it has already saved.

### LeagueOrbit (optional)
Tick **Follow a LeagueOrbit table** and paste the table's **overlay link code**. Scores and match wins then come from LeagueOrbit. The code only lets the companion **read** the score: nothing is ever sent back with it. This needs LeagueOrbit's companion feed; until LeagueOrbit offers it, keep using LeagueOrbit's own browser-source overlay as usual.

**LeagueOrbit account (coming in a later version).** Settings › LeagueOrbit will offer **Sign in with LeagueOrbit**. It opens LeagueOrbit's own sign-in page in your browser: your password is only ever typed there, never into the companion. Your sign-in is kept in your computer's own password store (Windows Credential Manager, the macOS keychain, or your Linux desktop's keyring), and your plan keeps working without internet for up to 3 days after it last checked. It checks about once an hour, and after being offline (or after your computer wakes from sleep) it checks again within minutes. If your computer's clock is set back, the plan shows as Free until the clock is right. **Sign out** ends the sign-in on LeagueOrbit too, and removes it from this computer even when you're offline. It also takes the LeagueOrbit overlays that need a sign-in out of your ready-made scenes (the free one stays). Uninstalling removes the sign-in as well; on macOS and Linux, run `obs-companion forget-signin` before deleting the program. Until then the page says sign-in is coming, and everything works without an account.



---

## 4. Modes: Off, Assist, On

- **Off:** watch only. Nothing is changed in OBS except what you click yourself.
- **Assist:** the companion suggests ("switch to Side camera: Overhead is blocked") but doesn't act.
- **On:** the companion switches by itself, within the settings above.

The tray icon has the same three choices.

### Local stream buffer

In OBS, enable Replay Buffer under Settings › Output and check the recording folder. In Companion’s **Live** tab, open **Local stream buffer**, choose 30, 60 or 90 seconds, and turn on the switch. Companion starts the OBS replay output and uses that profile’s recording settings. Turn off the switch before changing the length. If OBS already has a replay buffer running, stop it first so the new length can take effect.

The buffer runs independently of the auto director. While streaming, Companion asks OBS to save a local clip when it sees reconnecting, dropped frames, or sustained output congestion. It asks for another clip after recovery to preserve footage from the interruption. The **Save replay** button also saves a clip on demand. OBS writes clips to its recording folder. Clips may be shorter while the buffer fills or when it reaches OBS’s memory limit.

The buffer preserves footage for recovery after the stream. OBS continues to deliver the live stream over the current Internet connection. If OBS restarts and the replay output stops, turn the switch off and back on to start buffering again.

### Switch tables

Open **Buttons › Tables › Add table**. Give each table a name and choose its OBS scene. Use a separate scene for each table so the camera view and overlays stay together.

After **Save table**, choose an **Overlay scene** to see its browser overlays, including overlays from nested scenes or groups. Paste a custom overlay link in **Overlay URL** and click **Add overlay** to use it in that scene. OBS owns the sources, so you can position or edit them there. Removing a table button keeps its scenes and overlays in OBS.

Open **Live** on the desktop or on a paired phone and tap the table name. The table buttons show each match’s players, score and race length or final result. The **Score** panel shows which table you’re scoring. Each table keeps its match and undo history. Start each table’s match after taking it live. Your existing main match is kept separately.

In Studio Mode, tap **Take preview live** to switch the score controls to the next table. Switching to a break scene keeps the last table selected. Companion restores the saved matches and last scoring table after a restart. Returning to a finished match displays its result without running the winner actions again.

For multiple angles of one match, open **Buttons › Tables**, edit the table, and select its **Alternate camera scenes**. Calibrate those scenes in **Cameras**. The auto director looks for a clear angle of the scoring table before using the shared fallback scene. Cue-ball tracking also follows that table. Entering an alternate scene keeps the same match and score, whether the cut was automatic or manual. **Table watch** follows the calibrated angle on air and waits for fresh readings before showing a count. During a cutaway it uses the primary camera if calibrated. Each scene carries the overlays set up for it in OBS. Leave a shared break or winner scene unassigned so every table can use it.

For rack hints, calibrate a camera against each table’s OBS scene in **Cameras**. The hint follows the scoring table. Switching tables, starting a new match, or correcting or undoing the score cancels the remaining steps of an automatic button. Taking control in OBS or switching automation to Off or Assist cancels the current sequence as well. When automatic control returns, new events can start new sequences.

When one score change matches several automatic buttons, Companion runs them in panel order. A button with several matching triggers runs once for that change. A cooldown starts when the button runs and applies to the triggering rule on that table. Each streak length has its own cooldown.

Under **Match automation** on **Live**, **Automatic button** shows the current action and counts down during a wait. Use **Stop sequence** to cancel the remaining steps. The row shows whether the last button finished, stopped, was interrupted, or failed. For a failed step, see **Recent activity** for the reason. Stopping a sequence leaves automation on for future events.

If an automatic replay button is skipped because the buffer was off, Live names the button even if another button runs for the same event. Start **Replay buffer** in **Quick actions** so future triggers can save clips. The notice clears when that button next starts automatically on the table.

Click **Add scoreboard to all scenes** in the table editor to put the table’s score on its main scene and alternate angles. A table with only one scene uses **Add table scoreboard**. Companion keeps existing scoreboards. When an angle has a visible scoreboard placed directly in its scene, Companion can copy its position and crop to the other angles. The results list shows hidden or skipped scenes. You can run it again after fixing a skipped scene. For one scene only, choose that scene and click **Use built-in scoreboard URL**, then **Add overlay**.

The standard Companion score overlay and local score files follow the table selected for scoring. A LeagueOrbit score feed and overlays linked through **Settings › Score overlays you already use** use the main match.

### Smoother scene monitoring

On the desktop **Live** tab, **In-page preview** offers **Smooth**, **Detail** and **Paused**. Smooth targets up to 15 pictures per second at a width of 960 pixels or less. Detail shows larger pictures at 8 frames per second. Actual speed depends on how quickly OBS renders and returns each screenshot. Paused stops the large in-page pictures while keeping the scene controls available.

When Program stays slow or repeatedly hitches over several seconds, **Smooth** tries a smaller picture. A single brief hitch keeps the current size. Smooth can step back up after sustained, steady updates. Studio Preview follows the same size limit while it shows the on-air scene, so both monitors can share captures. Choose **Detail** to use the monitor’s full preview size.

Turn on **Preview stats** to see each active monitor’s measured frame rate, requested frame rate, and picture dimensions. The numbers describe the pictures updating in your browser. Companion measures the frames it already receives.

**Longest gap** shows the biggest pause between picture updates in the latest sample, including a pause still in progress. The readout updates once a second. A long gap can reveal a brief hitch even when the average FPS looks steady.

**Slowest OBS capture** shows how long Companion waited for the slowest screenshot it displayed in that sample. Compare it with **Longest gap** to see whether a slow OBS screenshot coincided with the pause in the browser.

In Studio Mode, **Pause Studio picture** stops the standby scene’s live screenshots while Program keeps updating. The standby scene name stays visible, and you can still queue a scene or click **Take preview live**. Click **Resume Studio picture** to see it again. The browser remembers your choice.

Program and Studio Preview share each screenshot when they show the same scene at the same size. Viewers of the same monitor can also reuse a larger capture up to 960 pixels wide when it keeps up with their requested frame rate. Companion sends them a smaller copy at their requested size. Program and Studio can use separate OBS connections, so a slow Studio response leaves Program free to receive frames. The monitors take turns on the same connection if OBS refuses the extra one. Scene tiles can use a smaller copy of the picture already shown in Program or Studio Preview. Companion spaces out the remaining thumbnail captures while a live preview is open and uses the background OBS connection for them. Tiles keep their last picture while waiting for a refresh, and tiles that have waited longest get the next turn. The monitors discard captures that finish after a cut, and a viewer that stops reading releases its preview slot.

Companion sends new and changed thumbnails during a refresh. While a live monitor is open, it checks repeatedly unchanged tiles less often. A changed picture restores that tile’s normal refresh interval.

When OBS takes too long to keep up with separate screenshots, Companion slows Studio Preview to give the on-air Program picture more time. Studio Preview resumes its normal capture schedule as screenshot demand drops.

If Program or Studio Preview stops receiving pictures for three seconds, that monitor clears the frozen picture, shows **Picture stalled. Reconnecting…**, and retries automatically. Score and scene controls stay available as long as Companion remains connected. Hidden and paused monitors stop retrying.

For full-motion monitoring on the OBS computer, choose **Program**, **Studio preview**, **Multiview** or an individual scene under **OBS window** and click **Open OBS window**. OBS renders its projector window directly. Close that window in OBS when finished. [OBS projector guide](https://obsproject.com/kb/power-of-projectors)

To monitor another computer over the venue’s LAN, use an NDI monitor with OBS’s DistroAV output if it is set up. The output is a separate video feed from the Companion browser preview.

### Favourite and hidden scenes

With many scenes, keep the ones you use at the top of the Live tab and tuck the others away. Press **Arrange scenes** above the scene tiles. Each tile then has two buttons:

- **☆ Favourite**: the scene stays at the top. Press it again to undo.
- **Hide**: the scene moves into **Hidden scenes** below the tiles. Open that list to pick a hidden scene, or press **Unhide**.

Press **Done** (the same button) when you've finished. While arranging, tapping a tile doesn't switch scenes.

- Each group keeps OBS's own order.
- Each tile keeps its OBS number, so the **1**–**9** keys, hotkeys and Stream Deck buttons switch to the same scene as before, hidden or not.
- If the scene on air is hidden, the list's heading says "one is LIVE".
- The marks are saved in OBS Companion by scene name; your OBS files aren't changed. A renamed scene shows as an ordinary one, so mark it again. A new scene given an old marked name gets that mark.
- The phone app shows the same groups and has its own **Arrange scenes** button (it needs OBS Companion 0.8.3 or later on the PC). An AI assistant can't change the marks.

### Keyboard and display

**Program picture:** the **Live** tab's on-air picture is a series of small snapshots from OBS (up to 8 a second). It pauses while the window is minimised or you're on another tab, so OBS isn't asked for pictures nobody sees, and it picks up again when you come back. Several open control pages share the same snapshots.

Everything on the control page works from the keyboard: **Tab** moves between controls (the focused one has a blue ring), and **Enter** or **Space** presses it. **Esc** closes a dialog. When you're not typing in a box, these shortcuts work too:

| Key | What it does |
|---|---|
| **1**–**9** | Switch to scene 1–9 |
| **Shift**+**1**–**9** | Press custom button 1–9 |
| **Space** | Transition (in OBS Studio Mode) |
| **A** / **B** | +1 game for player A / B |
| **Z** | Undo the last score change |
| **R** | Save a replay |
| **M** | Change mode: Off › Assist › On |
| **L** | Show the activity log |
| **?** | Show these shortcuts |

### Hotkeys (while OBS or a game has the focus)

The shortcuts above only work while this page has the focus. To use them while you're in OBS, a game or anything else, open **Settings › Hotkeys** and switch on **Use the shortcuts while OBS or a game has the focus**, then press **Save settings**. Hotkeys work on Windows only for now.

- The keys add **Ctrl**+**Alt**+**Shift** to the page's shortcuts: **Ctrl+Alt+Shift+1**–**9** switch scenes, **Ctrl+Alt+Shift+F1**–**F9** press custom buttons, and **Ctrl+Alt+Shift+Space**, **A**, **B**, **Z**, **R** and **M** do what **Space**, **A**, **B**, **Z**, **R** and **M** do on the page.
- **Change the keys** lists every hotkey. Type another combination, such as **Ctrl+Alt+F5**, or leave a box empty for no hotkey. A combination needs **Ctrl**, **Alt** or **Win**, except **F13**–**F24**, which macro pads and Stream Deck can send on their own.
- While OBS Companion runs, these combinations work only for it, not in other programs. If another program already uses one, the card says so; choose another key, or switch hotkeys off and on again after closing that program.
- A hotkey is you pressing a key at this computer, so it does what the page's shortcut does. A mistake, such as a scene number you don't have, is shown in the activity list.
- No hotkey starts or stops your stream or a recording, and an AI assistant can't press or change hotkeys.

### Stream Deck and macro pads

A Stream Deck (or any macro pad that can send key presses) works through the hotkeys above, so switch them on first.

1. In **Settings › Hotkeys › Change the keys**, note the key for each thing you want on a button. You can also give an action a key the keyboard doesn't have, such as **F13**–**F24**, so it can never clash with another program. Press **Save settings**.
2. In the Stream Deck app, drag **System › Hotkey** onto a button and press that same combination in its **Hotkey** box (for F13–F24, choose it from the box's list).
3. Press the button: OBS Companion does it, and the activity list says so if it couldn't (for example "there's no scene 9").

Stream Deck sends only a key press. It holds no OBS Companion key and can do only what a hotkey can, so it can't start or stop your stream or a recording.

In the overlay editor, **Tab** reaches each item on the canvas: the **arrow keys** move it (**Shift** moves further), **Alt**+arrows resize it, and **Delete** removes it.

The sun/moon button at the top switches between the dark and light theme. Until you choose one, the page follows your computer's light or dark setting. Text in both themes meets the WCAG AA contrast level, and animations are reduced when your computer asks for less motion.

---

## 5. Connecting an AI assistant (MCP)

Any assistant that supports **MCP** (desktop AI apps, coding assistants and many others) can work with the companion **while it's running**.

**Assistants that start a program** (most desktop apps): add an MCP server with
- command: the full path to `obs-companion`
- arguments: `mcp`

**Assistants that connect over HTTP:**
- address: `http://127.0.0.1:8765/mcp`
- header: `Authorization: Bearer <AI key>`

The AI key is in the file `ai-token` in the companion's settings folder:

| System | Folder |
|---|---|
| Windows | `%APPDATA%\obs-companion` |
| macOS | `~/Library/Application Support/obs-companion` |
| Linux | `~/.config/obs-companion` |

**What the assistant can do:**
- read the status, the score and the camera views;
- switch scenes;
- record game wins, set or undo scores, start a new match;
- save replays;
- show or hide sources, mute audio, start or stop recording (only if allowed in Settings);
- analyse your OBS setup.

**What it can't do:**
- start or stop streaming;
- turn automation **on** (it may only turn it off);
- take control back from you;
- touch never-touch scenes;
- change settings or calibrate cameras;
- see your LeagueOrbit code.

To stop an AI recording scores, untick **AI may record scores**.

---

## 6. Safety model

**You always win.**
- Anything changed in OBS that the companion didn't do (a scene click, a source toggled, a text edited) means a person is in control. The companion and any AI pause until you've been idle for the time you set, or until you click **Resume now** (in the bottom bar).
- People beat AI, and AI beats automatic rules.

**Streaming is human-only.** Nothing in the companion can start or stop your stream.

**Your computer only, by default.**
- The control page and API listen on this computer only (127.0.0.1).
- Websites can't control it through your browser: requests from other sites, and pages that try to trick the browser with their own domain name, are refused.

**Keys.** Two random keys live in the companion's settings folder, which only your user account can read:

| Key file | Used by | Notes |
|---|---|---|
| `api-token` | You and your tools | Full control. Keep it private. |
| `ai-token` | AI assistants | Always treated as an AI, whatever it claims. |

**Signing in to the control page.** The tray icon and `obs-companion open` pass a one-time sign-in code in the part of the address after `#`. Browsers never send that part to any server. The page trades the code for a sign-in cookie that other sites can't use. Other people using the same computer can't sign in, because they can't read your key files.

**It checks it's talking to itself.** Before sending a key, the tray and the AI bridge check that the program answering is really your OBS Companion. A program that took over its port gets nothing.

**OBS password.** It is read from OBS's settings on this computer and kept in memory only.

**A note on AI assistants with full computer access.** Some AI tools can run any program or read any file as you (coding agents often can). Such a tool could read your `api-token` and act as you. Give those tools the same trust you'd give a person at your keyboard, or run them under a separate account.

### Music (AI Music app)
Royalty-free background music from the AI Music app on the same computer. It's off until you turn it on.

1. Start the AI Music app, then in Companion go to Settings → **Music** and turn on **Use the AI Music app**. The card says *Connected* when Companion finds it.
2. **Per scene:** pick a style and mood or choose **Stop music**. The choice takes effect when the scene goes live, whoever switched to it. New styles change at the next bar. During rapid cuts, Companion skips queued music choices for scenes you already left. Use *(leave music as is)* to keep the current playback when a scene goes live.
   If the music app is still starting, Companion retries the scene's cue while the scene stays on Program. Recent activity shows when the cue is waiting and when it succeeds.
   On **Live**, the Music row under **Match automation** shows whether the current scene’s cue is waiting, accepted, skipped, failed, or unconfirmed. If the music app did not confirm a cue, check playback in the **Music** tab.
   Use **Skip music cue** to cancel a queued cue for the current scene, even while the music app is unavailable. Later cuts can still run their configured cues.
2b. **Hearing it on stream:** OBS only plays the music if it has a source for it. In the **Music** tab, step **2. Music in OBS**, click **Add music to OBS** (it adds a source called **AI Music** to your scenes). The sound library in step 3 is optional.
3. **Buttons:** add a **Play music** or **Stop music** step to any button. An AI assistant can only change music by pressing a button you've marked "AI may press".
   Companion's playback controls and button steps wait for any request already sent to finish. A successful command then replaces queued styles from earlier Program scenes. A later cut can still select its mapped style.
4. **Commentator:** with **Turn the music down while the commentator speaks** on, the music dips (−12 dB by default) and comes back afterwards. If Companion closes mid-line, the music app restores the level by itself within 30 seconds.

**Music tab:** pick a style with one click, add or remove instruments for the music that's playing, mute a part with its switch, and save the result as your own style. Changes mix in over a few seconds at the next bar. **Full editor** opens the music app's own editor inside the tab. It also has a **Sound library** panel (to download the larger sound set) and tune settings. Instruments whose sound library isn't installed yet are greyed out and say so. A paired phone has the same Music panel.

**Music engine:** Companion's installer can include the music engine (it asks, only when the engine file is next to the setup program). Turn on **Start the music engine with Companion** and Companion starts it for you, and stops it when Companion closes. It never stops an engine you started yourself. The large sound library is a separate download; without it the engine uses a built-in synthesized sound.

Safety: Companion only talks to the music app on this computer. It checks the app's identity before sending its key, and never shows or logs the key.

### AI commentary: player intros and stats lines
Settings → **AI commentary**. The commentator is off until you turn it on, and so are player intros.

1. Turn on **Player intros and stats lines**. Companion writes lines from the matches finished on this computer tonight, for example "Ana, who has won 2 of 3 matches tonight." or "Ana has won 3 matches in a row tonight." A player with no finished match gets "Ana, playing a first match tonight." Nothing comes from anywhere else, and nothing is sent anywhere.
2. Read each line under **Lines to review** and press **Approve** or **Reject**. Only approved lines are ever said: the player's intro after "Next up…" when a match starts, and one stats line after a match is won.
3. An approval is for those exact words. When a number changes (Ana wins another match) or you change how a name is said, the new line shows as **Not reviewed** until you approve it. Undoing a winning game takes that match back out of tonight's record.
4. **New night** clears tonight's matches. Your approvals are kept, so a line like "Ana, playing a first match tonight." doesn't need approving again next week.

Names caught by the word filter get no lines. Only a person at this computer can review lines or start a new night: an AI assistant and the phone app can't.

### Match automation

On **Live**, **Match automation** shows the scoring table’s camera observation and whether music cues and commentary are configured.

1. Use **Camera setup** to calibrate the table outline in a clear shot. **Table watch** shows movement, likely rack states, and when the camera needs a clear view. When no fresh table reading arrives for three seconds, Live shows **Camera reading delayed** and clears the visible ball count until the view settles again. Camera calls and rack-based music cues wait for two matching checks after the last movement. For cue-ball visibility, enable **Switch when the cue ball is hidden** in Settings.
2. Use **Music setup** to enable the music app, start its engine, and add the music source to OBS from the **Music** tab. Then use **Music cues** to choose **Music at match start**, **Music between racks**, or **Quiet for the break**. Choose a style for each play cue and save the button. Automatic buttons run while the director is **On** and has control.
   Open **Music levels** and enable **Turn the music down during table play** to lower background music by 8 dB while the table is moving on its calibrated scene. The reduction ends after two still checks. This setting follows the automatic director and works alongside the commentator’s own music reduction.
   In **Microphone for music ducking**, choose an OBS input to lower the music by 12 dB. Use **Live microphone level** to compare room noise with normal speech. Set **Microphone threshold** between the two, and use **Quiet time before restoring music** to keep the music low through short pauses. The defaults are −35 dBFS and 0.7 seconds. This works while you’re controlling the cameras yourself.
   For a suggested threshold, open **Calibrate microphone** and measure two seconds of room noise and three seconds of normal speech. Choose **Use suggested threshold** if the levels look right, then save your settings. The check uses the selected input’s OBS meter readings.
3. Use **Voice settings** to enable **Speak short match calls** and add the voice to the OBS scenes you use. During an active match, you can hear **A rack appears set**, **A rack opens and the balls settle**, or **The table looks clear**. The rack-opening call requires a clear view from the set rack through the balls settling. Pick your microphone under **Don't talk over**. Calls wait for a short quiet gap and stop if someone starts speaking. If you selected the same mic under **Microphone for music ducking**, commentary uses its calibrated threshold.
   From **Match automation**, use **Mute voice** to stop commentary and clear waiting calls. Use **Enable voice** when you want automatic calls again.
   **Add the voice to this scene** shares one OBS audio source across your table scenes. Taking another table live stops the previous table's score calls. Camera calls stop when their view leaves the program. Changing Studio Preview keeps the current commentary going.
   Undoing or correcting the score and starting a new match stop automatic commentary from the previous score. The next valid call uses the updated score or players.
4. Enable **Save break replays** and start **Replay buffer** in **Quick actions**. Companion asks OBS to save a clip when the calibrated program scene shows a set rack opening and the balls coming to rest. A scene cut or blocked view skips that break. **Replays** must be allowed in Settings and the automatic director must be in control. OBS uses its current replay buffer length and recording folder.

**Quick actions** shows when Companion has asked OBS to save a replay, including requests from automatic buttons. If OBS hasn’t reported a new file after 10 seconds, the status says so and can still clear when a file arrives later. The latest filename OBS reports appears below, including saves made in OBS itself. Use the filename to find the clip in OBS’s recording folder. When Companion reconnects, it also checks OBS for the last replay it saved.

Mark all four corners in order around the playing surface to let **Table watch** estimate how many separate balls it sees, including the cue ball. The count appears after the balls settle. It is hidden if the view is blocked or too small, or if the watcher cannot separate nearby shapes. Use the score controls to confirm who won a game.

Start a match and take a calibrated table camera live. In **Score**, choose **Mark winning ball** while the table is still. Click the ball that can win the current game and wait for **Watching the marked ball**. Companion looks for that ball to disappear during a shot and for fewer balls to be visible after play settles. Similar-looking balls can make the mark ambiguous.

Use **Remark winning ball** to replace the selection. The current mark stays active until the new selection is accepted. Use **Clear mark** to stop watching. Review any hint before recording the winner.

Each table keeps its own mark for the current game. Companion restores it after a restart when the saved game and camera calibration still match. Switching tables, cutting away, or temporarily losing the OBS connection pauses tracking. When that table’s original camera returns, Companion looks for the ball again and waits for fresh, settled readings. Use **Remark winning ball** on another calibrated angle to move the mark to that view. A score change clears the mark for that table.

When **Remark winning ball** opens, a double ring highlights the current ball if Companion can identify it in the fresh camera picture. Click the double ring to keep the mark, or click another ball to replace it.

The marked-ball hint shows a corner or side-pocket note when Companion sees the ball approach one. It also flags a possible scratch when the cue ball appears to disappear on the same shot.

If **Replay buffer** was already running, use **Save shot replay** on the marked-ball hint while the shot is recent. Look under **Quick actions** for the filename OBS reports.

Use **Review camera frames** to compare the last frame where Companion saw the marked ball with the settled table afterward. The circle shows where the marked ball was last seen. You can review these stills with the replay buffer off.

For an 8-ball match, turn on **Watch for 8-ball finish** for the scoring table. With a calibrated camera on air, **Possible 8-ball finish** appears near the score if a black-looking ball disappears during a shot and the settled ball count drops. The hint includes a corner note when the camera saw the ball approach a table corner before disappearing. Review the shot and use the score controls to record a win. The switch is saved separately for each table.

To include side pockets in the hint, open **Camera setup**, mark the four corners in order, and use **Long rail** to select the numbered pair of rails with side pockets. The selected rails are highlighted on the frame. Save the camera, then repeat for other table angles you use.

The finish hint asks you to check for a scratch if the cue ball also disappears during the shot. If the 8-ball candidate and cue ball were the last two visible balls, Companion also needs to see one of them approach a pocket before it can show the hint.

If **Replay buffer** was running during the shot, use **Save shot replay** while the hint is visible. It asks OBS to save its recent program output. Check **Quick actions** for the filename OBS reports, then open the clip from your OBS recordings folder to review the shot.

In **Voice settings**, turn on **Fewer balls visible after a shot** to hear the new estimate during play. The camera needs a settled count before the movement and another within 15 seconds, in the same game and on-air scene. The line reports how many balls are visible. Use the table view to judge pocketed balls and scratches.

### Phone app (Companion for Android) (coming soon)
> **Coming soon.** The Android app is in testing and isn't published yet. This section describes how it will work.

Control the stream from a phone on the same Wi-Fi as the PC.

**Pair a phone (once):**
1. On the PC: Settings → **Phones** → turn on **Let paired phones control the stream**, then press **Pair a phone**. A QR code and an 8-character code appear for 5 minutes.
2. On the phone: open Companion → **Scan the QR code**. No camera permission is needed. If scanning isn't possible, open **Type it in instead** and enter the PC's address, the fingerprint shown on the PC and the code.
3. The phone appears in the PC's list of paired phones. **Unpair** removes it at once.

**What the phone can do:** everything a person at the PC's control page can do: switch scenes (you take control from the auto director; **Hand back to auto** returns it), score, buttons, audio meters, director mode, recording and replays, camera health, and sending photos to the media library and showing them on the current scene. **Go live / End stream** always asks you to confirm.

The phone’s **Live** picture targets up to 10 updates per second at up to 960 pixels wide. It can share the desktop’s Program preview or another phone’s picture at the requested size or a smaller one. This saves OBS from taking a separate screenshot for each device. After a scene cut the phone waits for a picture from the new scene. It stops requesting pictures when you leave **Live**. Older Companion servers use the original snapshot preview.

If the phone’s picture stays slow or repeatedly hitches, it tries a smaller size and can step back up after steady updates. It can also try a smaller size when the first picture times out. When a running desktop preview supplies a bigger picture, Companion can send the phone a smaller copy and save a second OBS capture.

The Android app reuses its secured connection for preview frames. It cancels the old download when you switch scenes or leave **Live**, and scene and score commands can run while a picture is downloading.

If the preview stops updating while Companion is connected, the phone shows **Picture stalled. Retrying…**. Repeated preview failures leave more time between retries. A new picture brings back the usual update rate.

Use **Pause picture** on the phone’s **Live** tab to stop downloading pictures. The on-air scene name and controls stay available. The picture stays paused through scene changes, tab changes, and a PC reconnect. Tap **Resume picture** to start downloading frames for the current scene.

**Score:** besides +1 and Undo, **Correct score** sets both numbers at once (0–999), for example after a missed game. **New match** and **Correct score** open one at a time.

**Score overlays:** if a score overlay you already use (Settings › Score overlays on the PC) asks **Which score is right?**, the phone shows the same question at the top of the **Live** and **Score** tabs, with **Use the overlay's score** and **Send ours**. TalkBack reads it out when it appears. Adding, removing or setting up overlays stays on the PC.

**Stream health:** while you're live, the **Live** tab warns when the stream is struggling (for example dropped frames on a slow connection), in the same words as the PC. It never shows your stream key or server.

**OBS Studio Mode:** when Studio Mode is on in OBS, tapping a scene puts it in the **preview** (marked "preview", and TalkBack says "in preview") instead of on air. **Take preview live** sends it on air with OBS's transition. Turning Studio Mode on or off stays on the PC.

**Cameras card:** once the ready-made scenes are set up on the PC (OBS tab), the **Live** tab shows a **Cameras** card: a small picture of the layout, which camera is main and which is picture-in-picture, and a **Swap cameras** button. One tap switches to the other camera scene ("Camera 1 (PIP 2)" ↔ "Camera 2 (PIP 1)"). Like any scene switch, this takes control from the auto director until you press **Hand back to auto**. Moving the picture-in-picture box, the border, the logo slots and the overlays are set on the PC.

**Camera control:** cameras the PC controls (Cameras tab, **Camera control**) appear on the **Live** tab as **Camera control:** followed by the camera's name. Tap one for the pad: the camera's picture, hold-to-move arrows, **+**/**−** zoom, **Speed**, **⌂** Home and presets 1–9 (**Save preset…**, then a number; replacing asks first). **Back** returns to Live. For a camera added directly (VISCA over IP), **Focus** buttons appear too: **Auto**, **Manual**, hold **Near** or **Far**, and **One-push**. In landscape and on a tablet the picture and the pad sit side by side; in demo mode the demo banner shrinks to a small **Demo** tag while the pad is open. If the phone loses Wi-Fi mid-move, the camera stops by itself within a third of a second.

The pad clears the old picture when you switch cameras. If the selected camera’s picture stops updating, the pad clears the frozen frame and shows **Camera picture stalled. Retrying…** while the PC connection and camera controls stay available.

**TalkBack and large text:** every control has a spoken name, the on-air scene and the selected Auto director mode are read as selected, and the phone reads out changes made elsewhere (the scene on air, the score and a win, the mode, the stream going live or ending) as well as its own messages. Text and buttons meet the WCAG AA contrast level.

**What it can't do:** see secrets (it shows only whether the LeagueOrbit code is set), change settings or security, pair other phones, install or delete graphics packs, or check for updates. Those stay on the PC.

**Security:** the phone talks to the PC over encrypted TLS on port 8767, and only to the exact PC it paired with (it checks the certificate fingerprint from the QR). The phone keeps its key in Android's encrypted storage, and the PC stores only a hash of it. Pairing attempts are limited to 5 a minute per device. If the phone says *"This isn't the companion you paired with"*, the PC's certificate has changed: unpair and pair again, and if you didn't reinstall the companion, check your network.

**Troubleshooting:** the phone must be on the same network as the PC, and Windows may ask you once to allow OBS Companion through the firewall on private networks. **Look for PCs on this network** finds PCs that have phones turned on.

If the phone shows **PC unreachable**, scores and other values are from the last update. The phone refreshes the preview and status badges when it reconnects. **OBS not connected** means the phone can still reach the PC and OBS Companion has lost its connection to OBS.

If the Phones section says **"phones are off: the phone certificate … can't be loaded"**, the file the phones trust is damaged. The companion leaves it alone so your paired phones aren't cut off without warning. Restore `tls-cert.pem` and `tls-key.pem` from a backup, or delete both files (the message names the folder), restart the companion and pair the phones again.

---

## 7. Troubleshooting

| Problem | Fix |
|---|---|
| "Not connected to OBS" | Is OBS open? Is the WebSocket server enabled (section 1)? OBS's Safe Mode doesn't start it: restart OBS normally. |
| "Can't reach OBS Companion" | The desktop page is retrying its connection to Companion. The preview and live indicators clear and any score shown is from the last update. If Companion has restarted and asks you to sign in, open the control page from its tray icon or run `obs-companion open`. |
| "Not signed in" | Open the page from the tray icon or with `obs-companion open`. |
| Cameras never show blocked | Recalibrate with the table clear; outline only the playing surface. |
| Cuts away when nothing is in the way | A busy cloth or strong shadows. Recalibrate, or outline a smaller area. |
| The companion doesn't act | Mode must be **On**, **Switch scenes** must be allowed, and the page shouldn't say "A person is in control". |
| AI says "isn't running" | Start OBS Companion first. AI assistants talk to the running app. |
| Where's the log? | `obs-companion.log` in the settings folder (section 5). When it reaches 5 MB it becomes `obs-companion.old.log` and a new one starts, so the one before is always there too. |
| Activity says the settings file couldn't be read | The file was damaged (for example, edited by hand, or a disk problem). OBS Companion started anyway: with its defaults, or keeping everything it could read. The old file is kept in the settings folder as `settings.json.damaged-<date>-<time>`; nothing was deleted. Set things up again, or send the old file with a support request. |
