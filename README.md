# Oabi Remote

[อ่านภาษาไทย](README.th.md)

## Download

- Author: Oabi Siriwat
- NVDA compatibility: 64-bit NVDA 2026.1 and later (last tested with 2026.3)
- Download: https://github.com/oabi-siriwat/OabiRemote/releases/latest/download/OabiRemote.nvda-addon
- Install it on both computers.

Use Oabi Remote to control another computer running NVDA through oabi.net. Both computers need the add-on for two-way voice and file transfer. Oabi Remote needs the 64-bit NVDA 2026.1 or later.

## Connect and control

In the NVDA menu, open Tools, then Oabi Remote, then Connect. On one computer choose **Control another computer**. On the other choose **Allow this computer to be controlled**. Enter the same key on both computers and choose OK.

When you choose OK, the dialog stays open for a moment while the key is checked. Each key can be used by only one pair of computers at a time: if another pair is already using it, you hear "This key is already in use. Choose another key." and the focus goes back to Key.

**Connection type** (Alt+T in the Connect dialog) chooses what else the connection may do. Control and the clipboard always work:

- **Normal connection**: control only, no microphone and no file transfer (selected first).
- **Connection with Both microphone and file transfer**.
- **Connection with Microphone only**: microphone, no file transfer.
- **Connection with File transfer only**: file transfer, no microphone.
- **Connection with old Remote**: control only, to connect with a computer that still uses NVDA's own Remote Access or the NVDA Remote add-on. For this choice the key is sent to the server as it is, like the old Remote does.

In the Connect dialog, Alt+NVDA+Page Down closes it like Cancel.

If the two computers choose differently, only what both allow is available, and both hear which kind of connection it is.

Automatic connection (in Options) is always **control only** (choose Normal connection or Connection with old Remote): no microphone and no file transfer, so a computer left connected all day does not stream its microphone or use the server. Connect from the menu when you need the microphone or files. If the network is not ready or the key is still in use, it says so once and keeps trying until it connects. Alt+NVDA+Page Down stops it.

Press Alt+NVDA+Tab on the controller to switch between the two computers. To use Oabi Remote on the Windows secure desktop, copy NVDA's saved settings to the secure screens using the General settings panel on the controlled computer. If NVDA lists add-ons to copy, select Oabi Remote. Sending Control+Alt+Delete requires installed NVDA on that computer.

## Keyboard shortcuts

- **Alt+NVDA+Home** mutes or unmutes speech from the other computer.
- **Alt+NVDA+End** sends your clipboard text to the other computer.
- **Alt+NVDA+Page Up** or **Alt+NVDA+R** opens Connect.
- **Alt+NVDA+Page Down** disconnects.
- **Alt+NVDA+F** opens Send file.
- **Alt+NVDA+Delete** sends Control+Alt+Delete.
- **Alt+NVDA+M** mutes or unmutes your microphone.
- **Alt+NVDA+U** mutes or unmutes the other computer's microphone here.
- **Alt+NVDA+Tab** switches between local and remote control on the controller.

## Voice and files

The microphone is off when you connect; press Alt+NVDA+M to turn it on. It sends sound only while someone speaks (with a moment before and after, so words are not cut); silence and steady background noise such as a fan are not sent, to save the server's bandwidth. If no microphone is found, you hear "No microphone found"; plug one in, wait a few seconds and press Alt+NVDA+M again. The microphone shortcut plays a high beep when unmuting and a low beep when muting. On the controlled computer this beep and message are heard only there, not on the controlling computer.

Open **Options** in the Oabi Remote menu (or Oabi Remote in NVDA's Settings) to change these settings:

- **Report connection types when connecting** (on by default): says your own connection type, for example "Connected with Normal connection", and the other computer's type when it joins, for example "Target connected with Normal connection, match", or "not match" when the two types differ.
- **Allow the controlling computer to hear the microphone turning on and off** (off by default): set on the controlled computer.
- **Turn on the microphone when connected** (off by default). If you turn the microphone off yourself, it stays off when the connection drops and comes back. The controlling computer cannot turn this option on.
- **Control this computer again when the connection drops** (off by default): when it is off and the connection drops while you control the other computer, you stay in control mode; keys go nowhere until the other computer is back, then you control it again straight away. Alt+NVDA+Tab still brings you back to your own computer at any time.
- The disconnect confirmation, and connecting automatically at startup.

Either computer can send one file at a time, up to 700 MB (one CD). The other computer is asked first; nothing is uploaded unless it accepts. After Yes, the file is sent and received at the same time, and the server deletes it as soon as the last byte has been received. Oabi Remote checks the downloaded file and saves it in Downloads. If the name already exists, it adds a number to the new file name.

Files and microphone audio are encrypted end to end (AES-256-GCM) with a key made from the connection key. The oabi.net server only passes on or briefly stores data it cannot read, and it never learns the file name. The key itself never leaves the two computers: the servers only get a one-way "room name" made from it. A file is deleted from the server as soon as it is received or declined, or after one hour if nobody fetches it. Use a long key that is hard to guess.

Only files and microphone audio are encrypted that way. Keys you press, NVDA's speech and braille, and the clipboard are encrypted on the way to and from oabi.net, like a secure web page, but the server passes them on in a form it could read. NVDA's own Remote Access works the same way. The server does not need to read them, but do not type or send a password through the connection unless you trust the server.

In the transfer window, press **Space** to hear progress. NVDA reports the progress bar as set in its own progress bar output option (beeps, speech or both), and the status is also read every 10 seconds. Press **Escape** to ask to stop the transfer. A result is announced when the window closes.

## Updates

Each time NVDA starts, Oabi Remote quietly asks GitHub whether a newer version exists. If there is one, a window shows what is new in that version, with the buttons Update and Not now; choose Update and NVDA shows its usual install question. You can also check at any time with **Check for update** in Options. Only GitHub is asked; nothing about you is sent.

## License

Oabi Remote incorporates code adapted from NVDA 2025.1 Remote Access by NV Access and contributors. See COPYING for the GNU General Public License version 2.
