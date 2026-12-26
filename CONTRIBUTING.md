# Contributing to the Amiberry Game Database

This repository maintains `whdload_db.json`, the game compatibility database used by Amiberry's WHDLoad booter.

Do not edit `whdload_db.json` directly. CI rejects pull requests that touch it. The file is built automatically from upstream data and the override files in `builder/`.

## How Changes Flow

1. **Submit**: Open an issue using the [Game Settings Update](https://github.com/BlitterStudio/amiberry-game-db/issues/new?template=game-settings.yml) template, or open a pull request that edits files in `builder/`.
2. **Validate**: CI runs lint and schema checks, then posts an entry-level diff in the job summary.
3. **Merge**: A maintainer merges the pull request into `main`.
4. **Publish**: The sync workflow rebuilds `whdload_db.json`, commits it to `main`, and publishes it to GitHub Pages (`db.amiberry.com`).
5. **Distribution**: Users download the updated database inside Amiberry, or receive it bundled in the next Amiberry release.

## Ways to Contribute

### 1. Issue Form (Recommended)

Use the [Game Settings Update](https://github.com/BlitterStudio/amiberry-game-db/issues/new?template=game-settings.yml) issue template.

- Fill in the game name, archive filename (without `.lha`), and SHA1 hash.
- Get the SHA1 with `sha1sum <archive>.lha` (Linux), `shasum -a 1 <archive>.lha` (macOS) or `Get-FileHash -Algorithm SHA1 <archive>.lha` (Windows). Amiberry versions after 8.4.1 also log it when booting a WHDLoad archive, as `WHDBooter - Archive SHA1: ...`; 8.4.1 and earlier only log it when the archive is already in the database.
- Only fill in fields that need to change. Leave unchanged fields at default.
- Submit one issue per archive.

A triage bot matches the archive against the database, posts the exact file changes needed, lists other versions of the same game that share the folder name, and tags duplicates.

### 2. Pull Request

Fork this repository, create a branch, edit files in `builder/`, and submit a pull request.

Valid files to edit:
- `builder/settings/*`: hardware and slave settings.
- `builder/customcontrols/*`: custom controller mappings.
- `builder/snippets/*`: XML snippets for missing games.

Pull requests must not touch `whdload_db.json`.

## Settings Reference

Settings files live in `builder/settings/`. Most files are plain text lists keyed by **subpath** (the game directory inside the archive, shared across all versions of that game). Put one subpath per line.

To find a game's subpath, look at the "Game folder" line in the triage bot's comment, or the `subpath` field of the game's entry in `whdload_db.json`. Versions usually share it (`Turrican2_v1.7_0029` and `Turrican2_v2.1-B_0029` are both `Turrican2`), but variants can differ (`Turrican2_v1.4_CDTV` is `Turrican2CDTV`).

### Flag Files (One Subpath Per Line)

| File | Effect |
|---|---|
| `Chipset_AGA.txt` | Set chipset to AGA. |
| `Chipset_ForceNTSC.txt` | Force NTSC video mode. |
| `Chipset_ImmediateBlitter.txt` | Set blitter mode to immediate. |
| `Control_CD32.txt` | Set CD32 game pad on both port 0 and port 1. |
| `Control_Port0_CD32.txt` | Set CD32 game pad on port 0. |
| `Control_Port0_Mouse.txt` | Set mouse on port 0 and make mouse the primary control. |
| `Control_Port1_CD32.txt` | Set CD32 game pad on port 1. |
| `Control_Port1_Mouse.txt` | Set mouse on port 1. |
| `CPU_ClockSpeed_7.txt` | Set CPU clock to 7 MHz. |
| `CPU_ClockSpeed_14.txt` | Set CPU clock to 14 MHz. |
| `CPU_ClockSpeed_25.txt` | Set CPU clock to 25 MHz. |
| `CPU_ClockSpeed_28.txt` | Set CPU clock to 28 MHz. |
| `CPU_ClockSpeed_Max.txt` | Set CPU clock to maximum. |
| `CPU_CycleExact.txt` | Cycle-exact CPU and chipset. Amiberry's WHDLoad setup is already cycle-exact unless JIT is on, so this only makes the choice explicit. |
| `CPU_ForceJIT.txt` | Enable JIT compilation; turns off cycle-exact and CPU compatible mode. Needs a 68020 or higher (AGA, or `CPU_Model_68020/68030/68040`). |
| `CPU_Model_68000.txt` | Set CPU model to 68000. Non-AGA games only; AGA and CD32 games always get at least a 68020. |
| `CPU_Model_68010.txt` | Set CPU model to 68010. Non-AGA games only; AGA and CD32 games always get at least a 68020. |
| `CPU_Model_68020.txt` | Set CPU model to 68020. |
| `CPU_Model_68030.txt` | Set CPU model to 68030. Needs an Amiberry version after 8.4.1; earlier versions use a 68020 on AGA and CD32 games, and a 68000 on other games when an A600 Kickstart ROM is available. |
| `CPU_Model_68040.txt` | Set CPU model to 68040. On AGA and CD32 games this needs an Amiberry version after 8.4.1; earlier versions use a 68020. |
| `CPU_NoCompatible.txt` | Turn off CPU compatible mode, and with it cycle-exact (cycle-exact needs compatible mode). Takes effect in Amiberry versions after 8.4.1. |
| `CPU_NoCycleExact.txt` | Turn off cycle-exact; CPU compatible mode stays on. Takes effect in Amiberry versions after 8.4.1. |
| `Memory_Z3Ram_1.txt` | Add 1 MB Zorro III RAM; turns off 24-bit addressing. |
| `Memory_Z3Ram_2.txt` | Add 2 MB Zorro III RAM; turns off 24-bit addressing. |
| `Memory_Z3Ram_4.txt` | Add 4 MB Zorro III RAM; turns off 24-bit addressing. |
| `Memory_Z3Ram_8.txt` | Add 8 MB Zorro III RAM; turns off 24-bit addressing. |
| `Memory_Z3Ram_16.txt` | Add 16 MB Zorro III RAM; turns off 24-bit addressing. |
| `Memory_Z3Ram_32.txt` | Add 32 MB Zorro III RAM; turns off 24-bit addressing. |
| `Memory_Z3Ram_64.txt` | Add 64 MB Zorro III RAM; turns off 24-bit addressing. |
| `Memory_Z3Ram_128.txt` | Add 128 MB Zorro III RAM; turns off 24-bit addressing. |
| `Screen_FilteredLowRes.txt` | Turn on **Filtered low resolution**, which averages neighbouring pixels when the Amiga's resolution is higher than Amiberry's output. For games that mix colours from super-hires pixels. Needs an Amiberry version after 8.6.0. |
| `Screen_Height_400.txt` | Force screen height to 400. |
| `Screen_Height_432.txt` | Force screen height to 432. |
| `Screen_Height_480.txt` | Force screen height to 480. |
| `Screen_Height_512.txt` | Force screen height to 512. |
| `Screen_Height_524.txt` | Force screen height to 524. |
| `Screen_Height_540.txt` | Force screen height to 540. |
| `Screen_Height_568.txt` | Force screen height to 568. |
| `Screen_NoCenter_H.txt` | Disable horizontal screen centering. |
| `Screen_NoCenter_V.txt` | Disable vertical screen centering. |
| `Screen_Width_640.txt` | Force screen width to 640 (default is 720). |
| `Screen_Width_704.txt` | Force screen width to 704 (default is 720). |
| `WHD_ExpChip.txt` | Pass `EXPCHIP` to WHDLoad, so the slave's expansion memory (ExpMem) is allocated in Chip RAM. Needs an Amiberry version after 8.5.0. |
| `WHD_Libraries.txt` | Indicate the game requires external WHDLoad libraries. |

Horace's XML also has `Chipset_FastCopper.txt` (`FAST_COPPER`). Only Amiberry-Lite uses it, and Lite reads Horace's XML directly, so `whdload_db.json` never carries `fast_copper`: the converter drops it and the schema rejects it.

### Value Files (`key value`)

Lines in these files contain two tokens separated by whitespace: `<key> <value>`.

| File | Key Type | Value | Effect |
|---|---|---|---|
| `Screen_Height.txt` | subpath | Integer `1` to `576` | Screen height other than the `Screen_Height_*.txt` sizes. |
| `Screen_Width.txt` | subpath | Integer `1` to `754` | Screen width other than the `Screen_Width_*.txt` sizes. |
| `Screen_Offset_H.txt` | subpath | Integer `-754` to `754` | Horizontal offset; disables horizontal centering. |
| `Screen_Offset_V.txt` | subpath | Integer `-576` to `576` | Vertical offset; disables vertical centering. |
| `WHD_DefaultSlave.txt` | archive | Slave filename | Default slave to execute for the archive. |
| `WHD_DataPath.txt` | archive, or `archive/slave` | Directory name | Data directory expected by the slave. |

Screen sizes and offsets are the Width, Height, H. Offset and V. Offset values of Amiberry's Crop and Offset settings, and the ranges are what those settings accept at Amiberry's default (hires, double-line) display. Without a screen height Amiberry crops automatically and ignores the width and both offsets.

An archive key is the archive filename without `.lha`. Some filenames belong to more than one archive (different SHA1s); use the archive's SHA1 as the key to target only one of them. A SHA1 key wins over a filename key, and the triage bot picks the SHA1 key automatically when the filename is shared.

### Name Generation

| File | Format | Description |
|---|---|---|
| `WHD_Longname_Fixes.txt` | `generated name\|fixed name` | Corrections for names generated from a subpath, applied by `builder/make_snippet.py` and `builder/build_db.py`. Names of games in the upstream XML come from upstream and are not changed by the sync. Use `make_snippet.py --name` for a one-off name. |

### Exclusive Groups

A game subpath may appear in at most one file in each of these groups:

- **Screen height**: `Screen_Height_*.txt`, `Screen_Height.txt` (if none match, auto-height is enabled)
- **Screen width**: `Screen_Width_*.txt`, `Screen_Width.txt` (default is 720)
- **CPU emulation**: `CPU_CycleExact.txt`, `CPU_NoCycleExact.txt`, `CPU_NoCompatible.txt`, `CPU_ForceJIT.txt`
- **CPU clock**: `CPU_ClockSpeed_*.txt`
- **CPU model**: `CPU_Model_*.txt`
- **Z3 RAM**: `Memory_Z3Ram_*.txt`
- **Port 0 control**: `Control_Port0_Mouse.txt`, `Control_Port0_CD32.txt`
- **Port 1 control**: `Control_Port1_Mouse.txt`, `Control_Port1_CD32.txt`

Ports are numbered from 0 here, as in the database (`port0`, `port1`) and in `.uae` files (`joyport0`, `joyport1`). Amiberry's Input panel numbers them from 1, the way Amiga manuals and games do ("joystick in port 2"): port 0 is the mouse port, **Port 1** in the panel, and port 1 is the joystick port, **Port 2** in the panel. The same applies to custom controller mappings: `joyport1_...` lines belong to the controller in the panel's Port 2.

### Automatic Rules and Hardware Inheritance

The converter applies these rules before settings files:
- Archives containing `_AGA` or `_CD32` in the filename are set to AGA chipset.
- Archives containing `_CD32` in the filename use CD32 pads on both ports.
- Archives containing `NTSC` in the filename are set to NTSC mode.
- Upstream hardware `chipset` and `cpu` values are preserved unless an explicit settings file overrides them.
- All other hardware keys (blitter, clock, JIT, centering, screen size, offsets, RAM, ports) are fully determined by settings files.

## Custom Controller Mappings

Place custom mapping files in `builder/customcontrols/<subpath>`. The filename must match the game's subpath.

Contents must follow the format Amiberry writes to `.uae` configuration files:

```text
joyport1_amiberry_custom_none_b=Joy2 Up
joyport1_amiberry_custom_none_x=Space
```

Rules:
- Lines must match `^joyport[0-3]_amiberry_custom_(axis_)?(none|hotkey)_[a-z0-9_]+=.+$`.
- An empty file is valid. It clears any controller mappings inherited from upstream for that subpath.

## Adding Missing Games (Snippets)

If an archive is missing from the database, add a snippet file under `builder/snippets/`. Generate it from the archive itself:

```bash
pip install -r builder/requirements.txt
python3 builder/make_snippet.py /path/to/Game_v1.0.lha [More_v1.0.lha ...]
```

This writes a `<game>` element to `builder/snippets/<archive name>` with the archive's SHA1, subpath, slaves, data paths, custom fields, default slave and variant UUID. It generates the display name from the subpath the same way the upstream builder does; pass `--name "Display Name"` to set it yourself, or `--stdout` to print instead of writing. Settings for the game (screen, ports, CPU and so on) go in `builder/settings` as usual.

Each SHA1 may appear in only one snippet element; the linter fails otherwise. Archives that share a name but differ in SHA1 get one element each in the same file. If the archive already has a snippet, `make_snippet.py` refuses unless you pass `--force`, which replaces just that element.

Checked against 18 archives that are already in the database: the generated entries match the upstream ones exactly, except that `make_snippet.py` also records `cpu: 68020` when a slave header requires it.

The conversion report (`--report`, and the job summary in CI) lists each snippet as "added" or as replacing an upstream entry, with the fields that differ.

Snippet files contain one or more bare `<game>` XML elements in the upstream format:

```xml
<game filename="DevilsTemple_v3.0_1222" sha1="1ded50d02c3ec51467f30f21fea3019edab00b5d">
	<name>Devils Temple</name>
	<subpath>DevilsTemple</subpath>
	<variant_uuid>2e0b87ca-1083-5709-bd80-e46242de331b</variant_uuid>
	<slave_count>1</slave_count>
	<slave_default>DevilsTemple.Slave</slave_default>
	<slave_libraries>False</slave_libraries>
	<slave number="1">
		<filename>DevilsTemple.Slave</filename>
		<datapath>data</datapath>
		<custom></custom>
	</slave>
	<hardware>
		CHIPSET=AGA
		PRIMARY_CONTROL=JOYSTICK
		PORT0=JOY
		PORT1=JOY
		SCREEN_AUTOHEIGHT=TRUE
		SCREEN_CENTERH=SMART
		SCREEN_CENTERV=SMART
	</hardware>
</game>
```

`builder/snippets/DevilsTemple` is a hand-written example. Escape `&`, `<` and `>` in names (`make_snippet.py` does this); a malformed snippet stops the build with the file name and line.

Snippets are matched by SHA1. The converter adds new entries or replaces matching entries from upstream, then applies all settings and custom controls on top.

Settings files decide most hardware values, so a snippet's `<hardware>` block is mostly replaced. Only `CHIPSET`, `CPU` and keys no settings file covers (such as `FAST_RAM`) survive. Put screen size, ports, clock and the rest in settings files.

## Duplicate Rules

- **Issues**: One issue per archive. Requests are the same archive when their SHA1s match; the filename is compared only when a request has no SHA1. The bot labels the newer request `duplicate` and points it to the older one. It removes a label it added once the older request is closed or either request changes archive; a `duplicate` label added by a maintainer stays.
- **Settings files**: One entry per game subpath or filename per file. Duplicate lines fail lint checks.
- **Exclusive groups**: A game cannot appear in multiple files of an exclusive group.
- **Database output**: Every entry must have a unique SHA1. The converter keeps the last entry if duplicate SHA1s appear in input data, and lint checks fail if duplicates remain.

## Continuous Integration Checks

The validation workflow (`.github/workflows/validate.yml`) runs on every pull request touching `builder/**`, `converter/**`, `schema/**`, or `whdload_db.json`.

CI checks:
1. **Rejects direct database edits**: Pull requests modifying `whdload_db.json` fail immediately.
2. **Builds database**: Builds base and PR databases from the latest upstream XML using `converter/xml_to_json.py`.
3. **Lints overrides and schema**: Runs `converter/check_overrides.py`:
   - Unknown file names in `builder/settings/`.
   - Duplicate lines or multi-word lines in list files.
   - Conflicts across exclusive groups, such as cycle-exact and JIT for one game.
   - JIT for a game that runs on a 68000 or 68010.
   - Malformed value lines, or screen sizes and offsets outside valid ranges.
   - Slaves listed in `WHD_DefaultSlave.txt` or `WHD_DataPath.txt` missing from the archive, and `archive/slave` keys anywhere except `WHD_DataPath.txt`.
   - Invalid syntax in `builder/customcontrols/` files.
   - Duplicate SHA1 values in the generated database, or in two snippet `<game>` elements.
   - Schema conformance against `schema/whdload_db.schema.json`.
4. **Reports entry changes**: Generates a Markdown diff with `converter/diff_db.py` and writes it to the GitHub Actions job summary. Check the summary tab of the PR run to inspect all added, removed, or modified entries.

## Local Testing

Requirements:
- Python 3.10+
- `pip install jsonschema` (for schema verification)

Commands:

```bash
# 1. Download upstream XML
curl -fsSL -o whdload_db.xml https://raw.githubusercontent.com/HoraceAndTheSpider/Amiberry-XML-Builder/master/whdload_db.xml

# 2. Build the database with local overrides
python3 converter/xml_to_json.py whdload_db.xml out.json --report report.md

# 3. Check overrides and validate schema
python3 converter/check_overrides.py out.json --schema schema/whdload_db.schema.json

# 4. Compare output against the committed database
python3 converter/diff_db.py whdload_db.json out.json
```

## Maintainer Workflow

### Triaging Issues

For issues with the `game-update` label (the issue form adds it):
- `.github/workflows/triage.yml` runs `converter/triage_issue.py` when an issue is opened, edited, reopened, closed, or gets the `game-update` label.
- The bot looks up the archive by SHA1, falling back to filename.
- The bot posts or updates a single comment with:
  - Current database entry details.
  - Proposed file edits in `builder/settings/` and `builder/customcontrols/`.
  - Resulting hardware configuration.
  - Other archives sharing the same subpath that will be affected.
  - Anything it could not map to a settings file, under "Needs a maintainer".
- If an older open issue targets the same archive, the bot adds the `duplicate` label (see Duplicate Rules). After every issue event it also re-checks the other open requests, so labels stay in step when issues close or change.
- To re-check an older issue, add the `game-update` label or run the "Triage Game Settings Request" workflow manually with the issue number.
- If the archive is not in the database, the comment says so. Add a snippet first (see Adding Missing Games). Once that PR is merged and the sync has run, re-run the triage; the bot reads the published `whdload_db.json`.
- Some requests cannot be expressed with the settings files (for example Amiberry options the booter does not set). Reply on the issue rather than approximating; supporting them needs a change to `converter/overrides.py` and to Amiberry.

### Applying an Issue

Read the bot's comment, then add the `accepted` label. `.github/workflows/apply.yml` (script: `.github/scripts/apply-request.sh`) then:

1. removes the `accepted` label: each label is one approval, and adding it again later starts a new run;
2. applies the request, exactly as it read when you added the label, to `builder/` with `triage_issue.py --apply --require-clean`;
3. rebuilds the database from the current upstream XML and runs the same checks as pull requests;
4. commits to `main` as "Apply settings from #N" (crediting whoever added the label) and starts the sync, which publishes the change;
5. comments the database entries that changed and closes the issue. If the request has Additional Notes, the issue stays open: the bot does not act on notes, so close it yourself once nothing else is needed;
6. re-runs triage, which refreshes this issue's comment and the `duplicate` labels of other requests (closing with the workflow token triggers no issue events).

It applies nothing and comments why when:
- the archive is not in the database (add a snippet first);
- an older open request covers the same archive;
- the bot listed anything under "Needs a maintainer" (this includes HTML in the issue body, which can hide text from the rendered page);
- the database already has these settings;
- the checks fail with the changes;
- the issue was edited less than 5 minutes before you added the label, so you may not have seen the edit or the updated bot comment;
- the issue was edited between labelling and the push.

Closing the issue, or removing the label before the run starts, withdraws the approval without a comment. Adding the label again while a run is going makes that run stand down; the new run handles the request as it reads then.

Fix the cause (or check the edited request), then add the label again. Only people who can label issues (triage access or higher) can trigger this. You can also start it from the "Apply Accepted Request" workflow's **Run workflow** button with the issue number; that applies the issue as it reads at that moment. If a run pushed its commit but failed before commenting or closing, re-running it finishes those steps instead of reporting "nothing to change".

For anything the bot can't apply on its own (hand-edited settings, snippets, partial requests), apply locally on a branch from an up-to-date `main`. The script reads `whdload_db.json`, and reads the issue through an authenticated `gh` CLI:

```bash
git switch -c game-<subpath> origin/main
python3 converter/triage_issue.py --issue <N> --apply
git diff
```

Commit, open a pull request with `Fixes #N`, and check that the PR run's job summary lists only the entries you expect under "Entries changed by this PR". After the merge, the sync run on `main` publishes the change; its job summary lists it under "Changes since the last sync".

## How Updates Reach Amiberry Users

1. **Upstream sync**: Horace's builder scans new archives every 1–3 days. This repository runs `.github/workflows/sync.yml` daily at 08:00 UTC and on pushes to `main` touching builder, converter, or schema files.
2. **Publication**: The sync workflow commits updated `whdload_db.json` to `main` and deploys it to GitHub Pages (`https://db.amiberry.com/whdload_db.json`).
3. **Manual user update**: Inside Amiberry, click **Update WHDBooter files** in the **Paths** panel (or launch Amiberry with `--download-whdboot`). Amiberry downloads `whdload_db.json`, backing up the previous copy to `game-data/whdload_db.bak`.
4. **Bundled release update**: Each Amiberry release bundles a copy of `whdload_db.json` refreshed at release time. Starting with the next Amiberry release, Amiberry replaces an older user database with the newer bundled copy at startup, retaining a backup file.
5. **Runtime lookup**: When launching a game, Amiberry uses the entry whose SHA1 matches the archive. If none does, it uses the last entry with the same filename. Amiberry 8.4.1 and earlier take the first entry that matches either the filename or the SHA1.
