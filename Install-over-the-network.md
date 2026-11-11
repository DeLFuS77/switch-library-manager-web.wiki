Install over the network serves the games of your library to your consoles, without copying them to the SD card. It is
off until you turn it on in **Settings › Install over the network**, it needs users with a password, and it answers
only on the local network unless you tick **Answer also from outside the local network**.

The list of files the consoles see is made after each scan and kept. In a big library on a NAS, the first time
it can take a few minutes, as every NSZ and XCZ is opened once: meanwhile NXDock shows how far it is.

### NXDock (recommended)

NXDock is the installer for the console of this project; it comes out soon. Open it on the console: it finds the app by itself and shows a code. The app
shows **A console wants to connect** with the same code: check that they match and press **Accept**. The console keeps
its key (you see it in **My account**) and signs in by itself the next times. From there:

- **Send to console** from the page of a game: tick the files (by default, the game and its newest update, unless the
  console is known to have them); the console asks before installing. Its install queue is shown on the web, with
  pause and cancel, and a message when it ends (it can be turned off in **Settings › Notifications**).
- **Saves**: the copies NXDock uploads, 10 per game; pinned ones are never deleted by themselves.
- **Dumps**: if you allow the consoles to upload what they dump, in Settings, NXDock sends them to the folder of the
  dumps and the library scans it. An upload that was cut goes on where it stopped.
- **Cheats** for the version of the game, from the same database as the [Cheats](Cheats) page.

### DBI

Add a console in Settings (**Add console**), copy its key (it is shown only then) and add the line the app gives you
under `[Network sources]` in `sdmc:/switch/DBI/dbi.config`. When you open DBI, the library is among its network
sources, with the folders Games, Updates, DLC and By game.

### Tinfoil, CyberFoil, Sphaira

Add a console the same way and, in the installer, a shop or location with the address of the Tinfoil tab, the user
`console` and the key of the console as the password. You can write a message to show when it opens.

### Extra compression

Files with the extra compression of NXPress are sent decompressed as they are downloaded, so DBI installs them: more
goes over the network, but nothing takes room on the server. NXDock, which reads them, gets them as they are.
**What the console will see** counts the games, updates and DLC offered, and **See the list as DBI sees it** opens it.
