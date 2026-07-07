# Whispr — Downloads

**Local voice dictation with AI cleanup for Windows.** Tap **F9**, speak, and your
words are transcribed on your own machine and pasted wherever your cursor is —
optionally cleaned up (punctuation, filler removal) by Claude.

*(This repo holds the downloads only. The source is private.)*

## Download & install

1. Open the **[latest release](https://github.com/nickgolden23-homie/Whispr-releases/releases/latest)** and,
   under **Assets**, download **`Whispr-Setup-*.zip`**.
   *(Ignore the "Source code (zip/tar.gz)" links — GitHub adds those automatically; they are not the app.)*
2. Right-click the zip → **Properties → Unblock** → OK, then extract it.
3. Run **`Install.bat`**.
4. Windows may warn about an unrecognized app (Whispr isn't code-signed) — click **More info → Run anyway**.
5. On first launch you can paste an Anthropic API key for AI cleanup, or **Skip** — dictation still works, it just pastes your exact words.

## Using it

- Tap **F9** to start, tap again to stop. Text pastes where your cursor is.
- A waveform pill shows while recording (handy with speakers off).
- Right-click the tray icon for **Settings** (hotkey, model, sounds, audio ducking) and **Quit**.

## Updating

Whispr checks for new versions and notifies you in the tray. To update: download the
new zip and run **`Install.bat`** again — it updates in place and **keeps your model,
key, and settings** (they live in `%LOCALAPPDATA%\Whispr`, separate from the app).

## Notes

- **NVIDIA GPU?** Whispr downloads GPU support automatically on first run for faster transcription. No GPU needed — it runs on CPU.
- **No API key?** Dictation works without one; you only miss the AI cleanup step.
