# Changelog

Every version of Pocket Play, newest first. Each version is a release on GitHub, and the app offers it as an update.

## 1.38

### Added
- **New default button positions**, called Modern: large buttons at the height of your thumbs, L and R at the edges, and the picture as big as possible. They are made for portrait and for landscape on every console, after the arrangements of well-known emulators.
  - DS and 3DS in landscape: a large top screen, with the touch screen beside it and the face buttons below that.
  - DS in portrait: two screens of the same size.
  - Game Boy and GBA: a larger picture between the buttons, in the console view and in Full screen.
  - Layouts you arranged yourself stay exactly as they are. To go back, open ☰ → Controls → **Default button positions** and choose Classic.
- **Edit layout by direction:** portrait and landscape are two layouts with a button each, and you can switch between them while editing. The phone turns with you.
- **Separate screens: border.** Switch the frame around separate screens on or off and set how thick it is (☰ → Display). It is kept apart from the border of joined screens.
- **Twelve new button styles:** Jelly, Arcade, Keycaps, Comic, Clay, Gemstone, Steel, Wood, Carbon, Galaxy, Hologram and Sketch. They cover the D-pad, L and R, Start and Select, and the 3DS Circle Pad too (☰ → Controls).
- **App icon:** choose one of seven designs for your home screen (Settings → Look).
- **Menu music:** pick one of seven tunes, let it match the menu style, or use a music file of your own (Settings → Sound).

### Changed
- **Screenshots** show that they were taken: the screen flashes, and a card shows the saved picture and where to find it.
- Holding a game shows a clearer Settings button, which points at the game, and a clean ring around its icon.
- **About** names every emulator and tool used in Pocket Play, with its authors and licence, and Licences has the full texts.

### Fixed
- The 3D picture of a game on the upper screen now shows the icon you chose for it.
- Edit layout: fewer wrong “off the screen” warnings for A · B.

## 1.37

### Added
- **Native mode for 3DS games**, on phones with Android 11 or newer (64-bit). The game runs as code made for your phone, which is faster and steadier than the normal mode. Pocket Play asks the first time you open a 3DS game. Setting up takes about 5 to 10 minutes, once per game, and you can stop it and play in the normal mode at any time.
  - In-game saves are the same in both modes. Save states stay with the mode they were made in.
  - Turn it on or off per game: hold the game → Performance, or ☰ → Emulation → Native mode.
  - Multiplayer uses the normal mode: the game restarts in it by itself. Rewind isn't available in native mode.
  - A game that can't run in native mode opens in the normal mode.

### Fixed
- **Core options** (☰ → Emulation), the list with all settings of a console's emulator, is back.
- Tapping the Pocket Play icon while a game runs goes back to the game. It used to close it.
- The picture could freeze with fast forward and frameskip on together.
- **3DS:** Pocket Play notices when you save in the game: it shows “Saved ✓”, and the question when you exit is right. It no longer offers to continue from a kept moment that is older than your in-game save.

## 1.36.1

### Changed
- **Sideways (DS, 3DS and GBA):** the D-pad and face buttons stand a little further from the phone's edges, and L and R are bigger. Layouts you arranged yourself keep their places.

### Fixed
- **D-pad:** the light on a pressed direction now has the D-pad's own shape and size, on every console and in every D-pad and button style. With the Outline and Minimal styles it is easy to see on light consoles too.
- **Game Boy:** the picture stays much bigger with a thick screen border.

## 1.36

### Changed
- **Better default positions** for the screens and buttons in every screen layout (DS, 3DS and GBA). Sideways, the pictures are bigger and the D-pad and face buttons stand at the same height. Upright, the screens sit closer to the buttons, which keep clear of the phone's lower edge. Layouts you arranged yourself stay as they are; Edit layout → Reset all gives you the new positions.
- **Screen borders with separate screens:** a thicker border now takes its room from the picture. The frames keep their size and the space between them, and no longer cover each other, the buttons or the edge of the phone. Thin borders have clean corners, and the border stays equally thick when you resize a screen in Edit layout.
- **3DS style:** the Add button is blue and says Add, and the two buttons for the icon size show small and large tiles instead of - and +.
- **Smoother:** the game menus do much less work in the background, and the border thickness slider follows your finger better.

### Fixed
- **Game menu sideways:** the card with the 3D picture (3DS style) no longer touches the bottom edge. On small phones the DS style gives the picture its full room, and labels no longer overlap.
- **Thin screen borders:** the picture's corners no longer stick out of the frame's round corners, on every console.
- **Vertical L/R** keep the same size whatever the border thickness, and stand beside the screen instead of partly under its frame.
- **Loading screen:** the letters no longer change for a moment while a game opens.

## 1.35

### Added
- **Button styles** for the on-screen controls of every console: Classic, Flat, Outline, Glass, Colour, Neon, Pixel and Minimal, and three D-pad styles.
- **Vertical L/R:** L and R as tall tabs at the sides of the screen (GBA, DS and 3DS).
- **Screen border:** switch the frame around the picture off, or change its thickness.
- **Hide buttons:** an eye in the top bar hides or shows all on-screen buttons while you play. Menu → Controls → Hide single buttons hides only the ones you choose.
- **Folders** on the game menu. Hold a game and drag it onto another game or a folder. Folders have a name and a colour.
- **A wrench for each game:** hold a game's icon and let go, and a wrench next to it opens that game's settings.
- **Background music** on the game menu, a different tune for each style, with a switch and a volume (Settings → Sound).

### Changed
- **Windows that slide up** on the game menu (a game's settings, folders, Icon, Performance, Find) close when you pull them down.
- **Layout editor:** a larger size slider, a button for each item, undo and redo, arrows for small steps, and a corner to pull for resizing.
- **The game menu has three styles:** DS (now the default), DSi and 3DS. The other themes and Create a theme for the menu are gone. Your game skins stay.
- **Icons without the cartridge.** Games show their own icon; the icon designer now has a picture, a background and a colour.
- **3DS style:** much bigger icons, up to one at a time.
- **DS style:** a new upper screen with a square clock, a calendar and a window for the chosen game.
- **Fonts** made for each style, and **Settings** that look like the console you chose.
- **3D pictures** of GB, GBC, GBA and DS games no longer have the name written below them.
- More movement in the menus, in the manner of each console. Settings → Look → Animations switches it off.

## 1.34.1

### Fixed
- **Per-game settings** (formerly "This game only") now also cover the on-screen controls layout (Edit layout) and the DS/3DS screen layout. Changes made for one game no longer carry over to other games. Turning it off brings back the shared layout.
- **Console menus:** the chosen game's picture keeps the same size from game to game, whatever the length of the name.

### Changed
- Menu names now use the terms common in emulators, for example Full screen, Auto save state, Save file, Scaling filter, Console skin, On-screen controls, Controller mapping, Haptic feedback, Core options, Internal resolution, CPU clock speed, Graphics API, Asynchronous shaders and Accurate multiplication.

## 1.34

### Fixed
- **Auto-hide top bar:** only a tap or swipe at the top edge of the screen brings the bar back. Touching or swiping lower down, also on the game picture, no longer shows it.

## 1.33.9

### Added
- **A progress bar while a game is added.** A slim bar at the bottom shows the name and how far it is, for single games and for game packs (with a Stop button). You can go on looking through your games meanwhile.
- **More than 130 new icons for cartridges**: mushrooms, animals, food, weapons and tools, vehicles, sport, faces, every letter A–Z and the numbers 0–9. They are sorted in groups, with buttons that jump to each group.
- **Big screen: buttons can lie on the picture.** Put them there with Edit layout; they stay visible (darker, with a bright edge, so they show on any picture) and they work, also on the DS and 3DS touch screen.

### Fixed
- **Saves when the phone is full.** A save that could not be written completely could take the place of the good one. The old save now stays until the new one is stored, Pocket Play tells you, and it keeps trying.
- **Exiting a game** always works, also when the moment for "Continue where you left off" could not be kept (large 3DS games). The app says so and asks first.
- **Adding games:** two games added at the same time no longer get mixed up. Compressed files (.zip, .7z, .rar) and other large files are no longer added as a DS game that doesn't start; the app tells you what to do. Space used by a game that was still being copied when the app closed is freed.
- **The list of your games** is kept twice, so it survives a phone that switches off at the wrong moment, and the game list always shows.
- **Backups** with large save states no longer fail for lack of memory, and nothing is restored when there is no room to keep a copy of your current saves.
- **Restore** of an older save keeps all the other older versions.
- **Back button in Edit layout** asks to keep the layout instead of asking to exit the game.
- **Controllers and keyboards:** a button held while the menu opened no longer stays pressed.
- **Multiplayer:** the search for games and hosting go on after the Wi-Fi drops for a moment, and a wrong address can no longer close the app.
- **Imported save files** are checked before the game stops, and exporting before the first in-game save tells you so.
- Searching while names are highlighted no longer shows stray text, and Enter opens the game you typed, not the one before.

## 1.33.8

### Added
- **Edit layout: a button that minimizes the panel**, so you can see and move everything. It stays small until you open it again.

### Fixed
- **3DS games' moving pictures: textures.** Pictures that were blurred, in the wrong place, stretched or missing: they are now placed as each game's file says, drawn with full precision on phones, and mirror-like surfaces, bumps and borders are drawn too.

## 1.33.7

### Fixed
- **Buttons that moved slightly after an update.** The app now remembers where each button and the screen really are, so a layout from Edit layout stays exactly where you put it.
- Opening a game while Android's bars were still showing could push buttons near the edge inwards until the game was closed.
- The first time you moved one button, the others could change size or place.

## 1.33.6

### Changed
- **Every DS and 3DS game shows its own official icon**, not only the Pokémon ones. Game Boy, Color and Advance games have no icon in their file, so they keep the drawn ones.
- **Choosing a Game Boy, Color, Advance or DS game plays a start-up sound for its console.** 3DS games still play their own sound.
- **Use your own start-up sounds:** Settings → Sound → Start-up sounds takes a sound file from your phone for each console.
- Cartridges show only the game's icon; the name is always next to them or on the upper screen.
- Names are tidier: "The Legend of Zelda" instead of "Legend of Zelda, The", no release numbers in front, and long names aren't cut off.

### Fixed
- 3DS games' moving pictures that were tilted or had missing or wrong colours.
- Drawn pictures on the upper screen that were plain white.

## 1.33.5

### New
- **Every game has its own sound on the console menus:** in DS, DSi and 3DS style, choosing a game plays its sound along with its moving picture. Tap it again to hear it again.
  - 3DS games play the sound of the banner in your own game file.
  - All other games get a short jingle made for them, in the voice of their console and to match their picture: fire, water, leaves, lightning, stars...
- Settings → Sound → Game sounds turns them off.

### Changed
- Pokémon Blue's picture shows Squirtle next to Red.

## 1.33.4

### New
- **Moving 3D pictures on the console menus:** in DS, DSi and 3DS style, the upper screen now shows the chosen game in moving 3D.
  - 3DS games show the animated banner from your own game file, like the console's menu does.
  - Game Boy, Game Boy Color, Game Boy Advance and DS games get a scene made from their own picture: it is cut out in 3D with the game's name in raised letters, over a moving glow with embers, bubbles, leaves or stars.
- Settings → Look → Animations off keeps these pictures still.

## 1.33.3

### Changed
- Console menus: tapping outside the Find panel (or the update, problem report and game pack panels) closes it and goes back to the menu.

### Fixed
- Console menus: the search box, the filters and Done in Find couldn't be tapped. Taps went through the panel to the menu behind it.
- The search box showed two clear (×) buttons; it shows one.
- Search: a partly typed "Pokémon" (po, pok, poke…) now finds the Pokémon games; it found nothing until the whole word was typed.

## 1.33.2

### New
- **Dark mode for DS, DSi and 3DS style:** Settings → Look → Console menu colours: Light, Dark, or Match phone, which follows your phone's dark theme. The menus, the moving background, Find and Settings all turn dark.
- Find shows how many games match while you search.

### Changed
- DS style: tapping the chosen game again no longer starts it. Play starts it, as in DSi style and 3DS style.
- The Settings button on the console menus is a gear.

### Fixed
- Find: typing a search no longer turns the console menu sideways and moves the panel when the phone's keyboard opens.
- 3DS style: the tiles keep their size while you type in Find.
- DS style: the POCKET PLAY label no longer wraps onto two lines next to the update button.
- With no games, Find is greyed out instead of opening an empty panel.
- DSi style: after adding your first game, the ribbon chooses it instead of staying on the +.
- Console menus, update button: when a check finds a new version, its card now opens on the menu (it opened in the hidden game list before). Tapping again while it checks no longer starts a second check, and the tap sounds once.
- The first 1.33.2 file published didn't open the game list. If you installed it, download PocketPlay-1.33.2.apk again from the releases page and install it over the app: your games and saves stay.

## 1.33.1

### New
- **Find** in the DS, DSi and 3DS style menus: the search box and every filter (Pokémon or other games, favourites, a console, games with a save) in a panel. A dot on Find shows when a search or filter is on, and Back clears them.
- **Update button** at the top of the console menus. It checks for a new version, and when there is one it shows the update right on the menu.
- A problem report or a missing game pack shows as a notice on the console menus; tap it to open it.
- **More sounds for each console menu,** in the style of its theme: choosing a game, the DSi ribbon ticking as games pass the frame, holding a game, opening and closing a panel, making 3DS tiles bigger or smaller, reaching the end of the games, and a chime when an update or a notice appears.
- **Play button** in DSi style and 3DS style, like DS style has. It reads Add games when the + is chosen.

### Changed
- DS, DSi and 3DS style always use their console menu: the All games button, the Menu button and the Console menu switch in Settings are gone. Continue playing and Recently played aren't part of these themes.
- 3DS style: Find replaces the console button.
- DSi style and 3DS style: tapping a game only chooses it; Play starts it.

## 1.33

### New
- **Console menus:** DS style, DSi style and 3DS style now open on a home menu with the look and feel of the console's, instead of the plain game list. Tap a game to choose it, tap it again to play, and hold it for its menu. Arrow keys or a controller's d-pad also move between games.
- **DS style:** two screens. The upper screen has a clock, this month's calendar and the chosen game; the lower screen has your games, a big Play button, All games, Add games and Settings.
- **DSi style:** the chosen game on a large card above a ribbon of games. Slide the ribbon and the game under the frame in the middle is chosen; a bar below shows where you are. Add games sits at the end of the ribbon.
- **3DS style:** a banner for the chosen game with a slow depth effect, above a grid of tiles. Make the tiles bigger or smaller with + and −, and tap All to show one console at a time.
- **All games** opens the full list with search and filters, and **Menu** (or Back) returns to the console menu. A new version or a problem report shows on the menu too.
- Settings → Look → **Console menu** turns the menus off and keeps the theme's colours on the full list.

### Changed
- Sideways, each console menu puts its two screens side by side.
- How to play describes the console menus.

## 1.32.1

### New
- **DS, DSi and 3DS style look more like a console menu:** a status bar at the top with the time, the date and the phone's battery, styled for each console.
- **DS style:** the Continue card is framed like the top screen, and a hinge separates it from the game list below.
- **DSi style and 3DS style:** Recently played centres one game at a time, makes it bigger and shows its name above it. DSi style uses a speech balloon; 3DS style adds a glowing frame.

### Changed
- Mini updates such as this one are numbered 1.32.1, 1.32.2 and so on. The next full update is 1.33.

## 1.32

### New
- **Theme creator:** Settings → Look → Create a theme. Choose a background, a colour for cards and panels, an accent, a background pattern (plain, glow, dots, grid, lines, diagonal or a top band), round or square corners and the button sounds, or start from an idea such as Ocean or Paper. The game list shows each change as you make it. Keep up to 12 themes of your own, and edit or delete them later.
- **Settings in categories:** Look, Game list, Sound, Saves & storage, Problem report and Help, each on a page of its own. Sound has a sample button.

### Changed
- How to play and About, terms and privacy take on the game list's theme.
- Customize from 1.31 is replaced by the theme creator.

### Fixed
- Holding the phone sideways, the search bar at the top didn't reach the edges of the screen once you scrolled down.
- Opening a game showed the console without a game for a moment. The loading screen now stays until the game has drawn its first pictures.

## 1.31

### New
- Settings → Customize: an accent colour, a plain or tinted background, and round or square corners.
- Every theme has its own button sounds, the standard theme too.

### Changed
- The loading screen is always on; its switch is gone.
- All shelves share one colour: the theme's.
- The problem report moved to Settings.

### Fixed
- The loading screen flickered when a game opened.
- The last filter on the right stayed faded after scrolling to it.

## 1.30

### New
- 3DS style theme, with rising bubbles and games that come forward and tilt when touched.
- Button sounds for the DS, DSi and 3DS style themes and the Pokémon themes (Settings → Button sounds).

### Changed
- DS style and DSi style move like a console menu: a drifting background, games that slide or bounce in, and a highlight on the game you touch. Animations off stops it all.
- How to play and About are separate: each shows only its own pages.
- The ? button at the top of the game list is gone. How to play and About are in Settings → Help.

## 1.29

### New
- Themes for the game list: DS style, DSi style, and the Pokémon themes Poké Ball, Pikachu, Pokédex, Master Ball and Emerald.
- Settings (the gear at the top right): the theme, Saves & storage, switches for the Continue card, Recently played, the loading screen and animations, and Help.

## 1.28

### New
- Remove several games at once in Saves & storage.
- Each game in Saves & storage shows its console, its size and when you last played it, with a warning when space runs low.
- Game packs: Choose what fits picks the games that fit on the phone.
- Removing a game says how much space it freed.

### Changed
- The ? button opens About first.

### Fixed
- Odd save data no longer breaks the list of saves.
- Small text fixes.

## 1.27

### New
- Download a game pack from a link: Add games → Download a game pack. Google Drive and Dropbox links work, and a dropped connection carries on.
- A loading screen when a game opens.

### Changed
- Livelier shelves, simpler headings and add buttons.

### Fixed
- Searching in shelf view.
- Clearer messages when a download breaks off.

## 1.26

### New
- An update button at the top of the game list.
- Every emulator setting in Menu → Play → Emulator settings.
- Official icons for Pokémon spin-off games.

### Changed
- Shelves sorted by generation keep other games apart, and the shelves look new.

### Fixed
- The selected filter no longer shows a box around it.

## 1.25

### New
- Updates from the internet: Pocket Play checks for new versions and installs them when you tap Update.
- The support email in About, the terms and the privacy policy.
- Official icons for Pokémon games.
