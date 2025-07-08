## Setup & Run Instructions

Follow these steps to set up and run the Arctic Map project locally.

---

### Prerequisites

Install the following tools:

#### Python (>=3.8) and pip

**macOS:**

```bash
brew install python
```

**Windows:**
Download from [https://www.python.org/downloads](https://www.python.org/downloads)
Check **"Add Python to PATH"** during installation.

Verify installation:

```bash
python --version
pip --version
```

---

#### Node.js and npm

**macOS:**

```bash
brew install node
```

**Windows:**
Download from [https://nodejs.org/](https://nodejs.org)

Verify:

```bash
node --version
npm --version
```

---

#### Tmux

Used to run all services automatically in split panes, neatly organizing different workflows into separate sections (like tabs, but within one window) and lets you easily switch between different tasks without stopping anything.

**macOS:**

```bash
brew install tmux
```

**Linux:**

```bash
sudo apt install tmux
```

**Windows:**
Use [Windows Subsystem for Linux (WSL)](https://learn.microsoft.com/en-us/windows/wsl/) and follow Linux steps.

Verify:

```bash
tmux -V
```

---

### First-Time Project Setup

#### 1. Clone the repository

```bash
git clone https://github.com/soujanya957/arctic-map.git
cd arctic-map
```

---

#### 2. Backend setup

```bash
cd backend
python3 -m venv venv
source venv/bin/activate   # On Windows: venv\Scripts\activate
pip install -r requirements.txt
mkdir -p zipped_shapefiles bundled_zips
```

Ensure `cpad.sqlite` is present inside the `backend/` directory.

---

#### 3. Frontend setup

```bash
cd ../frontend
npm install
```

Create a `.env` file in `frontend/` with your Mapbox token:

```
VITE_MAPBOX_ACCESS_TOKEN=pk.your_mapbox_token_here
```

Get a token at: [https://account.mapbox.com/access-tokens](https://account.mapbox.com/access-tokens)

---

### Run the App

From the root `arctic-map/` directory:

```bash
chmod +x ./run_0.sh
tmux
./run_0.sh
```

This will:

* Start both FastAPI backends (ports `8000` and `8001`)
* Start the React frontend (port `5173`)
* Launch each in a tmux pane

---

### Useful tmux Tips

* If you want to pause work and resume shortly after, detach from tmux: 
`Ctrl + b`, then `d`
This means all your servers and processes will continue running even if you close your terminal window or lose your SSH connection. 

* To connect back to the tmux session, reattach:

  ```bash
  tmux attach
  ```
* If you want to stop all processes and close the tmux session, first detach from the session: `Ctrl + b`, then `d`. 
Next: 
  ```bash
  tmux kill-server
  ```
---

### 🗂️ (Optional) Generate Zipped Shapefiles

If you have a directory `Arctic_CPAD/` (containing shapefiles) in the same parent folder as `arctic-map/`, you can run:

```bash
cd backend
python zip_shapefiles.py
```

Output will appear in `backend/zipped_shapefiles/`.