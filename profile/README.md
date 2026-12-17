# JB-QMK

<a href="https://qmk.fm/"> <img src="https://qmk.fm/badge-small-light.svg" alt="Powered by QMK" width="160"></a>

# Project "Myszałek"

**Making keyboards work the way I want them to.**

A collection of QMK Community Modules, keyboard firmware, keymaps and ideas developed through everyday use of
programmable mechanical keyboards.

Some features are available as standalone modules, ready to integrate into your own QMK setup. Others are part of my
personal userspace but may inspire your own customizations.

## Repositories

### Standalone Community Modules

Each module can be used independently of my keyboards and keymaps.

| Module            | What it does                                                                                     | Repository                                  |
|-------------------|--------------------------------------------------------------------------------------------------|---------------------------------------------|
| Autocorrect       | Multilingual autocorrection with international characters and dictionaries of up to 256 KiB.     | https://github.com/jb-qmk/autocorrect       |
| Chat Mode         | Write multiline messages and AI prompts without accidentally submitting them.                    | https://github.com/jb-qmk/chat_mode         |
| Help              | Turn your keyboard into its own reference manual and diagnostic tool.                            | https://github.com/jb-qmk/help              |
| LED State Machine | Virtual LEDs: share physical status LEDs between independent firmware features.                  | https://github.com/jb-qmk/led_state_machine |
| RGB State Machine | Share RGB Matrix LEDs between independent firmware features, each with its own colour animation. | https://github.com/jb-qmk/rgb_state_machine |
| Secrets           | Store passwords directly in your keyboard, with optional password-protected playback.            | https://github.com/jb-qmk/secrets           |
| PL Tilde          | Type a literal tilde on Windows keyboard layouts where it acts as a dead key.                    | https://github.com/jb-qmk/pl_tilde          |

### Keyboard firmware and userspace

| Repository                    | Contents                                                                                                                     |
|-------------------------------|------------------------------------------------------------------------------------------------------------------------------|
| https://github.com/jb-qmk/qmk | External Userspace, Keychron hardware support, Bluetooth drivers, keymaps, module integration and additional customizations. |

## Features and ideas

### International autocorrection

Your dictionary. Your keyboard. Every computer.

Why should autocorrection be limited to English? Correct typing mistakes involving international letters such as
`ąćęłńóśżź`, `äöü` or `áéíóúñ`, including mistakes in which the wrong diacritic was entered. Combine multiple languages
and personal corrections in a single dictionary that travels with your keyboard, without installing or synchronizing
software on every computer.

The module extends the dictionary capacity beyond the 64 KiB limit of built-in QMK Autocorrect, supporting up to 256 KiB
on suitable hardware. My everyday keyboard currently carries 11,893 correction rules in a 160 KiB dictionary, including
Polish, English and my own recurring typing mistakes.

Available as a standalone Community Module.

### Chat Mode

**Write first. Send when you're ready.**

Switching between IDEs, text editors, messengers and AI assistants can confuse muscle memory. Enter means a new line in
one application and sends the entire message in another.

Chat Mode lets you write multiline messages using Enter for newlines, leaving submission as a deliberate action.

Available as a standalone Community Module.

### Self-documenting keyboard

A programmable keyboard can accumulate dozens of shortcuts over time. Remembering the rarely used ones is another
matter.

Instead of maintaining a separate cheat sheet, open a text editor and ask the keyboard itself.

Two reports are available:

- Custom keyboard shortcuts.
- Current firmware state, including layers, RGB settings, Bluetooth connection, battery level and firmware version.

Available as the standalone Help Community Module.

### Virtual LEDs

**More virtual LEDs. Same physical hardware.**

Most keyboards have only a few physical status LEDs. What if you want to add visual feedback for macro recording, layer
locking, password entry or other custom features?

Each firmware feature can have its own virtual LED, with its own state and animations. Multiple virtual LEDs can share
the same physical LED without interfering with each other's state.

Once the hardware is integrated, adding a new visual indication does not require changing the existing ones.

Available as the standalone LED State Machine Community Module.

### Shared RGB key lighting

**Independent indications. Shared RGB LEDs.**

The same Enter key can indicate Chat Mode in green, act as a red mouse button on another layer, blink during macro
recording and briefly flash on a keypress.

Each feature manages its own state and colour animation without having to coordinate with the others, save previous
colours or restore them.

An indication can cover a single key or an entire functional group, selected by keycodes rather than hardware-specific
LED indices. Wherever no indication is active, the normal RGB Matrix animation remains visible.

Available as the standalone RGB State Machine Community Module.

### Password storage

I know my frequently used passwords by heart. Typing them over and over again is the tedious part, especially when they
contain a mixture of uppercase and lowercase letters, digits and special characters.

Why not let the keyboard type them for me?

The Secrets module stores passwords in the keyboard's EEPROM. They can be updated over USB without recompiling or
flashing the firmware and entered with a dedicated key.

The passwords travel with the keyboard, regardless of which computer it is connected to. An optional password guard
protects playback.

The stored passwords are not encrypted. See the module's documentation for its security model and limitations.

Available as the standalone Secrets Community Module.

### Tilde without the dead key

If you are not using Windows, or typing `~` is not a problem with your keyboard layout, you probably do not need this
module.

Some Windows keyboard layouts, including Polish (Programmers) and US-International, treat the tilde as a dead key.
Typing a literal tilde requires an additional press of the space bar.

This is particularly annoying when switching between native Linux, Windows, WSL and remote shells over SSH. Muscle
memory should not depend on the operating system when typing `~/` or `~/.bashrc`.

PL Tilde automatically sends the additional space when needed. The correction is optional, stored in EEPROM and active
only when QMK detects Windows.

Developed and tested with the Polish (Programmers) layout, but potentially useful with other layouts that exhibit the
same behaviour.

Available as the standalone PL Tilde Community Module.

### RightAlt as a functional layer

The Polish Programmer's Layout uses RightAlt to enter just nine additional letters: `ąćęłńóśżź`.

What about all the other keys combined with RightAlt? Most of them are unused.

Instead of treating RightAlt as a conventional modifier, I use it to activate a QMK layer. The nine Polish letters
retain their normal behavior, while the remaining keys become available for additional keyboard functions.

This effectively gives me an extra functional layer without sacrificing another key to activate it. Mouse controls are
one practical use of this otherwise unused space.

The trade-off is that the implementation is specifically designed for the Polish Programmer's Layout on the host. It is
not intended to support arbitrary operating system keyboard layouts. For my setup, that is perfectly acceptable.

Part of the personal keymap.

### Trackball integration

**The trackball moves the pointer. The keyboard clicks.**

I use
a [Keychron Nape Pro Wireless Trackball Mouse](https://www.keychron.com/collections/trackball-series-mice/products/keychron-nape-pro-wireless-trackball-mouse),
positioned directly below the keyboard, near the spacebar.

With the trackball in this position, my fingers are already close to RightAlt and the surrounding keys. This makes
RightAlt a natural choice for activating mouse controls on the keyboard.

The RightAlt layer described above provides:

- Left, right and middle mouse buttons.
- A lockable mouse layer.
- Left-button drag lock for selecting text and moving objects without holding a button.
- Fine pointer adjustments using the arrow keys.

Virtual LEDs provide visual feedback for the mouse layer lock and drag lock, using different blinking patterns.

The trackball and keyboard remain independent devices. No special communication between them is required.

Part of the personal keymap.

### Caps Word instead of Caps Lock

I never use traditional Caps Lock. It mostly gets in my way. QMK's Caps Word is much closer to what I actually need when
typing uppercase words, acronyms and identifiers.

The Caps Lock key activates Caps Word instead.

I extended its behavior to track the number of characters entered in the current word. Backspace and Left Arrow can move
back through the word without immediately terminating Caps Word. Moving back to the beginning of the word deactivates
it.

This is particularly useful when correcting a partially typed uppercase identifier.

There is one known limitation: host-side key auto-repeat can cause the firmware's character count to become inaccurate.

A small compatibility fix also makes Caps Word work with Polish letters generated by my custom RightAlt layer.

Part of the personal userspace.

### Dynamic macros with visual feedback

Dynamic macros are particularly useful for repetitive editing tasks. But without feedback, it is easy to forget whether
the keyboard is still recording.

A status LED indicates the beginning of recording, individual recorded keystrokes and the end of recording.

Pressing a macro playback key while recording stops the recording and plays the requested macro.

Secret playback and erase keys are excluded from macro recording.

Implemented in the userspace-specific `macro_feedback` module.

### Personal typing adaptations

**Adapt the keyboard to the way I type.**

After decades of using keyboards, I still make recurring mistakes involving the timing and order of keystrokes.

Programmable keyboards allow me to address these particular typing habits directly in firmware.

#### Dropshift with acronym exceptions

Dropshift corrects mistakes such as `HEllo` or `COmputer` caused by releasing Shift too late.

However, intentional uppercase sequences such as `PR` or `TCP` should remain intact. My customization introduces a
personal list of exceptions and extends the correction to international letters entered using AltGr.

These adaptations are specific to my typing habits and remain part of my personal userspace.

### Automatic keyboard state reset

A keyboard with multiple layers, modes and temporary states can sometimes end up in a state you no longer remember.

After a period of inactivity or after waking up, the keyboard returns to a known state, clearing transient layers,
modifiers and modes.

The intention is simple: when returning to the keyboard, start typing without having to remember what was active before
leaving.

Part of the personal userspace.

### Password entry feedback

The Secrets password guard uses a shared status LED to provide feedback during password entry, cancellation and locking.

An example of integrating two independent Community Modules: Secrets and LED State Machine.

### Deliberate omissions

The goal is not to reproduce every feature of the original Keychron firmware. I deliberately left out a few features
that I do not use:

- **VIA and Keychron Launcher** - I prefer maintaining my keymaps directly in QMK source code, and I do not use Chrome
  or Chromium.
- **Sleep and Bluetooth power management** - I use Bluetooth only occasionally and do not need the associated power
  management features.
- **Apple-specific layers** - I do not use Apple devices and have no plans to support them in my personal keymap.

Removing the Apple-specific layers also freed up the original Windows/Mac hardware switch, which is now used exclusively
to turn RGB lighting on and off.

## Keychron keyboards on upstream QMK

**Keep the keyboard. Move to current QMK.**

This project started with a simple goal: run my Keychron keyboards on current upstream QMK without losing their existing
hardware functionality.

Keychron maintains its own QMK fork, based on an old version of QMK (more than a year). Its hardware support and
Bluetooth implementation are valuable, but I wanted to use current QMK features and architecture without maintaining
another fork or manually merging upstream changes.

The hardware-specific code and Bluetooth module protocols were adapted to current upstream QMK, using its Bluetooth
driver API, connection subsystem, External Userspace and Community Modules.

The result is custom firmware for two keyboards:

| Keyboard                          | Bluetooth module |
|-----------------------------------|------------------|
| Keychron K1 Pro - RGB, ANSI       | CKBT51           |
| Keychron K1 Version 6 - RGB, ANSI | LKBT51           |

Both keyboards share the same TKL keymap.

Working hardware features include:

- Keyboard matrix and normal keyboard operation.
- RGB matrix and lighting controls.
- Bluetooth pairing and connection to three hosts.
- USB and Bluetooth transport selection.
- Battery level reporting.
- Physical status LEDs.

### Staying up to date

The upstream QMK checkout remains unmodified. All hardware adaptations, keymaps, personal customizations and Community
Modules live outside it.

Updating the QMK core is a regular upstream update:

```bash
git pull
qmk git-submodule
```

There is no custom QMK core fork to maintain or merge.

The same setup also provides a place to experiment with new keyboard features. Some of these have grown into standalone
Community Modules, while others remain part of my personal userspace.

See the firmware repository for hardware support, setup instructions and implementation details:

https://github.com/jb-qmk/qmk

## Development approach

- Build against upstream QMK.
- Keep the upstream QMK checkout unmodified.
- Separate hardware support from personal keyboard behavior.
- Extract reusable functionality into standalone Community Modules.
- Keep keyboard-specific and personal features where they belong.
- Document features, configuration and limitations.

The standalone modules are also integrated into my personal keyboard firmware through Git submodules.

## About QMK

These projects are built on [QMK Firmware](https://qmk.fm/).

Upstream QMK: https://github.com/qmk/qmk_firmware

This is an independent project and is not affiliated with or endorsed by QMK.
