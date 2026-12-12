# Snelli-1 Graphical AVR Miner

<img width="1280" height="721" alt="image" src="https://github.com/user-attachments/assets/9a56ee4a-4c27-441e-8dd8-ac7c0d39e233" />


Windows GUI wrapper for the **Official Duino-Coin AVR Miner 4.3**. The GUI
enumerates candidate USB-serial ports and tests for an AVR firmware response,
writes the official miner's `Settings.cfg`, starts the miner, and displays its
console output.

The GUI is community-made and is not an official or verified Duino-Coin
program. It delegates mining to the separately supplied Official AVR Miner;
obtain that executable from an official Duino-Coin release.

> [!CAUTION]
> ## WINDOWS ONLY
> This GUI and its AVR Miner integration are intended for Windows 10/11.
> It requires the official `AVR_Miner.exe` beside the selected Python script.
> The AVR board must already have compatible Duino-Coin firmware flashed.

## How it works

```text
Graphical Miner
  ├─ scans candidate COM ports and checks the AVR firmware hash-test response
  ├─ writes Duino-Coin AVR Miner 4.3\Settings.cfg
  └─ starts AVR_Miner.exe and displays its output
          ├─ opens the configured AVR COM ports
          └─ handles pool connections, jobs, shares, and mining protocol
```

The Official AVR Miner child process owns the mining COM ports. The GUI does
not mine in parallel. Do not start a second AVR Miner or use a serial monitor
on those ports while it is running. Stop the child before refreshing the
device list.

The GUI's startup scan sends the standard AVR hash-test request to candidate
ports and closes them afterward. Passing this check does **not** prove that a
port is connected to physical AVR hardware: a serial emulator could imitate
the USB identifiers and protocol response. The scan is not a hardware
attestation or a pool-mining test. Use only the hardware you actually have and
do not report it as a different device class. Likewise, seeing **AVR PROCESS
RUNNING** or a miner startup message does not prove a pool connection or
accepted share. Check the captured Official AVR Miner output for actual
accepted/rejected shares, and treat account-monitor confirmation as a separate
check.

## Requirements

- Windows 10 or 11.
- Python 3.11 or newer with the `py` launcher.
- `pyserial`:

  ```powershell
  py -3.11 -m pip install pyserial
  ```

- The genuine Official Duino-Coin AVR Miner 4.3 executable, named exactly
  `AVR_Miner.exe`, placed in the same folder as the Python script.
- Physical Arduino AVR boards with compatible Duino-Coin firmware and the
  required USB-serial drivers.
- A Duino-Coin username and, if the account requires one, the original mining
  key.

This project does not flash firmware or install USB drivers.

## Run

From the project folder, run one GUI version:

```powershell
py -3.11 .\snelli_1_miner_v4_5.py
```

The second script, `snelli_1_miner_v4_8_redundant .py`, is a separate 4.8
variant. Its filename contains a space before `.py`; preserve it when invoking
the file. Do not run both GUI versions at the same time because they share
settings and can contend for the same devices.

1. Connect the AVR boards and wait for startup Auto Config to finish.
2. Enter the username and the **raw, original mining key** in Settings.
3. Optionally save settings. The GUI stores its own settings at
   `%LOCALAPPDATA%\Snelli-1 Miner\settings.json`.
4. Click **START AVR MINER**. The GUI writes the official settings file and
   launches the adjacent `AVR_Miner.exe`.
5. Read the captured output in the GUI log. Use **STOP AVR MINER** to stop only
   the child process launched by this GUI.

If `AVR_Miner.exe` is missing, the GUI reports the exact expected path. The
GUI does not search for or kill unrelated miner processes.

## Mining-key and `Settings.cfg` format

The two applications use different key formats:

- The GUI's `settings.json` stores the original raw key and sends it to the
  Official AVR Miner configuration writer.
- The generated Official AVR Miner `Settings.cfg` stores the UTF-8 bytes of
  that raw key as standard Base64, as expected by AVR Miner 4.3. AVR Miner
  decodes it before contacting the pool.
- Base64 is reversible encoding, **not encryption**. Protect
  `settings.json`, `Settings.cfg`, and their backups.

On **START AVR MINER**, the GUI writes:

```text
<GUI folder>\Duino-Coin AVR Miner 4.3\Settings.cfg
```

The child process is launched with the GUI folder as its working directory so
Official AVR Miner 4.3 reads that same file. The generated file is UTF-8
without a BOM, uses **CRLF (`\r\n`) on every line**, and ends with CRLF. Its
section and fields match AVR Miner 4.3:

```ini
[AVR Miner]
username = your_username
avrport = COMx,COMy
donate = 0
language = english
identifier = None,None
debug = n
soc_timeout = 10
avr_timeout = 10
discord_presence = n
periodic_report = 300
mining_key = BASE64_OF_RAW_KEY
```

COM ports are discovered dynamically; `COMx` and `COMy` above are examples.
The `identifier` value is repeated once per configured port. By default the
GUI's rig name is `None`, which writes `None` for each port. Keep that default
when you want the same baseline as an accepted `identifier = None` config.
If you choose a custom rig name, do not include commas or line breaks.

Before replacing a different existing `Settings.cfg`, the GUI makes a
timestamped backup beside it and prints the backup path in the live log. If
the generated config causes problems, stop the child, restore the exact
printed backup, and restart the GUI. A matching existing config is left
untouched.

The key in `settings.json` is plaintext. The key in `Settings.cfg` and its
timestamped backups is Base64, which is also plaintext in practical terms.
Keep the project folder private and do not share either file or logs containing
account details.

## Settings and pool behavior

The GUI writes the official fields `username`, `avrport`, `donate`, `language`,
`identifier`, `debug`, `soc_timeout`, `avr_timeout`, `discord_presence`,
`periodic_report`, and `mining_key`. The pool host and port controls, if set in
the GUI, are used only by its **POOL STATUS** preflight; Official AVR Miner
uses its own pool selection.

The GUI's rotating log is stored at:

```text
%LOCALAPPDATA%\Snelli-1 Miner\miner.log
```

The wrapper captures the child's stdout and stderr, redacts the configured raw
and Base64 key values, and displays the output in the live log. If the official
miner requests a key interactively, the GUI prompts for the raw key and sends
it to the child; the child stores it as Base64 in `Settings.cfg`.

## Troubleshooting

<details>
<summary><strong>AVR_Miner.exe was not found</strong></summary>

Place the Official AVR Miner 4.3 executable beside the Python script and name
it `AVR_Miner.exe`. The GUI does not guess among other executable names or
versions.

</details>

<details>
<summary><strong>The mining key is rejected</strong></summary>

Enter the original raw key in the GUI, not the Base64 text copied from another
AVR Miner `Settings.cfg`. The GUI performs the Base64 conversion when writing
its own config. If you manually edit `Settings.cfg`, preserve the whole-file
UTF-8/no-BOM and uniform-CRLF format.

</details>

<details>
<summary><strong>A COM port is busy or AVR Miner cannot open it</strong></summary>

Stop other AVR Miner instances and close Arduino IDE Serial Monitor or any
other program using the port. The GUI's scan releases the ports before
launching the child. Do not refresh the device list while the child is running;
stop it first.

</details>

<details>
<summary><strong>The GUI says the AVR process is running but shares are not accepted</strong></summary>

Process startup only means Windows launched the executable. Read the captured
AVR Miner output for key errors, COM errors, pool connection, and accepted or
rejected shares. The GUI's hash-test scan and pool-status preflight are not
proof that a share reached the pool.

</details>

## Project files

- `snelli_1_miner_v4_5.py` — version 4.5 GUI wrapper.
- `snelli_1_miner_v4_8_redundant .py` — separate version 4.8 variant.
- `AVR_Miner.exe` — supplied separately by the user; must be Official AVR
  Miner 4.3 and placed beside the selected GUI script.

This community project is not an official Duino-Coin release. See `LICENSE`
for this project's license. Duino-Coin and its miner have their own licensing
and attribution terms; review the upstream license before redistribution.

## Earnings and account disclaimer

This community wrapper is provided without a guarantee of earnings, accepted
shares, or account and reward outcomes. Use it at your own risk. To the fullest
extent permitted by law, the authors and contributors are not liable for lost
earnings, account or balance changes, penalties, or other damages arising from
its use; this does not limit rights that cannot legally be excluded.

Kolka adjustments and account decisions are made by Duino-Coin, not this
project. If you believe an adjustment is incorrect or unclear, contact the
Duino-Coin team with relevant timestamps and miner logs. Never include your
mining key or password. This project cannot inspect, explain, or reverse
pool-side decisions.
