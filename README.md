# fttsx

A single-file CLI text-to-speech wrapper around Festival (`text2wave`) that reads from files, strings, the clipboard, or `stdin` with natural clause, sentence, and paragraph pacing. Supports low-latency streaming via `aplay` by default and seekable/pausable MP3 playback via `lame` and `mpv` with `-m`.

### Prerequisites

- **festival** (`text2wave`): Core speech synthesis engine
- **python3**: Runs the `fttsx` CLI script
- **aplay** (`alsa-utils`): Default streaming playback engine
- **lame** and **mpv**: Required for `-m` MP3 encoding and interactive playback (`ffmpeg` is optional for cleaner MP3 concatenation)
- **xsel**: Required for clipboard input (`-c`)

To install core dependencies on Debian/Ubuntu:

```bash
sudo apt update && sudo apt install festival python3 alsa-utils lame mpv xsel
```

### Installation

Save the `fttsx` script, mark it executable, and place it in a directory on your `PATH`:

```bash
chmod +x fttsx
mv fttsx ~/.local/bin/fttsx
```

### Usage

```bash
fttsx -t "Hello world"                 # Speak a quoted text string (streams via aplay)
fttsx -f notes.txt                     # Speak a plaintext file (streams via aplay)
fttsx -c                               # Speak current clipboard text (streams via aplay)
echo "Hello from pipe" | fttsx         # Read from stdin when piped
fttsx -f notes.txt -m                  # Encode to MP3 and play interactively in mpv
fttsx -t "Slower speech" --stretch 0.6 # Adjust Festival Duration_Stretch (default: 0.7)
```

> [!TIP]
> **Reading PDFs or Rich Documents:** PDFs are not read natively by `-f`. You can extract text to `stdin` with a tool like `pdftotext` (`pdftotext doc.pdf - | fttsx`) or copy text to the clipboard and run `fttsx -c`.

### Pacing & Pauses

Instead of breaking blindly at a fixed character count, `fttsx` sanitizes text and splits along natural boundaries:

- **Clause breaks (`~90 ms`):** Light pause on commas, semicolons, colons, or dashes once chunks reach the soft threshold.
- **Sentence/chunk breaks (`~180 ms`):** Pause at sentence endings (`.`, `!`, `?`) while avoiding false splits on decimals like `3.14`.
- **Paragraph & divider breaks (`~420 ms`):** Longer pause across blank lines or horizontal rules (`---`, `===`, `***`).

### Streaming (`aplay`) vs. MP3 Mode (`-m` + `mpv`)

- **Default (`aplay`):** Synthesizes chunks, applies short WAV fade-in/fade-out edges to avoid clicks, plays silence pauses matching detected WAV sample rates, and streams chunks one by one with low startup latency.
- **MP3 mode (`-m`):** Encodes synthesized WAV chunks to mono MP3 via `lame`, merges them into a temporary MP3 file (`output.mp3`) using `ffmpeg` when available (falling back to concatenation), and plays through `mpv` with terminal controls (`Space` to pause, `Left`/`Right` to seek back/forward, `q` to quit). Temporary files are cleaned up automatically on exit or `Ctrl+C`.

### Options

| Option | Argument | Description |
| :--- | :---: | :--- |
| `-c` | None | Read text from the system clipboard (`xsel`) |
| `-f` | `FILE` | Read text from a plaintext file |
| `-t` | `TEXT` | Speak a quoted text string |
| `-m` | None | Encode to MP3 via `lame` and play in `mpv` (default: stream via `aplay`) |
| `--stretch` | `RATE` | Set Festival `Duration_Stretch` (default: `0.6`) |
| `--version` | None | Display version information and exit |
| `--help` | None | Display help message and exit |