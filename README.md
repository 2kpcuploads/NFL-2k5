ESPN NFL 2K5 (PS2, NTSC-U SLUS-20919) - modded disc + 1970-2026 rosters, release 2.1
By Steve and Claude, 15 Dec 2026

New in 2.1: VIDEO halftime and post-game highlights on PS2 (with a pre-formatted virtual hard drive),
a specialty roster card with 16 all-time rosters, new player portraits, a full roster audit, more real draft
class options, and cleaner decade rosters.
Release 2.1 has a NEW disc patch (it adds the new player portraits). Apply it to your ORIGINAL ISO, even if you
built the 2.0 ISO; the 2.0 patch file is replaced.
No game disc or ISO is included. You apply the patch to your own dump of the game.

WHAT'S INSIDE
  NFL2K5_Release_2.1.xdelta                 the disc patch (apply it to your own original ISO)
  memcards/NFL2K5_rosters_1970s_team.ps2     rosters 1970-1979 (32 MB memory card)
  memcards/NFL2K5_rosters_1980s_team.ps2     rosters 1980-1989 (32 MB)
  memcards/NFL2K5_rosters_1990s_team.ps2     rosters 1990-1999 (32 MB)
  memcards/NFL2K5_rosters_2000s_team.ps2     rosters 2000-2009 (32 MB)
  memcards/NFL2K5_rosters_2010s_team.ps2     rosters 2010-2019 (32 MB)
  memcards/NFL2K5_rosters_2020s_team.ps2     rosters 2020-2026 (16 MB)
  memcards/NFL2K5_rosters_specialty.ps2      NEW: 16 specialty rosters (16 MB, see below)
  hdd/DEV9hdd_formatted_40GB.zip             NEW: pre-formatted 40 GB PS2 hard drive for video highlights
  patches/SLUS-20919_EB1CC5FE.pnach          OPTIONAL: real draft class data for franchise mode (see below)
  OS_post_release_2.1.txt                    the forum post

1. CHECK YOUR ISO
  The patch only works on the standard US dump of the game (Redump "ESPN NFL 2K5 (USA)", v1.01):
    size  4,665,081,856 bytes
    MD5   46ef5e7a2e155994e7c3e5627293e068
  The patched disc will be:
    size  5,046,824,960 bytes
    MD5   486d1ba590d513ecfedc1f88dc957f41
  Built the 2.0 ISO before? Build a new one from your original ISO: the 2.1 disc has the new portraits, and the
  roster cards point to them (on the 2.0 disc those players would show other men's photos).

2. APPLY THE PATCH
  Windows: xdelta UI or Delta Patcher. Mac / Linux: Delta Patcher.
    Original file = your ESPN NFL 2K5 ISO
    Patch file    = NFL2K5_Release_2.1.xdelta
    Output        = a NEW file, e.g. "ESPN NFL 2K5 (Release 2.1).iso" (keep your original ISO)
  Command line (any system with xdelta3):
    xdelta3 -d -s "ESPN NFL 2K5.iso" NFL2K5_Release_2.1.xdelta "ESPN NFL 2K5 (Release 2.1).iso"
  You need about 5 GB of free space for the new ISO.

3. SET UP PCSX2
  - Add the new ISO to PCSX2's game list and boot it. Nothing needs to be ticked: the gameplay patch is built
    into the disc. (PCSX2 shows the new disc's CRC as EB1CC5FE. Old SLUS-20919_42F9D5AF.pnach files from
    earlier releases do not load on this disc, and they are not needed.)
  - Rosters: copy the memory card(s) you want into PCSX2's "memcards" folder (Settings > Folders shows where it
    is; usually Documents\PCSX2 on Windows, ~/Library/Application Support/PCSX2 on Mac). In Settings > Memory
    Cards put a roster card in Port 2 and keep your own card in Port 1. Swap cards to change decades.
  - Sliders: leave every slider at 50 and pick your difficulty (Custom = no change). Everything is tuned for
    default sliders.

4. OPTIONAL (RECOMMENDED): VIDEO HIGHLIGHTS
  On Xbox, halftime and post-game shows play video replays of the big plays. The PS2 version can do the same,
  but only with a formatted PS2 hard drive; without one it shows still pictures. The game can't format a drive
  itself and a new PCSX2 drive is blank, so a pre-formatted drive is included.
  - Unzip hdd/DEV9hdd_formatted_40GB.zip. It is a 42 MB download that unpacks to a 40 GB file
    (DEV9hdd.raw), so you need 40 GB free. Put it wherever you like.
  - PCSX2: Settings > Network & HDD. Tick "Enable HDD" and set the HDD file to that DEV9hdd.raw.
    Do NOT click "Create" (that would replace it with a blank drive).
  - Boot the game fresh (not from a save state; the game looks for the drive only at boot). The game makes
    its own space on the drive the first time.
  - Keep the file: the game uses it from then on.
  Advanced: you can format your own image instead with pfsshell (github.com/ps2homebrew/pfsshell):
    device DEV9hdd.raw  /  initialize yes

5. OPTIONAL: REAL DRAFT CLASSES IN FRANCHISE MODE
  The real draft classes (the 1971-2025 drafts) are too large to build into the disc, so they come as a small
  PCSX2 patch file for this disc:
  - Copy patches/SLUS-20919_EB1CC5FE.pnach into PCSX2's "patches" folder.
  - Right-click the game > Properties > Patches. Tick the "Real Draft Class Data" parts that cover the seasons
    your franchise will play (ticking more than one is fine):
    Part 0 = the 1971-1990 drafts, Part 1 = the 1991-2008 drafts, Part 2 = the 2007-2025 drafts.
  - Optional: "Draft Classes - Use The YYYY Draft First" (start the classes from a year you choose) or
    "Draft Classes - Next Draft Only" (pick the next class once). Tick at most one of each.
  - Optional, for when the real classes run out (after the 2025 draft):
      "When The Real Classes Run Out: Start Over At 1971"     - 1971, 1972 ... again, skipping used classes
      "When The Real Classes Run Out: Use The Franchise Season Classes" - after a Use First sequence passes
                                                                 2025, go back to your franchise's own year
    Tick both to use the franchise's own classes first, then start over at 1971.
  - Optional: "Random Real Class Every Offseason (No Repeats)" - a random real 1971-2025 class at every
    season advance; never the same class twice in one franchise. Tick Parts 0, 1 and 2 with it.
    These three options skip a class whose players are still in your league.
  Without this file, each franchise save still holds the real class for its first draft; later drafts use
  the game's own made-up classes. The 1971-1980 classes are the real drafted rookies who made a roster, with
  their real draft slots (fewer players than later classes; the rest of each class is the game's own prospects).
  After changing patch switches, restart PCSX2 and boot fresh (save states keep the old patch code).

EACH SEASON HAS THREE SAVES (decade cards)
  "<year> Week 1"     roster as of the season opener (load it, then play exhibition or start a season)
  "<year> Playoffs"   roster as of the playoffs
  "<year> Franchise"  a ready-made franchise: Week 1 roster, that season's REAL schedule and divisions, and the
                      real draft class for the next draft
  With no roster card loaded, Play Now uses the 1990 teams built into the disc.
  Start franchises with Preseason Games OFF (see Known limits).

THE SPECIALTY CARD (16 rosters)
  Each is a full league: 32 teams of 53, a free-agent pool, real coaches, and each team's era (uniforms,
  playbook, field) set to its coach's season. Load them like any roster save.
  Greatest Players      every player's best season, on the franchise he played for, with its best coach
  1970s ... 2020s       the same, one roster per decade (6 rosters)
  Best Team Seasons     each franchise's best season (Super Bowl champions first), playoff roster
  Best Rookie Seasons   each franchise's best rookies at every position
  Great Teams           each franchise's highest-rated season
  Draft Classes         the 32 best draft classes, one per team (2017, 2011, 2010, 2018, 2003, 1983 ...)
  Colleges              the 32 best college programs, one per team (Alabama, Ohio State, USC ...)
  Hall of Fame          the Greatest Players draft with Hall of Famers first
  Undrafted & Late Picks  undrafted players and late-round picks
  Fantasy Draft Pool    an all-time snake draft
  One-Year Wonders      players whose best season stood far above the rest of their career
  Joe Montana is on the 49ers.

WHAT'S NEW IN 2.1
  - Video halftime and post-game highlights on PS2 with the included pre-formatted hard drive (step 4).
  - Specialty roster card: 16 all-time rosters (above).
  - New player portraits: about 120 stars who had no photo (Montana, Marino, Elway, Staubach, Butkus,
    Mahomes, Purdy, the Watts and more) now show their own picture on player cards. About 400 more
    players who had a photo on the disc but weren't using it (Shannon Sharpe, Bruce Smith, Rich Gannon's early
    years) now show it in every season.
  - Roster audit of every season: names, birth dates, years pro, college, height and weight checked against
    real records (about 24,000 wrong birth dates and 13,500 wrong colleges fixed); no modern players in
    historic seasons and no historic players in modern ones; coach names checked.
  - QB speed fixed for a few quarterbacks who were far too fast (Mac Jones 2021-24, Aaron Rodgers 2019-24,
    Brad Johnson 2004-08).
  - Draft classes: new options for when the real classes run out (start over at 1971, or go back to the
    franchise's own years) and a random real class every offseason with no repeats in a franchise.
  - Decade rosters cleaned up:
    - Modern players who had leaked into 1970s and 1980s rosters (Lamar Jackson on a 1975 team, etc.) are
      replaced by real players of that era.
    - Fake filler players from the community base files are replaced by real players from that season where
      one exists, otherwise by low-rated made-up players (64 overall or lower), so no fake name outrates a
      real starter.
    - 124 misspelled real names corrected.
    - Garbled coach names fixed (135 team-seasons, e.g. Madden and Shanahan).

WHAT'S NEW IN 2.0
  The disc
  - The whole 1.5 gameplay, sim and franchise patch is built in (no patch switches to manage), plus the deep
    passing work below.
  - Era playbooks: every team gets a playbook for its era - 1970s, 1980s, 1990-95, 1996-2002, 2003-10 (the
    game's own 2004 books) and 2011+ - built from the game's own plays and formations.
  - Season uniforms, logos and menu art, and season playing surfaces (grass or turf by stadium and year).
  - 1970-2026: real schedules, divisions and season ids for every season from 1970, so a 1970s franchise
    rolls into the 1980s and 1990s. Dates, birth dates and stat years show the real year.
  - Team ratings on one all-time scale: the best teams in history rate in the high 90s (1985 Bears defense
    100), an average team about 70.
  Gameplay
  - CPU ball carriers see the blocker in front of them and cut to the open side instead of running up his
    back; when both sides are closed they stay on course.
  - Run blockers pick up the defender threatening the runner's lane, pulling linemen turn upfield onto the
    nearest man, and blockers who come off a block find a new man. Two blockers no longer chase the same
    defender. Works on kick and punt returns too.
  - Your QB: throw power follows how long you hold the button, deep balls reach each QB's real range
    (less on the run), a light touch floats the ball higher, and an overthrown short pass is harder to catch.
  - Fixes for two PS2 floating-point quirks that made some decisions in our added code act on stale results.
  Rosters
  - Every season from 1970 to 2026 (57 seasons) on six decade cards, rated on a new value-based scale.
  - Every Franchise save starts with that year's real draft class, and the optional patch file brings in
    the real class for every later draft from 1971 to 2025.
  - 2026 is projected from in-season data and will be replaced with the final 2026 data after the season.

KNOWN LIMITS
  - Start franchises with Preseason Games OFF. With preseason on, the end of the first preseason runs the
    offseason moves (trades, signings) a season early.
  - 1970-1989 seasons use the 1990 playoff format, kickoff rules and a 16-game schedule.
  - The standings screen shows 4 teams per division, so 5-team divisions are cut off on that screen (the
    standings themselves are right).
  - Some old-stadium details (Busch Stadium, Soldier Field and Candlestick turf; Coach's Desk, sideline and
    Super Bowl art) still use the 2004 look.
  - The NFL 2K5 Editor and spreadsheets from release 1.5 are not part of 2.x.
  - A franchise started from 2025 or 2026 uses the game's own schedule for later seasons.
  - Specialty rosters are for exhibition and season play; they have no real schedule or draft class.

IF SOMETHING DOESN'T WORK
  - The patcher says the source doesn't match: your ISO is a different dump or version. Check its MD5
    (step 1).
  - Still pictures at halftime: check that "Enable HDD" is ticked and points to the included DEV9hdd.raw,
    and boot fresh instead of loading a save state.
  - Saves missing on a 32 MB card: PCSX2 supports 8-64 MB cards; report it (below) if your setup won't show them.
  - The optional pnach isn't listed under Properties > Patches: its name must be exactly
    SLUS-20919_EB1CC5FE.pnach, in the "patches" folder (not "cheats").

DOWNLOADS AND BUG REPORTS
  Latest release: https://github.com/2kpcuploads/NFL-2k5/releases/latest
  Report a problem or ask a question: https://github.com/2kpcuploads/NFL-2k5/issues

SOURCES AND THANKS
  nflverse (rosters, depth charts, play-by-play, schedules, draft), Pro-Football-Reference / Stathead,
  FiveThirtyEight game data, the Pro Football Hall of Fame list, NFL2K5Tool, pfsshell (ps2homebrew), and the
  community rosters this builds on: 2K-All, CMod and Roster Revitalization.
