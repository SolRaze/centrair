centrair

Old 3DS on Luma3DS driven from a Mac | Relay app on the console | Azahar streams its games over Artic Base

contents
- relay/ console app + Luma plugin, fork of ArticBaseServer | FTP server, SITE commands, CIA install, save sync, updates from this repo's releases
- centrair/ Mac CLI | files over FTP | SITE commands | screenshots | CIA install | 3dslink | input over Rosalina InputRedirection | `centrair --help`
- flac-scan.py/ FLAC on the card above 16-bit 48 kHz, the Old 3DS limit

relay
main page | Broadcast a game row | icon tiles Saves, Titles | Inbox, Settings | d-pad or touch | START exits | B back
settings page | icon tiles Wi-Fi, Update | Theme, Clock
- broadcast/ arms the Artic Base plugin | connect from Azahar, pick the game on HOME
- core/ sysmodule `0004013000F0E702`, base memory region | outlives Relay, HOME, games | Relay writes it to `/luma/sysmodules`, starts it at launch
  needs Luma `enable_external_firm_and_modules = 1` | denies sleep | lid shut: backlights and every LED but Wi-Fi off | lid open restores
  `/3ds/relay/core.status` every 6 s: memory per region, SD, NAND, battery, docked, lid | events in `core.log`
  L+R held skips it | at most two starts per boot | `0xF0E7` unique id, low byte 02 or PM panics
- sync/ every installed app's save and extdata both ways with `sdmc:/3ds/relay/saves/<TID>.sav` `.ext` | last synced hash per title in `sdmc:/3ds/relay/sync` | one side changed = it wins | both changed = console wins | runs at launch, before Broadcast, Sync now | computer side `centrair saves pull|push`
- backups/ replaced copy kept as `saves/old/<TID>/<YYYYMMDD-HHMMSS>.sav` `.ext` | newest 10 per kind | stamp from the console clock
- saves page/ Sync now | titles by name, copy time | A opens backups | A twice restores one | console's copy kept as a backup first | `saves/in/<TID>.sav` `.ext` always wins, same path
- limits/ archive over half the free heap skipped, logged, ~12 MB | extdata id from the title's exheader by AM, unique id when AM has none | unreadable `saves/in` copy renamed `.bad` | unreadable store copy kept as a backup, console's copy sent
- titles/ SD and card apps by name and size | A twice uninstalls an SD one with its update and DLC | save synced to relay's store first, refused when that fails | relay, FBI and 3hs never uninstall
- inbox/ installs every CIA in `sdmc:/3ds/relay/inbox`, moves each to `done` | drop files there over FTP or on the card
- wifi/ network, bars, IP on top | saved connections 1 to 3 by name, A connects, seconds counted | A on an empty one or Y on any: keyboard for name and password, saved WPA2 AES or open, then connects | Wi-Fi off and on | Internet settings opens System Settings for proxy and IP
- clock/ Clock tile | SNTP from `pool.ntp.org`, each resolved address in turn + Luma `ntp_tz_offset_min` | RTC set, user offset zeroed, as Rosalina does | at launch when the clock reads before 2024, before the update check | TLS fails on a wrong clock
- update/ latest release of this repo, `build` + `relay.cia` | checked at launch | installs only a newer stamp
- https/ libcurl + mbedTLS, roots embedded at build | the console's own TLS fails GitHub's handshake
- build/ devkitPro 3ds-dev + 3ds-curl | `3gxtool` `bannertool` `makerom` on PATH | `make -C relay` | `make -C relay release` uploads
- build id/ `<commit>[+]@<yymmddhhmm>` | `+` dirty tree | stamp orders updates
- SITE/ `centrair site help` | SYNC INBOX UPDATE CLOCK run Sync now, Inbox, Update, Clock remotely | FETCH <url> downloads and installs a CIA | UNINSTALL <id> | one request waits at a time, a second answers 450 busy | WIFI <1-3> <name> [password] %XX-escaped, `centrair wifi` asks the password
- screens/ off after 20 s idle with an FTP client | off while the lid is closed, FTP keeps running | `SITE LIGHT` shares the state | any button lights them, that press does nothing else
- input/ UDP 4950, Rosalina InputRedirection's packet | buttons and touch on Relay's pages, `centrair press` `centrair touch` | Rosalina holding the port takes it instead
- jobs/ sync, inbox, update, clock, restore on a worker thread below FTP | menu and transfers keep running
- themes/ `mono` | `memcard` | choice in `sdmc:/3ds/relay/theme`

gotchas
- HOME caches icons per title version | new icon needs a version bump
- title icon/ exefs `icon` refuses a read shorter than the whole SMDH, 0x36C0, `E0C046F9`
- AM's CIA file fails unaligned writes | HTTP body written in 64 KB pieces
- Artic Base port 5543 takes one client then stops listening | never probe it
- Rosalina menu open = InputRedirection deaf, FTP down

license mit
