# Changelog

Each version's section becomes the notes the app shows for that update (`npm run release:manifest`). Write it for players, not developers.

## [0.2.0]
**Happy New Year!** 🎉 Thank you for using Nyarchive. I hope 2027 brings you lots of great clips (=^･ω･^=)

### New
- **A new playback engine for the Editor's preview:** jumping around and dragging the playhead are much faster, and several videos at once stay in step. It's on for everyone, also after this update. If a picture looks wrong or playback isn't smooth, switch to Standard in Settings → Editor → Preview playback, and back whenever you like. Your projects, edits and exports are the same with both. I could only test it on one PC with an NVIDIA card, so if you have AMD or Intel graphics, please tell me how it goes.
- **It asks when something's wrong:** if the new engine keeps having problems on your PC, Nyarchive suggests Standard once and tells you why. It never switches by itself. If Nyarchive closed all of a sudden while the new engine was playing, the Editor asks at the next start which one to use.
- **Ripple, roll, slip and slide:** four new timeline tools (B, N, Y, U; V selects again). A note at your mouse shows how far you've gone and what's in the way, and one Undo takes it back.
- **Ripple all tracks:** a switch above the timeline moves everything behind an edit along with it, markers too. Switch off the sync lock of a track that should stay where it is.
- **J, K and L:** play backwards, stop and play forwards. Press J or L again for 2×, 4× and 8×, or hold K and press one of them to go a single frame. Backwards plays without sound.
- **Your own keys for the Editor:** change 36 of its shortcuts in Settings → Hotkeys. If a key is already taken, it tells you by what.
- **Curve editor:** shape how a keyframe speeds up and slows down by pulling its handles, or pick a ready-made curve. The button for it is next to the keyframe button and lights up once there is a keyframe.
- **Animate more:** crop, all colour sliders, blur, sharpen, vignette and grain can have keyframes now.
- **LUTs:** load a `.cube` file onto a clip and choose how strong it is. Keep the file where it is, your project only remembers the place.
- **Blend modes:** nine ways to mix a clip with what's below it, such as Screen, Multiply and Overlay.
- **Masks:** show only a round or square part of a clip, or everything around it, with an edge as soft as you like.
- **New transitions:** wipe, slide and zoom, next to crossfade and fade through black. Wipe and slide go in four directions.
- **Transitions right on the timeline:** click the + where two clips meet to add, change or remove one. If a transition couldn't be seen there, for example a crossfade in a recording you only cut in two, the Editor tells you why.
- **Volume lines:** drag the line on a clip's sound to make it louder or quieter, and Ctrl+click it to add a point.
- **Text:** letter spacing and line height.
- **Undo after reopening:** the Editor remembers your last 1,000 steps of a project, so you can still undo when you open it again tomorrow. The Photo Editor does the same with its last 100. That works for recovered edits too. The steps stay on your PC and are not in the project file. Only the projects you used last keep them.
- **Choose where projects go:** pick your own projects folder in Settings → Storage. Save keeps using the place you picked for a project; the "Save as" button next to it, or the one in the notification, lets you pick another folder or name. The notification can also show you the folder.
- **Save drawings as projects:** the Photo Editor can save everything you did to a picture (layers, strokes, texts, removed objects) in one `.nyadraw` file, so you can go on with it later or on another PC. The picture itself is inside. "Save project" asks where to every time, and Ctrl+S saves straight into the project that's open.
- **Nothing drawn gets lost:** the Photo Editor asks before you open something else over unsaved changes, and older versions of a saved project are kept in the backups folder.

### Better
- **Smoother timeline:** scrolling, zooming and dragging stay quick with hundreds of clips.
- **Edit while it plays:** cutting or changing a clip no longer interrupts playback.
- **Smoother playback:** the preview gives your graphics card less to do, most of all on monitors with a high refresh rate, and the timeline's detailed pictures wait until you pause.
- **Playback on a busy PC:** if the new engine can't keep up, it shows smaller pictures for a moment and the sound goes on. When you pause, you see full quality again.
- **Long exports:** projects with 200 and more clips no longer fill up your memory. One with 500 clips stayed under 3 GB in my test.
- **Autosave you can trust:** it now saves at the latest 30 seconds after a change even while you keep editing, tells you if it can't, and saves the last change before Nyarchive closes or updates.
- **More undos:** 1,000 steps in the Editor instead of 200, and 100 in the Photo Editor instead of 30.
- **Open project** shows videos and picture projects too, not only Editor projects. Each one opens where it belongs.
- **Recent projects** moved up on Home and lists your picture projects as well.
- **Many unsaved edits** no longer fill up Home: you see the newest one, and the others with one click.
- **Pen pressure:** lines run out thinly, their edges are even, and long strokes stay fast. A hand or finger on the screen no longer keeps the pen from drawing. I don't have a drawing tablet, so I tested this with a simulated pen only.
- **Volume mixer:** Nyarchive shows up with its own name and icon instead of "Microsoft Edge WebView2". In the Xbox Game Bar (Win+G) you see a second one, "Nyarchive (recording)", as soon as system sound is recorded. The Game Bar lists every program that records it, and I found no way around that.
- **Update notes** are shown with headings and lists.

### Fixed
**Exports**
- **Same colours as the preview:** many recordings, pictures and texts came out with slightly different colours. If you export an old project again, it can look a little different from before: that's the picture the preview showed all along. Exporting such recordings takes a bit longer now.
- **Colour sliders:** the preview only came close to what they do in an export. Now both show the same.
- **Shadows and highlights:** lifted shadows and lowered highlights were missing.
- **Blur on a zoomed clip** only blurred sideways.
- **Exports that stopped** when a clip had a zoom together with a fade, a rotation, sharpen, blur or a vignette.
- **Exports that hang** are stopped with a message after two minutes without any progress.

**Editor**
- **Sound in the preview** came a little late, and the picture ran behind it.
- **The preview comes back** after your graphics driver was reset or updated.
- **"Exact frame"** was too dark, and showed the wrong moment for .ts and .mts videos.
- **A paused video** could show the picture just before the right one.
- **Freeze frames** of HDR videos were pale. Make old ones again to get the right colours.
- **Clips no longer disappear for a moment** when you zoom the timeline.
- **The length shown on a clip** could stretch across the whole clip.
- **Ripple delete** could leave a video's sound where it was.
- **Transition length:** changing it now changes the video's sound as well.
- **Save after Undo:** if you had saved a project under a new name and then went back a few steps, Save wrote over the old file.

**Everything else**
- **Replays and recordings without system sound:** turning down or muting the wrong Nyarchive in the volume mixer made your recordings quiet or silent, even after a restart. Nyarchive now puts it back to full by itself, also while it records.
- **Layer numbers in the Photo Editor:** a new layer no longer gets a number that's already taken.
- **File properties:** the copyright line of the program had broken characters.

Projects can't be opened in 0.1.9 any more once they use wipe, slide or zoom, a curve, keyframes for crop, colours or effects, a LUT, a blend mode, a mask, or the new text spacing. All others still can. When you save an old project with one of them for the first time, Nyarchive keeps its last old version in the backups folder.

## [0.1.9]
### New
- **Record one window:** pick a game or program in Settings → Capture → Record, and only that window is in your replays and recordings, even when something covers it. While it's minimised or closed, the recording waits.
- **GIFs from videos:** click "From a video" in the GIF Maker, pick the part you want, and choose the frame rate, size and speed. You see roughly how big the file will be and can preview the finished GIF before saving.
- **GIFs that fit a file size:** type a target size and click "Fit to size". Nyarchive finds the best colours and size that stay under it. You can also keep only every 2nd, 3rd or 4th frame for a much smaller file.
- **Move and resize on the preview:** drag text, pictures, GIFs and videos in the Editor, pull a corner to resize them, or turn them with the knob. They snap to the edges, the centre and each other. Select several to move them together or line them up.
- **As many tracks as you like:** add, rename and reorder video and audio tracks. Drag a clip up or down to another track to put it in front or behind.
- **Mute a track:** the speaker button silences a track in the preview and in your export.
- **Video only or audio only:** choose which part of a video goes onto the timeline.
- **Better markers:** each one has a flag on the timeline that you can click to name, colour or delete it.
- **Easier timeline:** zooming keeps the playhead in place (or your mouse, if you prefer), the middle mouse button moves the view, and every clip shows its length.
- **More for drawing:** paint only over what is already there with Alpha Lock, merge layers, move around with the Hand tool, and use pen pressure and the eraser end of a drawing tablet.
- **Effects on your graphics card:** frame interpolation, motion blur and strong noise removal can finish several times faster. New interpolation and motion blur effects use it by themselves on NVIDIA RTX cards.
- **"Photo, faster" for AI upscaling a clip:** at 2×, it takes about a quarter of the time of "Photo". Fine texture comes out softer.

### Better
- **Faster pictures and GIFs:** a 16× upscaled picture took 8 seconds instead of 20 in my test, and large GIFs save two to four times as fast.
- **Less waiting:** the first fill in Remove object, AI smooth motion, reversing a clip, size targets in the Compressor and the timeline's pictures are all quicker.
- **Less work in the background:** a GIF left open in the GIF Maker no longer keeps your processor busy while you're on another page.

### Fixed
- **Recording on AMD graphics:** on some AMD laptops recording stopped right away. Nyarchive now tries other ways to record and switches to the processor if none of them work. I couldn't test this on a real AMD card yet, so if you have one, please tell me how it goes.
- **Laggy recordings with a camera overlay:** on a busy PC, a webcam overlay could pull a 60 fps recording down to 5-15. It's now much smoother, but can still drop frames while a game uses your graphics card fully.
- **Instant Replay keeps going:** it could switch itself off when you locked Windows or updated your graphics driver. Interruptions, such as a game changing its display mode, also leave much smaller gaps.
- **Clips start with a picture:** saved clips could begin with up to a second of sound over a black or frozen picture.
- **No clip gets lost:** saving two replays or screenshots right after each other keeps both, and a clip is still finished if your graphics card can't add the watermark.
- **The start sound stays out of your microphone:** a headset could pick it up at the beginning of a recording.
- **Clip Studio:** it shows the real size of the replay buffer again, and adding a clip to the Archive no longer removes it there.
- **Exports:** no more single black frame between two clips.
- **Compressor:** exact file sizes and two passes work again with x264, VP9 and AV1. If a size can't be reached, it says why.
- **Cutting .ts and .mts videos:** picture and sound now stay together.
- **Editor timeline:** locked tracks really stay locked, and Zoom to fit works on videos longer than about 9 minutes.
- **Deleted files in an open edit:** once you remove a missing file's clips, you can export again.
- **Drawing:** strokes on a lower layer look right while you draw, pen strokes no longer break off, and zooming with the wheel keeps the picture under your cursor.
- **4× anime upscaling** repairs itself if some of its model files went missing.
- **Your own logo:** Nyarchive no longer rewrites its shortcuts every 5 minutes, which made Windows reload its icons.
- **Pro keys:** Nyarchive recognises your PC after a Windows reset if your clips folder is still there. Replaced keys work on the PC that already had Pro, a mistyped key no longer gives up a working one, and a switched-off key gets a clear message.

## [0.1.8]
### New
- **Overlays on your recordings:** put pictures, GIFs or your webcam on top of your recordings and Instant Replay (Settings → Capture → Overlays). Drag them around, resize them from a corner, change which one is on top or switch them off. The watermark always stays on top. Overlays cost about one processor core at 1080p and 60 fps and are left out of HDR10 recordings and screenshots.
- **Draw on your pictures:** the Photo Editor has a new Draw panel with brushes, an eraser, lines, arrows, shapes, a fill bucket and an eyedropper, all on layers. Every stroke can be undone, and your drawings stay in place when you crop, turn, resize or upscale.
- **Your edits are remembered:** close a picture in the Photo Editor or Sticker Maker (or close Nyarchive) and your edits are back when you open it again. Click "Start fresh" if you'd rather begin from the original.
- **AI object removal:** with the AI models installed, Remove object fills the hole with an on-device AI that blends in with what's around it, and nothing outside what you marked changes. The first fill takes about 15 seconds while the model loads, after that about a second each.
- **AI upscale to any size:** pick **Anime / Game** (about 4 seconds for 2×), **Photo** (about 30 seconds, keeps photos looking natural) or **Photo, faster** (about 10 seconds, a little softer), then choose any size from 1.1× to 4× with the slider. Nyarchive remembers your choice.
- **Redo:** the Photo Editor and Sticker Maker now have Redo next to Undo (Ctrl+Y).
- **Progress and Cancel:** AI upscaling, picking an object and saving pictures, stickers and GIFs now show how far along they are, and you can cancel them.
- **More effects:** warmth, tint, shadows, highlights, fade, noise reduction, smoothing for blocky pictures and sharpen.
- **Choose where the mascot shows:** Settings → Mascot → "Where she shows" lets you turn her off on Home or on progress bars.

### Better
- **Paint over it:** no more flicker, and each new stroke only fills what you just painted, in about a second. Long, thin things like cables come out sharper. The AI frees about 1.5 GB of memory after 3 minutes without use.
- **Cleaner removals:** no more blotches, dark seams or grainy patches around removed objects.
- **Repair blends in:** a patch copied from a brighter or darker spot now matches the light and colour around it.
- **Sharpen keeps it clean:** it no longer brings back the grain that noise reduction removed.
- **Faster GIFs and stickers:** a GIF with its background removed saves in half the time (200 frames of 720p: 18 → 9 seconds), and the Sticker Maker reacts faster and saves large stickers in about half the time.
- **Smoother with big pictures:** after an AI upscale, sliders, turning and Undo react much faster, and saving no longer freezes the window.
- **Crop shows your edits:** the crop view shows the picture as you edited it.
- **Black & White is now part of Saturation:** turn Saturation down to 0 % for black and white.
- **Mascot touch-ups:** matching headphone colours in every pose and a cleaner hands-on-hips pose.

### Fixed
- **Laggy recordings with your microphone on:** recording your microphone together with system audio could make the capture drop frames. It's now just as smooth as without the microphone.
- **Surprise copies in the Archive:** opening a picture or GIF from your PC no longer adds it to the Archive, and saving one you didn't change asks first.
- **Undo across an AI upscale:** Undo and Redo now show the right picture.

## [0.1.7]
- **Archive:** a new page with everything in one place: your recordings, replays and screenshots, the files you import, and what you make in Creative Studio. Search, filter by kind or source, sort, and right-click for more. Importing only adds the files you pick; nothing is copied or moved, and nothing else on your PC is looked at. Clip Studio's list is now called Recent Captures and shows the same files.
- **Select many at once:** in the Archive and Clip Studio, drag a box across items or Ctrl+click them (Shift+click for a run, Ctrl+A for all, Esc to clear). The bar shows their total size (for example "3 selected 26.6 MB"). Delete moves them to the Recycle Bin after asking once with the list and how much is freed; nothing is deleted by a drag or a click.
- **Creative Studio:** a new page with four tools. Every save is a new file in a Creative folder next to your clips; your originals are never changed, and Creative Studio saves carry no watermark, in Free too.
  - **Photo Editor:** crop (with Apply and Cancel on the picture), turn, flip, resize, colour and effects, text with outlines and shadows, transparent backgrounds, and AI upscaling.
  - **Sticker Maker:** cut a character off a plain background, add a border, shadow, text or decorations, and save it to your sticker library.
  - **GIF Maker:** make GIFs from pictures, or open a GIF to change its timing, speed, looping, crop, size and colours (GIF or animated WebP). It can also remove the background from every frame, with one background colour for all of them so the cut doesn't flicker.
  - **AI Upscale:** upscale pictures with AI. Pictures in the Archive have "Upscale with AI" in their menu.
  - **Background removal** tells the subject from the background by colours and edges (not AI), so faces and hands stay. Fix it by hand: click an area to select everything around it in a similar colour, or paint over it, to remove more or bring back what was taken (red: removed, green: kept).
  - **Remove object:** take out what you draw around, paint over or click (a cursor, a name tag, a sticker). **Draw around it** finds the object inside your loop and shows it before anything changes; **Hold to compare** shows the original. The hole is rebuilt from the picture around it, so lines and textures carry on. This is not AI: very large areas are blended smoothly instead (the panel says so) and detailed parts of faces can look made up. **Repair (copy from a spot)** fixes such a spot: right-click a clean area, then paint over the mistake.
- **Stickers and GIFs in the Editor:** new Sticker and GIF buttons add them over your video at the playhead, from the Archive or your PC. GIFs keep moving and stay see-through; turn looping off to stop on the last frame. Click one in the preview to select it, drag to move it (it snaps to the centre lines, Alt turns that off), drag a corner to resize and the round knob to turn it (Shift: 15° steps). In Nyarchive Free they never cover the watermark.
- **Meet the mascot:** Nyarchive's catgirl greets you on Home in a different pose each visit (standing, waving, pointing, arms crossed or hands on hips), and an illustrated chibi version of her runs along progress bars, celebrates when a job is done and is upset when it fails. Home also has a Creative Studio card.
- **Mascot settings:** a new Settings → Mascot page to colour her hair, eyes, cat ears, tail, hoodie, skirt, stockings, sneakers and headphones, with a live preview, presets, your own saved looks and Restore default. Pick one Home pose or Random and choose which poses Random uses. With Pro she follows your theme: Match Theme gives her the theme's colours and keeps them in step when you change it.
- **The logo follows your theme (Pro):** the logo, and with it the window, taskbar, tray and shortcut icons and the watermark, now takes the colours of the theme you pick and of a background you match colours to. Turn it off with Appearance → Logo → "Follow the theme"; applying a logo of your own turns it off too, and turning it off brings back the logo you had before.
- **Delete old clips automatically:** Settings → Storage has a new "Delete saved clips" choice: never (the default), or after 7 days, 30 days, 7 weeks or 90 days. Only replays and recordings Nyarchive saved are moved to the Recycle Bin (never while a job is running); exports, screenshots and Creative Studio files are never touched.
- **Clean up automatically:** Settings → Storage → Clean up has three new choices: delete cache files, unsaved clip segments and finished jobs never (the default, as before), immediately, or after a day, a week, 30 days, 7 weeks or 90 days. Cache files are only cleaned when Nyarchive starts or closes, and freeze frames and reversed copies your projects use are kept. Failed jobs stay in the Queue so you can retry them.
- **Page shortcuts:** with two new pages, Ctrl+1 to Ctrl+8 now go to Home, Clip Studio, Archive, Editor, Creative Studio, Compressor, Queue and Settings.
- **120 fps clips stay at 120:** a 120 fps clip used to play and export at 60. The default frame rate in Settings → Editor now offers 30, 60, 120 or Match source (the new default; a saved 24, 25 or 60 changes to Match source once), and Match source gives a new project the rate of the first clip you add. Changing the default also changes the open project (one Undo step), and the Inspector shows the project's rate.
- **Saving with the watermark in about a second:** while Instant Replay runs, Nyarchive now adds the watermark to the replay buffer in the background, so saving a clip mostly just copies it. A 3-minute replay went from about 18 to about 2 seconds. When a game keeps the graphics card fully busy, this pauses by itself for a few minutes at a time; saves then take as long as before. You can switch it off in Settings → Watermark → "Prepare while recording". Clips saved with the watermark now start on the first full picture, like Pro saves, so they can begin up to a second later than you asked.
- **Saves with the watermark start sooner:** the pieces of the replay buffer are now unpacked several at a time (0.25 instead of 0.7 seconds for a 3-minute replay on a Ryzen 5 5600X; older processors gain more). Cancelling a save now also stops this step straight away.
- **Watermark easier to read:** the Free watermark's letters now have a black outline, so it stays readable on bright pictures and video. It can no longer be made smaller than 4% of the picture height (it could go down to 2%, which was hard to see); smaller saved sizes grow to 4%.
- **One colour pair everywhere:** the gradient, the Tip jar, the Pro card, links, sliders and the theme cards in Settings now always show the same two colours. Before, a theme with its own gradient (for example red to yellow) still showed the theme's old accents in the Tip jar, and a theme could show the colours of a background picture that was no longer set.
- **Clearer message after a graphics driver update:** when the graphics driver is updated or restarts while Nyarchive records, the message now says so instead of showing FFmpeg's "Invalid argument". The capture still starts again by itself.
- **Built-in themes keep their own colours:** "Use my own accent colour" used to change the first colour of every built-in theme (all of them turned orange). It now belongs to one theme only; the colour you had stays on the theme you were using.
- **Theme cards show the right colours:** a saved theme's card (for example one made from a picture) showed the colours of the picture on screen instead of its own.
- **"My colours" starts from what you see:** switching a theme's gradient to My colours used to jump to the default pink and purple every time. It now starts from the theme's colours on screen.
- **Theme colours stay put:** with "Match the theme to the logo" on, switching Settings tabs could change the interface's colours. The theme now only changes when you apply it; choosing a different theme clears the logo override so its own colours and gradient show.
- **Picture colour matching:** pink/red pictures no longer get an invented green accent when the palette contains no second vivid hue.
- **Timeline fixes:** no more snap guide line stuck at the very start of the timeline, trimming a clip snaps its edge to the playhead, and clips on different video tracks no longer block each other when you move or trim them.
- **Fewer needless capture restarts:** when a game showed a black screen for a moment (starting up, a fade), Instant Replay could mistake it for a broken capture and restart, and a second time switched to the heavier Desktop Duplication until Nyarchive restarted. It now checks a newer piece of the recording first, and only black recordings in a row switch.
- **Deleted clips are gone everywhere:** deleting a clip takes it out of Home and the recent lists straight away. If the open Editor project uses it, you get a clear message and its clips go offline until you restore the file and relink it.
- **The cache limit works:** the Cache limit in Settings → Storage was never applied. When the cache grows past it, the oldest thumbnails, waveforms, preview proxies and rendered previews are now deleted when Nyarchive starts or closes, and made again when needed. Clear cache no longer deletes the freeze frames and reversed copies your projects use.
- **Your files in the replay buffer folder are safe:** if you picked a replay buffer folder that also holds other things, opening Clip Studio or Home could delete subfolders in it that held no recordings, whatever else was in them. Nyarchive now only ever touches the capture folders it made itself.

## [0.1.6]
- **The playhead stays where you put it while you trim:** dragging the start or end of a clip no longer moves the playhead. While you drag, the preview shows the frame at the edge you're trimming, then goes back to the playhead when you let go. A drag now also ends properly when you let go of the mouse outside the timeline or the window.
- **Timeline thumbnails really stop stretching:** thumbnails could still look stretched or squashed at some zoom levels. Now they keep the video's real proportions at every zoom, more of them appear as you zoom in, and on long clips only the part you can see is loaded.
- **Songs can go past the end of a video:** a song or sound you paste or drag onto the timeline can now be moved past where a video clip ends. Before, it stopped at the video's end, as if the video's own sound were in the way.
- **AI tools, honest progress and a Cancel button:** while AI upscaling or smooth motion works on a clip, a Cancel button sits next to "Working…". It stops the AI tool right away, cleans up its half-finished files and leaves your clip as it was. The progress bar no longer jumps back, and the time left settles down instead of climbing.
- **Queue times you can trust:** the Queue shows when each waiting job will start and how long it takes by itself, plus when the whole queue will be done, based on how fast your PC really ran earlier jobs. The times no longer keep growing while you wait.
- **Faster export estimates:** the size and time estimates in the Export window appear sooner (about 1.7 instead of 2.3 seconds, and about 1.8 instead of 8 seconds for an exact file size), and switching back to a setting you already tried shows its estimate within about half a second, without measuring again.
- **Nyarchive Free:** the before/after preview of an effect shows the selected clip's picture without sound, and the exact-frame preview comes out at up to 1080p, like Free exports. A Free export still waiting in the Queue when Nyarchive closes needs to be exported again from the editor after a restart.
- **Stricter Pro checks:** a Pro licence that was revoked or has expired is now noticed, and jobs in the Queue check for Pro again when they start.

## [0.1.5]
- **Less frame rate lost to Instant Replay:** Nyarchive now asks Windows for only as many screen pictures as the recording needs, instead of every picture your monitor shows. Each picture is a full-screen copy on your graphics card, which is what cost games frame rate (the encoder costs almost nothing). Recording at 60 fps on a 180 Hz screen, an uncapped game went from about 9 % lower frame rate to about 4–5 %. On Windows 11, SDR recordings at your screen's own resolution also switch from Desktop Duplication (about 15 % lower) to this lighter capture. Every frame still makes it into the recording; 120 and 144 fps work as before.
- **HDR10 recording lighter and smoother:** HDR10 now records from Windows Graphics Capture's HDR frames instead of Desktop Duplication (Windows 11). Same HDR picture; with a demanding game running, about 8 % more game frame rate and about 20-35 % more new pictures in the recording at 60, 120 and 144 fps, and the mouse cursor now has the brightness you see on screen.
- **Recording sounds stay out of recordings:** the start beep (and Nyarchive's other sounds) could end up at the start of recordings. Windows only kept Nyarchive's direct child processes out of the recorded sound, and the interface plays its sounds one level further down. Your game, voice chat and music are still recorded; you still hear the beep.
- **Timeline trimming:** trimming the start of a clip later on the timeline now leaves the clip where you dropped the edge instead of moving it back. A clip at the very start still follows the handle and snaps back to 0 when you let go. Trims no longer stick to the playhead, and the playhead snaps onto clip starts and ends when you drag it close.
- **Export size and time estimates:** the Export window shows how big the file will be and how long the export takes, with a realistic range. Nyarchive exports a few seconds exactly like the real export (same effects, encoder and quality) and works it out from that, updates it whenever you change a setting, and gets more accurate with each export you make.
- **Screens Desktop Duplication can't capture:** on some PCs (laptops with two graphics chips, some virtual displays) Windows refuses Desktop Duplication, and recording stopped with "Generic error in an external library". Nyarchive now tests both capture methods when it checks FFmpeg, switches to Windows Graphics Capture by itself, and otherwise tells you exactly what to change. When looking for FFmpeg by itself, it prefers a copy that can capture the screen.
- **Hotkeys:** Tab, the Windows key and keys like \ # < ß ü can now be used, on every keyboard layout (\ on a German keyboard is AltGr+ß). Win shortcuts Windows keeps for itself (like Win+Shift+S) are caught by Nyarchive instead. Combinations that can never work (Win+L, Ctrl+Alt+Del) or that would stop a key from typing say so instead of doing nothing.
- **Faster exports with fades, see-through clips, text and pictures:** a clip with a fade or lowered opacity no longer goes through a full colour conversion for its whole length, and pictures and text are read once instead of for every frame. On one CPU core that is about twice as fast for a faded clip and five times for a full-screen picture, with the same result. Resizing in exports now uses all CPU cores (a 1080p clip in a 1440p project: 30 % faster, identical pixels), and exports decode their videos on the graphics card, falling back to the processor by themselves if that doesn't work.
- **NVIDIA exports 30–60 % faster:** exports with the graphics card's encoder now use its P4 preset instead of P5 by default. Tested on Roblox, Rocket League and Minecraft recordings: the same quality (VMAF within 0.07) and the same file size. A preset you picked yourself stays as it is.
- **Faster AI upscaling and smooth motion:** the frames handed to the AI tools are written about four times faster (same pixels).
- **Smoother 120 and 144 fps recordings on NVIDIA:** a new setting, Settings → Capture → NVIDIA encoder speed. At 120 and 144 fps the encoder's usual setting (P4) can't keep up while a game keeps the graphics card busy and misses about 1 in 8 pictures. P1, its fastest setting, keeps every picture there, costs the game about 1.6 % frame rate and makes files about a third bigger. Automatic (the default) uses P1 above 60 fps and P4 at 60 fps or less, where P4 already keeps every picture.
- **"FFmpeg isn't installed" download fixed:** installing FFmpeg from Settings failed with "Download failed … 404", because the FFmpeg build Nyarchive downloads was deleted from GitHub after two weeks. Nyarchive now downloads the October build that is kept for two years (one day newer, same features). If you already have the earlier one, nothing needs to be downloaded again.
- **Export Resolution and Frame rate work:** the Resolution and Frame rate you pick in the Export window were ignored, and every export came out at the timeline's size and frame rate. They now apply (for example "Max 720p" and "30 fps"), and the Export window shows the size and frame rate the file will have. If you had picked something there before, check it once: it now takes effect. Free users can export a bigger timeline by picking "Max 1080p" and "At most 60 fps".
- **Saving replays with the watermark is easier on your game:** when a replay or recording is saved with the watermark, Nyarchive now draws the watermark on the processor instead of the graphics card (the video is still decoded and encoded on the graphics card). In a game running at about 480 fps, saving a 60-second 144 fps replay lowered the game's frame rate by 13 % before and by 5 % now. The save takes a little longer (about 50 instead of 36 seconds), the clip looks the same, and it uses about a sixth of a CPU core more.
- **Remove metadata:** a new switch in Settings → Capture leaves the game's name, software and version tags, creation times and any text, EXIF or XMP data out of recordings, replays, screenshots and exports. Colours, HDR, bookmarks and track names stay.

## [0.1.4]
- **No more black recordings after starting Windows:** on an HDR screen, Nyarchive started right at Windows login could record nothing but black (with only the watermark visible), because Windows' screen capture never sent it a picture. Nyarchive now checks for that while recording: if its recording is black while the screen shows something, it starts the capture again within a few seconds, and if that happens twice it switches to the older capture method until its next start.

## [0.1.3]
- **HDR screens:** HDR on Auto now records normal SDR with Windows' own colour conversion, so it looks right everywhere and is as light as any recording (on an HDR screen, FFmpeg needed about 900 MB and most of a CPU core for HDR10; now under 300 MB). Real HDR10 recording is its own choice ("HDR10") for whoever wants it. "Always SDR" no longer looks washed out, and "SDR, true colours" is the same as the new SDR, so both now use it.
- **Recording on the processor, said out loud:** when the graphics card's encoder doesn't work (most often an NVIDIA driver too old for Nyarchive's FFmpeg), Automatic records with the processor instead, which lowers game frame rates and needs about a gigabyte more memory. Nyarchive now tells you so at start and in Settings, and names the fix: update the graphics driver. After a driver update it checks the encoders again by itself (before, it kept the old result until you clicked Re-detect). Settings shows each graphics card's driver version.
- **No more "FFmpeg isn't installed" after an update:** right after an update or reinstall, Nyarchive checks your encoders again for a few seconds, and pages opening meanwhile said FFmpeg was missing. They now wait for that check.
- **FFmpeg update for everyone:** Nyarchive now offers its own FFmpeg to anyone whose FFmpeg can't keep recording on the graphics card, not only above 60 fps. Recordings scaled to a smaller size (Free on screens above 1080p) and HDR screens recorded in SDR need it to stay light; without it, the capture status says so.

## [0.1.2]
- **Editor, sound inside the clip:** a video's sound now lives inside the video clip, like in CapCut, with no separate audio track. The small arrow on the clip opens the sound band with a bigger waveform and fade handles; volume, mute, normalising and fades are in the clip's new Audio tab.
- **Editor, trimming:** while you trim the start of a clip it follows the handle, and when you let go it moves back to where it started, with no gap. The clip, its waveform and the preview follow the handle while you drag.
- **Editor, timeline:** the playhead stays inside the timeline and no longer slides over the track names. Dragging it (or a clip) past the edge scrolls the timeline. Zooming in shows more thumbnails instead of stretching them.
- **Editor, more:** Play at the end starts again from the beginning. New Grain slider under Color. The before/after divider can be dragged left and right, and goes away when its clip is deleted. The Music tab finds new songs by itself.
- **Settings:** a search box above the sections. Appearance → Logo → "Match theme to logo" gives the whole interface (page, sidebar, panels, buttons) the logo's colours, live while you pick them, and keeps them across themes and restarts.
- **HDR screens:** "Always SDR" on a monitor in HDR mode records Windows' own SDR picture, where bright parts can look washed out. The new "SDR, true colours" option converts the real HDR colours instead (uses about one CPU core more while recording).
- **Instant replay above 60 fps no longer eats memory:** at 120/144 fps, when the graphics card's encoder fell behind for a moment (often while a game starts), FFmpeg could pile up gigabytes of video frames. It now drops frames it can't use instead, so memory stays flat and replays keep their full length.
- **Memory limit for recording:** Settings → Performance → Memory limit (3 GB by default). If the recording FFmpeg ever goes past it, it is restarted and the replay buffer keeps everything; Windows also enforces a hard cap at twice the limit.
- **See what Nyarchive really uses:** Clip Studio shows Nyarchive's memory and CPU together with its FFmpeg and interface (Task Manager lists them apart), with a breakdown under Resources.
- **Software encoders:** recording with x264/x265 while the graphics card has an encoder now says that it lowers your game's frame rate, with a button to switch to Automatic.
- **Clearer capture errors:** when FFmpeg stops, the message names the real reason instead of a routine note like "Guessed Channel Layout".
- **Smooth recordings in GPU-heavy games (Free):** the watermark is now added when you save a replay or recording instead of while recording. Drawing it during recording meant copying every picture off the graphics card, and in games that keep the card busy that lost up to half the pictures (measured in CarX: about 32 of 60 per second). Recordings now keep all 60. Saving takes a few seconds longer (a 3-minute recording takes about 25 seconds), because the clip is encoded once more at a higher quality, all on the graphics card. The same goes for recordings scaled down to 1080p: Windows now scales them on the graphics card. With Pro and the watermark switched off, nothing changes: saving stays an instant copy.
- **No more frozen capture:** when the capture got no pictures for a moment (the screen turned off, or a game took it over), Nyarchive could hang for good the first time, and instant replay, recording and saving stopped answering. It now restarts the capture as intended.
- **Recovery keeps the whole recording:** recovering a recording after a crash no longer drops its last seconds (it used to for anything longer than about 25 seconds), and it finishes much faster.
- **Instant replay uses less memory:** with an NVIDIA card, the recording FFmpeg needs far less RAM, with the same picture, frame rate and replay length. At 1080p60 it went from about 420 to 330 MB, and Free (with the watermark) from about 770 to 330 MB. HDR uses about 180 MB less. Laptops whose screen runs on another graphics chip keep the previous way.
- **Instant replay, lighter on games:** the replay buffer no longer does more work the longer it runs.

## [0.1.1]
- **Update announcement:** a new version now shows in the middle of the window when you open Nyarchive, with what's new and an Update now button. It downloads, installs and restarts by itself; your clips, settings and Pro stay.
- **Discord status:** friends who see you using Nyarchive get a "Get Nyarchive" button under your status.
- **Community:** Nyarchive's TikTok, YouTube and GitHub, as small icons at the bottom of the sidebar and in Settings → Community. A Discord server is coming soon.

## [0.1.0]
First public version.

- **Clip Studio:** instant replay, recording, screenshots, system sound and microphone on separate tracks, global hotkeys, a folder per game, HDR10 capture and crash recovery.
- **Editor:** a multitrack timeline with trims, splits, transforms, colour, speed, text, fades, keyframes and effects (denoise, sharpen, AI upscaling, frame interpolation, motion blur), plus a music search over your own songs.
- **Compressor:** compress to an exact file size, constant quality or a bitrate, with sample encodes and batches.
- **AI tools:** Real-ESRGAN upscaling and RIFE smooth motion, installed with one click.
- **Themes:** anime presets, your own picture as the background with matched colours and gradients, saved themes, cat ears and paw prints.
- **Setup:** one-click FFmpeg install in Settings → Encoders & FFmpeg.
- **Updates:** checks for new versions at startup (you can turn this off) and installs them with one click.
- **Nyarchive Pro:** an optional one-time purchase (14.99 €, one PC at a time, movable) for AI video upscaling, AI smooth motion, your own gradients, your own sounds and a custom logo. Everything else is free. AI picture upscaling stays free. Settings → Nyarchive Pro compares Free and Pro, activates your key and lets you move it to another PC.
- **Tip jar:** a link to Ko-fi, for voluntary tips.
- **4K:** record and export in 4K and up to 144 fps with Pro. Nyarchive checks which of your encoders can handle 4K and tells you if one can't. Free records and exports up to 1080p at 60 fps.
- **Watermark:** recordings, replays, screenshots and exports carry a small Nyarchive watermark. Change its size and position (or drag it) in Settings → Watermark; Pro can remove it or show your own logo.
- **Themes:** the option to follow Windows' light/dark mode was removed; your current theme stays. UI gradients are part of Pro.
- **Nyarchive Pro page:** Pro has its own page, one click from the crown in the sidebar, and the tip jar has its own button right below it. Custom background pictures (with the app's colours matched to them) are now part of Pro.
- **Reminders:** Nyarchive Free shows a short reminder about Pro and the tip jar at launch and every 5 to 15 minutes. With Pro you can switch them off.
- **Notifications:** a bar shows how long a notification stays. Choose 3 to 10 seconds, or keep them until you close them (Settings → Behaviour).
- **Watermark:** a new size or position now applies straight away, also to instant replay that is already running. The editor shows the watermark on top of your edits, where the export will have it.
- **Screenshots:** like Snipping Tool, the screen freezes the moment you press the key; drag out the area you want or click "Whole screen". The watermark sits in the corner of what you saved, and with the taskbar hidden it stays on the screen instead of the empty space the taskbar left.
- **Instant replay in full-screen games:** when a game takes over the screen (e.g. Rocket League in full screen), Windows ends the screen capture. Nyarchive used to keep buffering sound only, so saving a replay said "no footage". It now starts the capture again by itself within a few seconds.
- **Replays end at the key press:** when a game keeps the graphics card busy, the encoder can fall a few seconds behind. Saving a replay now waits for those seconds instead of cutting them off.
- **Hotkeys:** a key Nyarchive already uses (say F1) can be set again: clicking a hotkey box releases Nyarchive's own keys while it waits. If another copy of Nyarchive is still running (an older install in the tray, or the Pro test build), the hotkey warning says so.
- **Nyarchive Pro can be bought:** Buy Pro opens the checkout, and the key from the purchase e-mail activates Pro. Manage my devices opens the page where you can free a PC.
- **Pro switching off:** a refunded or revoked key now turns Pro off within the hour (and when you open the window again), and a notification tells you that you're back on Free.
- **Screenshots:** the area selection comes up the instant you press the key; the frozen picture follows a moment later and you can start dragging right away. A shutter sound plays when the screenshot is taken (choose it in Settings → Sounds, "Screenshot taken"). Screenshots are also copied to the clipboard, with a notification; switch it off in Settings → Capture.
- **Replays under heavy load:** when the graphics card can't keep up with the capture settings next to a game, Nyarchive now says so once and offers 60 fps or SDR capture. A frozen capture restarts after 8 seconds instead of 14, and a replay that ends before your key press says so.
- **When Pro ends:** frame rate and resolution go back to Free's 60 fps and 1080p (also for a running instant replay), and your own logo leaves the Start menu, Windows search and the taskbar pin too.
- **Found a bug?** Settings → Privacy & diagnostics has the support address and how to report; the Pro page has it for key and purchase questions.
- **Pro switching off** now happens within 5 minutes while Nyarchive is open, and right away when you open the Pro page or come back to the window.
- **Your own logo** now also appears on the Start menu entry (what Windows search shows) and the taskbar pin, not only the desktop shortcut, and every change shows up straight away.
- **Sidebar:** the crown is solid gold and glows while Pro is active.
- **Clean screenshots:** with the taskbar hidden, the empty space it leaves is cut off the picture (not in full-screen games, where that space shows the game).
- **Help where you need it:** a small ⓘ next to settings, effects and encoder options explains them when you hover it, instead of lines of small text everywhere.
- **Tip jar:** follows your theme's colours. Ko-fi and the shop open only after a short "you're leaving Nyarchive" check that names the website.
- **HDR:** HDR recordings and screenshots are now as bright as Windows shows your screen (they were about 2.5× too bright).
- **Smooth 120 and 144 fps:** recordings and replays above 60 fps really have that many pictures now. Before, Windows' screen capture only delivered about 80 new pictures a second and repeated the rest, which looked laggy. This needs the new FFmpeg: Nyarchive offers the update (91 MB) once, and instant replay pauses only for the moment it is swapped in.
- **Your own FFmpeg:** when Nyarchive uses an FFmpeg it found on the PC (for example from winget) that can't record smoothly above 60 fps, Settings → Encoders & FFmpeg now offers Nyarchive's own next to it.
- **Full-screen games:** when a game ends Windows' screen capture (Rocket League does this often), recording continues after a fraction of a second instead of waiting up to 2 seconds, so replays lose less.
- **HDR above 60 fps:** HDR records at the frame rate you set. If your PC's HDR capture delivers fewer new pictures than that (about 70 a second at 144 fps on an RTX 3050), Nyarchive says so once and offers SDR; nothing is changed by itself.
- **Replays end at the key press and play smoothly:** every 2 seconds of buffer used to lose 50-65 ms of picture where the pieces were joined (a small hitch every 2 seconds), and the end of the replay was cut by the sum of those, about 1.6 seconds per minute. The pieces are now joined without gaps, so the replay runs right up to your key press.
- **Capture settings apply right away:** a new frame rate, quality, encoder or HDR setting used to wait until instant replay was turned off and on, so choosing 144 fps kept recording 60. Instant replay now restarts with the new settings by itself (its buffer starts over); during a recording it waits until the recording ends.
- **Faster editor previews:** preview files for HDR clips are made about 17% faster and for SDR clips about 36% faster, and extra audio tracks no longer wait behind the picture.
- **Pro licence protection:** the licence file is now encrypted for your Windows account, so it can't be faked by hand. After this update Pro confirms your licence online once (a few seconds after start); without internet it keeps working for 30 days as before.
- **Faster exports with frame interpolation and motion blur:** these effects can only use one processor core, so exports that use them are now rendered in several parts at once (as many as your cores and free memory allow) and joined without a visible seam. The sound is mixed in one piece, so it stays in sync.
