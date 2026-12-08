Test OS ROM for basic diagnosis of RAM problems on a BBC B/B+/Master
that's too broken to boot the OS as normal.

For any comments/problems/suggestions/etc., please
[make a GitHub issue](https://github.com/tom-seddon/beeb_test_os/issues)
or post in the
[StarDot thread](https://www.stardot.org.uk/forums/viewtopic.php?p=426927).

# Installation

Download ZIP file for latest release: https://github.com/tom-seddon/beeb_test_os/releases/latest

Unzip somewhere.

The ZIP file contains multiple ROM images, organized in folders named
after the ROM size in KB. Pick the right one according to system of
interest and size of PROM you have to hand (see list below).

Program ROM and insert in specified socket.

## BBC B

- `16/beeb_test_os.b.bin`
- `32/beeb_test_os.b.bin`
- `64/beeb_test_os.b.bin`

Insert ROM in socket IC51.

If LK25 has been changed for testing purposes, please ensure it is set
to North, the standard position for a 32 KB BBC B.

## BBC B+/BBC B+128

(Note that the B+128 sideways RAM is not tested. Sorry!)

- `16/beeb_test_os.bplus.bin`
- `32/beeb_test_os.bplus.bin`
- `64/beeb_test_os.bplus.bin`

Insert ROM in socket IC71.

## Master Compact/Olivetti PC 128 S

- `32/beeb_test_os.master.bin`
- `64/beeb_test_os.master.bin`

Insert ROM in socket IC49.

## Master 128

- `128/beeb_test_os.master.bin`

The MOS ROM socket is IC24. 28-pin 1 Mbit PROMs don't exist; you'll
need an 32-pin PROM with an adapter (e.g.,
https://mdfs.net/Info/Comp/BBC/SROMs/MegaROM.htm), or one of the
commonly available switchable flash ROM MOS devices.

(It's not plug and play, but with a bit of effort you can reportedly
also use the 64 KB ROM image, `64/beeb_test_os.master.bin`. See this
StarDot thread:
https://www.stardot.org.uk/forums/viewtopic.php?t=30389)

# How to use the test OS

The system will need a functioning keyboard and system VIA and you'll
need a display. Please unplug peripherals: floppy disk drive, 1 MHz
bus peripherals, second processor, and so on.

Program the test OS into a ROM as above, plug the ROM into the
appropriate socket, and power on the system. The expected result is a
teletext display, possibly empty, possibly showing some random junk
(don't worry about the exact contents), with flashing caps lock/shift
lock LEDs. The flashing LEDs indicate the ROM has initialised and is
ready.

(If you don't get a steady display, or the LEDs don't flash -
something is wrong that's out of the scope of this ROM.)

You can get the ROM back into this initial state by pressing BREAK. It
might not always be obvious from the display that anything has
happened, so watch for the flashing LEDs, which is unique to the
initial state.

First thing to try: press `M` for a standard memory test. A sequence
of values will be written to memory and read back, and any
discrepancies will be reported. You'll see the screen fill with
various changing characters as it goes. This process will run until it
finds a problem, with no time limit - so if it's still running after
you've left it overnight, there's no obvious problem with the RAM at
least.

If an error occurs, you'll see a display with three rows of text: 1
character indicating the error type, then a 2-digit hex number, then a
4-digit hex number.

If the error type is `!`, something surprising happened - see the
section on non-memory problems below.

Otherwise, it indicates a memory error. Next steps depend on type of
system: B, B+/B+128, Master 128, or Master Compact/Olivetti PC 128 S.

## B

A failure from the standard memory test gives you an indication that
there's an error, but you'll need to run additional tests to check for
further problems and to narrow it down to the probably failing ICs.

So next thing to do is a memory test with options - press BREAK to get
back to the initial state, then do `O`, then follow [the memory test
with options instructions below](#main-memory-test-with-options),
selecting `Y` for the memory refresh mode, `L` for the memory region,
and using `00` for the ignore mask.

If you get an error from this, repeat the process, but this time, for
the ignore mask, use the 2-digit value displayed on the failure
screen. Keep going until you get a successful run, or until the ignore
mask would be `FF`. Note the final ignore mask either way and read it
off from the [B table for the L region](./docs/table.b.L.md) to figure
out the likely problem ICs.

That will test half of the RAM ICs. For the other half, repeat the
process as above, this time selecting `H` as the memory region. Use
the [B table for the H region](./docs/table.b.H.md) to figure out the
likely problem ICs.

## B+

A failure from the standard memory test gives you an indication that
there's an error, but you'll need to run additional tests to check for
further errors. So next thing to do is a memory test with options -
press BREAK to get back to the initial state, then do `O`, then follow
[the memory test with options instructions
below](#main-memory-test-with-options), selecting `Y` for the memory
refresh mode, and using the 2-digit value from the initial failure
screen for the ignore mask.

(The memory region option doesn't apply to the B+.)

If you get an error from this, repeat the process, but this time, for
the ignore mask, use the 2-digit value displayed on the previous
failure screen. Keep going until you get a successful run or until the
ignore mask would be `FF`. Note the final ignore mask either way, and
read it off from the [B+ table](./docs/table.bplus.md) to figure out
the likely problem ICs.

## Master 128

A failure from the standard memory test gives you an indication that
there's an error, but you'll need to run additional tests to check for
further problems and to narrow it down to the probably failing ICs. So
next thing to do is a memory test with options - press BREAK to get
back to the initial state, then do `O`, then follow [the memory test
with options instructions below](#main-memory-test-with-options),
selecting `Y` for the memory refresh mode, `M` for the memory region,
and using `00` as the ignore mask.

If you get an error, repeat the process, this time using the 2-digit
value displayed as the ignore mask. Keep going until you get a
successful run or until the ignore mask ends up `FF`. Note the final
ignore mask, and look it up in the [Master 128 table for the M
region](./docs/table.master_128.M.md) to find the likely problem ICs.

That wil test half of the RAM ICs. For the other half, do the same
thing again, but with a different region, depending on the paged
ROM/RAM link setup (see Master Reference Manual part 1, page F.5.5),
as per the following table.

| LK18 | LK19 | Region | Notes                             |
|------|------|--------|-----------------------------------|
| West | West | `S`    | Default setup, most likely        |
| East | West | `6`    |                                   |
| West | East | `4`    |                                   |
| East | East | N/A    | Skip this whole step in this case |

Whether you test the `S`, `4` or `6` region, look up the result in the
[Master 128 table for the S region](./docs/table.master_128.S.md) to
find the likely problem ICs.

## Master Compact

A failure from the standard memory test gives you an indication that
there's an error, but you'll need to run additional tests to check for
further problems and to narrow it down to the probably failing ICs. So
next thing to do is a memory test with options - press BREAK to get
back to the initial state, then do `O`, then follow [the memory test
with options instructions below](#main-memory-test-with-options),
selecting `Y` for the memory refresh mode, `M` for the memory region,
and using `00` as the ignore mask.

If you get an error, repeat the process, this time using the 2-digit
value displayed as the ignore mask. Keep going until you get a
successful run or until the ignore mask ends up `FF`. Look it up in
the [Master Compact table for the M
region](./docs/table.master_compact.M.md) to find the likely problem
ICs.

That wil test half of the RAM ICs. For the other half, do the same
thing again, this time for region `S`. Look the failure result up in
the [Master Compact table for the S
region](./docs/table.master_compact.S.md) to find the likely problem
ICs.

# Non-memory problems

If you get an error screen with a `!`, something surprising happened
that isn't related to the testing of the memory.

The second row of text, a hex number, indicates the cause, one of the
following values:

- `01` - NMI occurred. Check for noisy NMI input to the CPU. Consider
  removing floppy disk controller and/or Econet hardware
- `02` - IRQ occurred, or `BRK` instruction encountered. The ROM runs
  with IRQs disabled, so you can probably assume this means a `BRK`
  instruction was encountered. The ROM deliberately does not include
  any `BRK` instructions, so this might suggest issues with the CPU
  data bus and/or ROM
  
----

# Reference manual

You'll need a functioning keyboard and system VIA. The system ideally
needs to be able to produce a display of some kind - some basic
testing is posible without (the keyboard LEDs do show some
information) but you don't get much info that way.

Power on BBC Micro.

On startup, to make it easier to monitor the startup process with a
logic analyzer, the test OS does 5 writes of $00 to address $0000,
does some minimal system initialisation (including attempting to
silence the sound), then does 10 writes of $00 to address $0000.
(Watch CPU A15 and CPU A8 - all other writes on startup should be to
the I/O region and the stack.)

If this is a power-on reset, it selects mode 7.

Then it enters its its "UI", indicated by alternately flashing caps
lock and shift lock LEDs.

You can tap the following keys:

- `0`, `4`, `7` - select display mode and wait for another option

- `2`, `8` - select mode 2/"mode 8", display colour test screen (see
  below), and wait for another option

- `E` - select Mode 7, show Ceefax engineering test page, and wait for
  another option

- `M` - memory test

- `O` - memory test with options

- `V` - visual tests: fill memory with patterns, change display base
  address (no automatic testing here; you just look at the results)

- `X` - memory test failure example display

- `f1` - ROM build date

- `f1` (with `SHIFT` held) - ROM build commit

## Memory test failure example display

Shows an example of the memory test failure display, showing the
numbers `0` to `6` inclusive, so you can get an idea of what to
expect, and gauge how readable it'll be.

Should look like this Mode 7:
[./docs/mode_7_failure.png](./docs/mode_7_failure.png)

Should look like this otherwise:
[./docs/mode_4_failure.png](./docs/mode_4_failure.png)

As with the real failure display, you'll have to press BREAK to get
back to the initial state.

## Ceefax engineering test page

Selects mode 7 and shows the Ceefax engineering test page.

There's a PNG here to show you what to expect:
[./docs/engtest.png](./docs/engtest.png).

## Colour test screen

Selects mode 2 or "mode 8" (80x256, 16 colours) and displays a colour
test card. The screen is divided into 8 rows, showing the standard 8
BBC colours in the standard order: from top to bottom, black, red,
green, yellow, blue, magenta, cyan and white.

In both cases it should like this:
[./docs/colour_test_screen.png](./docs/colour_test_screen.png)

## Memory test

Lights both LEDs and constantly fills memory with a series of
patterns, checking the values didn't change when read back. You should
see a bunch of patterns on screen as it runs. (If running in mode 0 or
2 on a B+/B+128, a flickering region on the display is normal.)

The test runs indefinitely, and if there's an error it will switch the
LEDs off and display a report. The report uses mode 7 if testing in
mode 7, or mode 4 if testing in another mode.

The error report consists of three rows of large text.

The first row, 1 character, indicates the error type. If `!`,
something unexpected happened (see section above). Otherwise, it will
be a hex digit, indicating 

Row 2 is a mask indicating the faulty bits.

Row 3 represents the problem address, which isn't always relevant, but
can sometimes prove useful. (Use the tables below to figure out which
memory region the address corresponds to.)

### BBC B memory test failure

The error type will be `0`.

The 3rd row shows the problem address in main RAM.

### BBC B+ memory test failure

The error type will be `0`.

Problem addresses shown on a B+ are 4 digits, and relate to the CPU
addresses as follows:

| Addresses | Region             |
|-----------|--------------------|
| 0000-7fff | 32 KB main RAM     |
| 8000-afff | 12 KB extra B+ RAM |
| b000-ffff | 20 KB shadow RAM   |

### Master error report

For Master, the error type and addresses are both relevant:

| Error | Addresses  | Region                                |
|-------|------------|---------------------------------------|
| 0     | 0000-07fff | 32 KB main RAM                        |
| 0     | 8000-08fff | 4 KB ANDY                             |
| 0     | 9000-0afff | 8 KB HAZEL                            |
| 0     | b000-0ffff | 20 KB shadow RAM                      |
| 4     | 8000-4bfff | 16 KB sideways RAM bank 4 (if tested) |
| 5     | 8000-5bfff | 16 KB sideways RAM bank 5 (if tested) |
| 6     | 8000-6bfff | 16 KB sideways RAM bank 6 (if tested) |
| 7     | 8000-7bfff | 16 KB sideways RAM bank 7 (if tested) |

## Main memory test with options

As main memory test, but you get to choose some options.

Watch the caps lock and shift lock LEDs to see which option you're
selecting at each point, as follows:

### Memory refresh

Caps lock LED off, shift lock LED on.

Tap `Y` to pause briefly (~1/6th sec) after each test, giving any
problems caused by faulty memory refresh a chance to reveal
themselves. This is the mode used by the ordinary memory test.

Tap `L` to pause for longer (~1 sec) after each test, giving refresh
problems even more chance to show themselves.

Tap `N` to test continuously. The continuous memory accesses should
serve to keep the memory refreshed, masking any problems.

### Memory region (B/Master only)

Caps lock LED on, shift lock LED off.

Tap a key to select the memory region to test. The memory is divided
up into regions corresponding to a group of ICs that you might want to
test separately.

On BBC B, the following regions can be tested:

- `A` - all of memory: &0000-&7FFF inclusive. This is the region
  tested by the ordinary memory test
- `L` - lower RAM: &0000-&3FFF inclusive
- `U` - upper RAM: &4000-&7FFF inclusive

For a BBC B+, there are no regions, as one set of ICs covers all of
memory. All 64 KB of main memory is always tested.

On Master 128 or Master Compact, the following regions can be tested:

- `A` - all 128 KB of memory. This is the region tested by the
  ordinary memory test
- `M` - 64 KB of main memory only
- `S` - 64 KB of sideways RAM only
- `4` - 32 KB of sideways RAM only, banks 4 and 5
- `6` - 32 KB of sideways RAM only, banks 6 and 7

(Regions `4` and `6` are relevant for Master 128 only. You will need
to use these if you have the PCB links set to use the onboard ROM
sockets rather than sideways RAM.)

### Ignore mask

Caps lock LED off, shift lock LED off.

Allows you to specify which bits in memory are actually tested. Enter
an ignore mask: 2 hex digits, 1 bit set for each bit to be ignored
(probably because you suspect it's broken), more significant digit
first. The caps lock LED will light up once the first digit is
entered, and once the second is entered the memory test will start
straight away.

Each set bit in the mask indicates that bit of memory should be
ignored. The ordinary memory test uses a mask of `00`, so all bits are
tested.

You can use the mask printed by a previous test. If a memory test
fails, any ignored bits are treated as failing too, producing a
combined mask that can be used for another tests that ignores the
newly-discovered failing bit(s).

## Visual tests

Writes a configurable value - initially zero - to displayable RAM, so
you can see the effect on screen.

Tap F to refill memory with the existing value.

Tap 0, 1, 2, 3, 4, 5, 6 or 7 to toggle that bit in the fill value.

Tap 8 to fill memory with $00.

Tap 9 to fill memory with $ff.

On B+/Master, tap M to display main memory (the default) and S to
display shadow memory.

If not in mode 7, tap SPACE to adjust the screen address. (The start
address in mode 7 is fixed.) The address is indicated by the caps
lock/shift lock LEDs:

| Caps | Shift | Base  |
|------|-------|-------|
| off  | off   | $0000 |
| off  | on    | $2000 |
| on   | off   | $4000 |
| on   | on    | $6000 |
  
If the screen wraps round (e.g., displaying Mode 0 or 2 starting at
$4000), the flashing cursor indicates where the wraparound back to
$3000 occurred. The wraparound size is always 20 KB.

## ROM build date

Same as the example memory test error display, but displays the ROM
build date in rows 2 and 3, a 6-digit hex string that represents the
date of the code that this ROM was built from - as per the .zip file
name.

Row 2 shows the year, and row 3 shows the month then the day - all 2
digits.

Row 1 will be `#`.

## ROM build version

Same as the example memory test error display, but displays the ROM
build version in rows 2 and 3, a 6-digit hex string that represents
the specific git commit that this ROM was built from - as per the .zip
file name.

Row 1 will be `#`.

## Embedded ROM build info

The full ROM build info can be seen towards the very end of the ROM
(e.g., using a hex dump tool) as a string, ending 6 bytes before the
end of the ROM.

The build date, time and git commit are included, all as per the .zip
file name.

# Other testing tools

OS ROM replacements for use with completely dead BBC:

- UKWEBB.NET DIAG ROM: https://stardot.org.uk/forums/viewtopic.php?t=34026 

- Troubleshooting ROM: https://stardot.org.uk/forums/viewtopic.php?p=139467#p139467

- Diagnostic test ROM for BBC hardware: https://www.stardot.org.uk/forums/viewtopic.php?p=323010

Tools for use with BBC that at least boots to BASIC:

- MartinB's Memory Test Tool: https://stardot.org.uk/forums/viewtopic.php?t=14809

- BBC Micro memory tester (by me): https://github.com/tom-seddon/beeb_memory_tester/

# Build

The source is supplied and you can build it yourself on Windows,
macOS, Linux, and hopefully any other Unix type of system.

## Prerequisites

* Python 3.x

On Unix:

* [`64tass`](http://tass64.sourceforge.net/) (I use r3120)
* GNU Make

(Prebuilt Windows EXEs for 64tass and make are included in the repo.)

## git clone

This repo has submodules. Clone it with `--recursive`:

    git clone --recursive https://github.com/tom-seddon/beeb_test_os
	
Alternatively, if you already cloned it non-recursively, you can do
the following from inside the working copy:

    git submodule init
	git submodule update

(The code won't build without fiddling around if you download one of
the archive files from GitHub - a GitHub limitation. It's easiest to
clone it as above.)

## Build steps

Type `make` from the root of the working copy.

The build process is supposed to be silent when there are no errors.

The output is multiple ROM images, as described above, in folders
inside `build`: `build/16` (16 KB ROMs), `build/32` (32 KB ROMs), and
so on.

One additional note: the ROM build date and build version (as seen by
pressing `X` or `f1`) will be fixed values.

# Licence

GPL v3. See [./gpl-3.0.txt](./gpl-3.0.txt).
