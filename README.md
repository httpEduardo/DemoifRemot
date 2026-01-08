# Remote-IF & Transcript-IF Demos

![Python Version](https://img.shields.io/badge/python-3.9+-blue.svg)
![License](https://img.shields.io/badge/license-Public%20Domain-green.svg)
![Tornado](https://img.shields.io/badge/tornado-6.1-orange.svg)

> Interactive Fiction demos connecting server-side IF interpreters to client-side display libraries

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Prerequisites](#-prerequisites)
- [Quick Start](#-quick-start)
- [Remote-IF Demo](#-remote-if-demo)
  - [Installation](#installation)
  - [Basic Usage](#basic-usage)
  - [Debugger Support](#-debugger-support)
  - [Graphics Support](#-graphics-support)
- [Transcript-IF Demo](#-transcript-if-demo)
  - [Usage](#usage)
  - [Quixe Integration](#quixe-integration)
- [Known Limitations](#-known-limitations)
- [Technical Details](#-technical-details)
- [License](#-license)

---

## 🎯 Overview

This repository contains **two related but separate Interactive Fiction (IF) demos**:

1. **Remote-IF**: Demonstrates connecting a server-side IF interpreter (using RemGlk) to a client-side IF display library (GlkOte)
2. **Transcript-IF**: Demonstrates accepting transcript recording from a client-side IF display library (GlkOte)

Written by **Andrew Plotkin**. The scripts are in the **public domain**.

---

## ✨ Features

### Remote-IF
- 🌐 Web-based IF game interface using Tornado server
- 🔌 Multiple connection modes: AJAX and WebSocket
- 🎮 Support for Glulx games via RemGlk
- 🖼️ Graphics support for games with images
- 🐛 Experimental debugger support for Glulxe
- 📚 Includes GlkOte 2.3.2 and jQuery 1.12.4

### Transcript-IF
- 📝 Real-time transcript recording from GlkOte
- 👥 Multi-viewer support for watching games in real-time
- 🔄 Live game state updates
- 📊 Complete I/O update streaming

---

## 📦 Prerequisites

- **Python 3.9+** (tested with Python 3.9)
- **Tornado 6.1** web server
  - Install: `pip install tornado==6.1`
  - Website: [http://www.tornadoweb.org/](http://www.tornadoweb.org/)
- **(For Remote-IF)** An application compiled with RemGlk 0.3.0 or later
  - [RemGlk Documentation](http://eblong.com/zarf/glk/)
  - [RemGlk GitHub Repository](https://github.com/erkyrath/remglk)

### Included Libraries
- **jQuery 1.12.4** - [http://jquery.com/](http://jquery.com/) (MIT license)
- **GlkOte 2.3.2** - [http://eblong.com/zarf/glk/glkote.html](http://eblong.com/zarf/glk/glkote.html) (MIT license)

---

## 🚀 Quick Start

### Remote-IF (5 minutes)

```bash
# 1. Install dependencies
pip install tornado==6.1

# 2. Compile Glulxe with RemGlk (latest GitHub version)
git clone https://github.com/erkyrath/remglk.git
# Follow RemGlk compilation instructions

# 3. Download a sample game
wget http://ifarchive.org/if-archive/games/glulx/advent.ulx

# 4. Start the server
python3 remote-if.py --debug --command='glulxe advent.ulx'

# 5. Open your browser to http://localhost:4000/
# Click "log in", then "play the game"
```

### Transcript-IF (2 minutes)

```bash
# 1. Install dependencies
pip install tornado==6.1

# 2. Start the server
python3 transcript-if.py

# 3. Open http://localhost:4000/transcript-if.html in your browser
```

---

## 🎮 Remote-IF Demo

The Remote-IF script launches a Tornado web server that manages IF games as subprocesses. The web client connects to games via the GlkOte library (included).

### Installation

1. **Compile Glulxe with RemGlk**
   
   Use the latest GitHub version of RemGlk:
   ```bash
   git clone https://github.com/erkyrath/remglk.git
   cd remglk
   make
   ```
   
   Then compile Glulxe against RemGlk (follow instructions in the RemGlk repository).

2. **Install Python dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Download a game**
   
   For example, the Glulx version of Colossal Cave:
   ```bash
   wget http://ifarchive.org/if-archive/games/glulx/advent.ulx
   ```

### Basic Usage

Start the server with a game:

```bash
python3 remote-if.py --debug --command='glulxe advent.ulx'
```

Then visit [http://localhost:4000/](http://localhost:4000/) in your browser, press **"log in"**, then **"play the game"**.

#### Connection Modes

The connection between GlkOte and the server uses **AJAX requests** by default. You can switch to **WebSocket** requests:

```bash
python3 remote-if.py --debug --connect=ws --command='glulxe advent.ulx'
```

Both connection modes work; sample code is provided for both.

### 🐛 Debugger Support

To use the **Glulxe experimental debugger**:

1. **Compile Glulxe** with the `VM_DEBUGGER` option

2. **Launch with debugger flags**:
   ```bash
   python3 remote-if.py --debug --gidebug --command='glulxe -D advent.ulx'
   ```

   - `--gidebug`: Activates the HTML debugging console
   - `-D`: Activates the Glulxe back-end debugger feature

### 🖼️ Graphics Support

To run games with graphics (e.g., **Sensory Jam**):

1. **Download the game**:
   ```bash
   wget http://eblong.com/zarf/glulx/sensory.blb
   ```

2. **Download BlorbTool**:
   ```bash
   wget http://eblong.com/zarf/blorb/blorbtool.py
   ```

3. **Create a resource directory**:
   ```bash
   mkdir -p static/resource
   ```

4. **Unpack image data**:
   ```bash
   python blorbtool.py sensory.blb giload static/resource
   ```
   
   This creates files like `static/resource/pict-0.jpeg`, etc.

5. **Start the server with resource URL**:
   ```bash
   python3 remote-if.py --debug --command='glulxe -ru http://localhost:4000/static/resource/ sensory.blb'
   ```

The `-ru` argument tells the display library to fetch images using URLs like `http://localhost:4000/static/resource/pict-0.jpeg`.

> **Note**: You cannot use the `-rd` argument to serve files directly from the local file system. Modern browsers will not allow an `http:` web page to load `file:` image URLs.

See the [RemGlk documentation](http://eblong.com/zarf/glk/remglk/docs.html) for more details.

---

## 📝 Transcript-IF Demo

The Transcript-IF demo serves two purposes:

1. **Transcript Logging**: Captures transcript data from GlkOte/Quixe and prints it to stdout (can be modified to store in a database)
2. **Live Viewing**: Allows other users to join and watch games being played in real-time

### Usage

1. **Start the server**:
   ```bash
   python3 transcript-if.py
   ```

2. **Open the game interface**:
   
   Visit [http://localhost:4000/transcript-if.html](http://localhost:4000/transcript-if.html). Game updates will be received by the server and printed to stdout.

3. **View connected games**:
   
   Visit [http://localhost:4000/](http://localhost:4000/) to see a list of connected games. Select one to see the current game state, which updates in real-time as the original game receives input.

### Quixe Integration

You can run Quixe games by replacing `transcript-if.html` with Quixe's `play.html` file:

1. Add the recording URL to the `game_options` object in `play.html`:
   ```javascript
   recording_url: 'http://localhost:4000/record',
   ```

2. Update all links in `play.html` (JS, CSS) to refer to the `static/` subdirectory (see `transcript-if.html` for examples).

---

## ⚠️ Known Limitations

> **Important**: This is a **demo**, **NOT** a production-ready solution.

### Remote-IF Limitations

- ❌ **No persistence**: No database component or state persistence
  - IF games run as subprocesses of the server
  - If the server restarts, all games are killed

- ⚠️ **Memory leaks**: Games run as subprocesses and consume memory for as long as they run
  - Currently no reaping of abandoned games
  - The server will eventually consume all RAM and crash

- 📁 **Limited file dialogs**: File dialog operations can only prompt for a bare filename

- 🔄 **No browser reload support**: If you reload your browser window, RemGlk does not respond sensibly

### Transcript-IF Limitations

- ❌ **No persistence**: Game information is stored in memory forever
  - The server will eventually consume all RAM and crash

- 📐 **No responsive layout**: The server does not reformat the IF display state for the viewer's window size
  - Everything appears in a pane the size of the original game's window

---

## 🔧 Technical Details

### Architecture

- **Web Server**: Tornado (async Python web framework)
- **Client Library**: GlkOte (JavaScript IF display library)
- **Server Protocol**: RemGlk (JSON-based Glk implementation)
- **Connection Methods**: AJAX or WebSocket

### File Structure

```
.
├── remote-if.py           # Remote-IF server script
├── transcript-if.py       # Transcript-IF server script
├── transcript-if.html     # Transcript-IF client page
├── requirements.txt       # Python dependencies
├── static/                # Static assets (JS, CSS, images)
│   ├── glkote.js         # GlkOte library
│   ├── jquery-1.12.4.min.js
│   └── ...
└── templates/             # HTML templates
    ├── main.html
    ├── play.html
    └── ...
```

---

## 📄 License

Written by **Andrew Plotkin**.

The `remote-if.py` and `transcript-if.py` scripts are in the **public domain**.

### Third-Party Libraries

- **jQuery 1.12.4**: MIT License - [http://jquery.com/](http://jquery.com/)
- **GlkOte 2.3.2**: MIT License - [http://eblong.com/zarf/glk/glkote.html](http://eblong.com/zarf/glk/glkote.html)

---

**Made with ❤️ for the Interactive Fiction community**
