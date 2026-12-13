## Sublime Self Patcher

A Sublime Text plugin which can patch Sublime Text and Sublime Merge.

> [!IMPORTANT]
> Sublime Text 4205 or newer is required, because this plugin runs on the
> Python 3.14 plugin host.

## Supported Environments

| Sign | Meaning                                                                 |
| ---- | ----------------------------------------------------------------------- |
| ✅   | Supported. Patch patterns seem to be stable.                            |
| ⚠️   | Unstable patch patterns. You may have to update this plugin frequently. |
| ❓   | Untested.                                                               |
| ☠️   | Sorry but I don't use it.                                               |

|                   | Linux x64 | Linux arm64 | Windows x64 | macOS (Universal) |
| ----------------- | --------- | ----------- | ----------- | ----------------- |
| **Sublime Text**  | ✅        | ✅❓        | ✅          | ✅❓              |
| **Sublime Merge** | ✅        | ✅❓        | ✅          | ✅❓              |

The macOS build is a universal binary, so it runs natively on both Intel and Apple Silicon.

Only the platforms in the table are shipped as prebuilt modules. On any other
platform, the plugin logs `[SelfPatcher][INFO] The current platform-arch is unsupported: ...`
to the console and stays inactive.

## Download

Download the latest version:

https://github.com/n6333373/sublime-self-patcher/archive/refs/heads/main.zip

## Installation

First, find out the `Packages` directory.

- If you are using a portable version of Sublime Text, it is `Data/Packages`.
- If you are using an installed version of Sublime Text,
  - On Windows, it is `%APPDATA%\Sublime Text\Packages`.
  - On Linux, it is `$HOME/.config/sublime_text/Packages`.
  - On macOS, it is `$HOME/Library/Application Support/Sublime Text/Packages`.

The downloaded archive extracts to a `sublime-self-patcher-main` directory.
Copy the `SelfPatcher` directory inside it into the `Packages` directory so that
the directory structure looks like the following:

```text
Packages/
└── SelfPatcher/
    ├── boot.py
    ├── SelfPatcher.sublime-settings
    └── ...
```

And then restart Sublime Text if it's running.

## Usage

### Plugin Settings

You can change the settings of this plugin from the menu:
`Preferences` ⇒ `Package Settings` ⇒ `SelfPatcher` ⇒ `Settings`

```jsonc
{
    // custom license information
    "license_name": "", // leave it empty to use the system user name
    "license_seats": 1,
}
```

### Patch Self (The Current Sublime Text)

- If you are using an unregistered dev build, this plugin should show a popup for patching when starting.
- If you are using a stable build, you can patch from the menu: `Help` ⇒ `Patch This Application`.
- `Patch This Application` is also bound to `Ctrl+Alt+Shift+F12`.

### Patch External Sublime Text/Merge

If your application is installed in a place which requires admin/root permission to write,
you can use this plugin to create a patched executable in a temporary directory.

Click the menu: `Help` ⇒ `Patch External Sublime Text/Merge` and then select the
executable of Sublime Text/Merge.

### macOS: Re-sign the App After Patching

> [!IMPORTANT]
> On macOS, the patched application must be re-signed before it can be launched.

macOS verifies an application's code signature before launching it, and patching the
executable invalidates the original signature. On Apple Silicon, a binary with a broken
signature refuses to launch at all, and the same can happen on Intel once the signature
no longer matches.

For this reason, the plugin does not replace the application automatically on macOS.
Instead, it opens the temporary directory containing the patched executable and a
`readme.txt`. Copy the executable into the application bundle yourself
(`Sublime Text.app/Contents/MacOS/sublime_text`, or
`Sublime Merge.app/Contents/MacOS/sublime_merge` for Sublime Merge), then re-sign the
whole bundle:

```bash
sudo codesign --force --deep --sign - "/Applications/Sublime Text.app"
```

Use `"/Applications/Sublime Merge.app"` when patching Sublime Merge. The ad-hoc signature
(`-`) needs no Apple Developer certificate and works on both Intel and Apple Silicon.
Make sure the application is fully quit before re-signing.

If Gatekeeper still reports the app as damaged or unverifiable, clear the quarantine flag
and try again:

```bash
sudo xattr -cr "/Applications/Sublime Text.app"
```

## Q&A

### How to Disable Sublime Text/Merge Auto Update?

This plugin usually just continues to work for future versions of Sublime Text/Merge.
But if you want to disable the application auto update, you can set the following settings
in `Preferences` ⇒ `Settings`:

```jsonc
{
    "update_check": false, // this works only if you have registered
}
```

### The Plugin Does Nothing

Open the console (`View` ⇒ `Show Console`) and check whether it contains
`[SelfPatcher][INFO] The current platform-arch is unsupported: ...`. If it does, your
platform or architecture is not one of the prebuilt targets listed above. Otherwise,
make sure you copied the `SelfPatcher` directory itself into `Packages`.

### Patching Fails After an Application Update

Patch patterns can change between application versions. Download the latest version of
this plugin and try again. The tables above indicate how stable the patterns have been
for each platform.

### This Plugin is Suspicious

I don't think I do anything malicious, but you don't have to trust me. You can

- Do patching in a virtual machine and take the patched executable out.
- Do it by yourself. See https://gist.github.com/maboloshi/feaa63c35f4c2baab24c9aaf9b3f4e47
