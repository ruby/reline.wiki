# Documents for Terminal Implementations

This is a screen capture for README.md.

[[images/irb_improved_by_reline.gif|irb_improved_by_reline.gif]]

## Key Sequences

- [Input Sequences - Console Virtual Terminal Sequences - Windows Console](https://docs.microsoft.com/en-us/windows/console/console-virtual-terminal-sequences#input-sequences)
- [VT / Console / Xterm escape sequence | Andreas' Blog](http://blog.bachi.net/?p=2082)

## DEC VT Series Official Manuals

- [VT100.net: Documents](https://www.vt100.net/docs/)

## Escape Sequence List

- [Code Fingers – VT100.net](https://vt100.net/emu/fingers/) **_difference fingers_ are the greatest content!**
- [Supported Control Functions - Tera Term](https://ttssh2.osdn.jp/manual/4/en/about/ctrlseq.html)
- [all-escapes.txt](http://bjh21.me.uk/all-escapes/all-escapes.txt)
- [Standard ECMA-48](http://www.ecma-international.org/publications/standards/Ecma-048.htm)

## Windows Console API

- [Console Functions - Windows Console](https://docs.microsoft.com/en-us/windows/console/console-functions)
- [About Consoles - Windows Console | Microsoft Docs](https://docs.microsoft.com/en-us/windows/console/about-character-mode-applications)
- [Consoles – Windows Desktop - Windows Console | Microsoft Docs](https://docs.microsoft.com/en-us/windows/console/consoles)
- [Console Reference - Windows Console | Microsoft Docs](https://docs.microsoft.com/en-us/windows/console/console-reference)

### key input info

- [Virtual-Key Codes (Winuser.h) - Win32 apps | Microsoft Docs](https://docs.microsoft.com/en-us/windows/win32/inputdev/virtual-key-codes)
- [The state of the control keys (KEY_EVENT_RECORD structure - Windows Console | Microsoft Docs)](https://docs.microsoft.com/en-us/windows/console/key-event-record-str)

### misc

- [Windows Terminal Advanced Profile Settings | Microsoft Docs](https://docs.microsoft.com/en-us/windows/terminal/customize-settings/profile-advanced)
- [Why Ctrl+Alt shouldn't be used as a shortcut modifier - The Old New Thing](https://devblogs.microsoft.com/oldnewthing/20040329-00/?p=40003)

## Virtual Keyboard

With non-ASCII input.

### X Window System

```
$ setxkbmap de
$ onboard
```

### Windows

- [Use the On-Screen Keyboard (OSK) to type - Windows help](https://support.microsoft.com/en-us/help/10762/windows-use-on-screen-keyboard)
- [On-Screen Keyboard language - Microsoft Community](https://answers.microsoft.com/en-us/windows/forum/windows_10-desktop/on-screen-keyboard-language/3882b6ea-7c2f-4878-b08d-0225d077115e)

### macOS

- [Use the Accessibility Keyboard on Mac - Apple Support](https://support.apple.com/guide/mac-help/use-the-accessibility-keyboard-mchlc74c1c9f/mac)
- [Use the Keyboard Viewer on Mac - Apple Support](https://support.apple.com/guide/mac-help/use-the-keyboard-viewer-on-mac-mchlp1015/10.15/mac/10.15)

## GNU Readline or Editline

### inputrc

- [Readline Init File (Bash Reference Manual)](https://www.gnu.org/software/bash/manual/html_node/Readline-Init-File.html) inputrc
- [Bindable Readline Commands (Bash Reference Manual)](https://www.gnu.org/software/bash/manual/html_node/Bindable-Readline-Commands.html) all macros

### editrc

- [editline(7) - FreeBSD Manual Pages](https://www.freebsd.org/cgi/man.cgi?query=editline&sektion=7)