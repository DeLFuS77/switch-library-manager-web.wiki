**Diagnostics** (in the footer and in Settings) checks at a glance the keys, the library folders, the titles database,
the free space, the automatic copies and the protection, and tells what to do about what is wrong. **Copy the report**
to ask for help: it holds no key and no password.

**The web interface does not open.** Check that the port is published (`-p 3000:3000`, or the WebUI port on Unraid) and
open `http://<address of the server>:3000`. `docker logs switch-library-manager-web` shows why the app stopped, if it
did.

**"The data folder is not writable".** Set `PUID` and `PGID` to the owner of the folders on the host (on Unraid
`99` and `100`).

**Keys not found.** Put `prod.keys` in the data folder, or set its folder in **Settings**, and save the settings. The
first step of the checklist and the Settings page tell you whether the keys were found.

**A game is missing or shown as an issue.** Open **Issues**: it explains every file that could not be added, for
example a key missing from an old `prod.keys` or a damaged file.

**No covers.** Covers are downloaded from the Nintendo servers during the scan. If your network blocks them, the
placeholder is shown and the next scan tries again.

**Reporting a problem.** Use the [issue tracker](https://github.com/DeLFuS77/switch-library-manager-web/issues). Set
`debug` to `true` in `settings.json` and attach the log, but **never your keys**.

## Tasks keep running

Synchronizations, scans, compressions, file checks and the other tasks run on the server: the browser, the phone or
the computer where you started them can be closed or turned off. They only stop when the app itself stops (its Docker
container or its program), and a stopped file check goes on where it was the next time.
