
# Project Structure

This page provides an overview of the directory and file organization for the **Arctic Map** project.

---

## Directory Layout

```

arctic-map/
├── backend/
│   ├── .env
│   ├── batch\_downloads.py
│   ├── bundled\_zips/
│   ├── cpad.sqlite
│   ├── main.py
│   ├── metadata.html
│   ├── requirements.txt
│   ├── venv/
│   ├── zip\_downloads.py
│   ├── zip\_shapefiles.py
│   └── zipped\_shapefiles/
└── frontend/
├── .env
├── index.html
├── package.json
├── vite.config.js
└── src/
├── App.jsx
├── main.jsx
└── components/
├── Map.jsx
├── Sidebar.jsx
└── ...

```

---

## Key Components

### Backend (`backend/`)

- **.env**  
  Environment variables file, including the Mapbox access token, Google Sheet ID and GID used for organizing the shapefiles.

- **main.py**  
  Main FastAPI server serving spatial data (port 8000).

- **zip_downloads.py**  
  Secondary FastAPI server serving zipped shapefiles (port 8001).

- **zip_shapefiles.py**  
  Script to generate zipped shapefiles from raw shapefiles.

- **batch_downloads.py**  
  Script for batch processing shapefile downloads.

- **cpad.sqlite**  
  SQLite database containing spatial data.

- **zipped_shapefiles/**  
  Directory where zipped shapefiles are stored.

- **metadata.html/**  
  Metadata information for each of the shapefiles.

- **bundled_zips/**  
  Directory for bundled zip files.

- **requirements.txt**  
  Python dependencies.

- **venv/**  
  Python virtual environment (typically excluded from version control).

---

### Frontend (`frontend/`)

- **.env**  
  Environment variables file, including the Mapbox access token.

- **index.html**  
  Main HTML file for the React app.

- **package.json**  
  Node.js dependencies and scripts.

- **vite.config.js**  
  Vite configuration for the frontend build and dev server.

- **src/**  
  Source code for the React application.
  - **App.jsx** — Main React component.
  - **main.jsx** — React app entry point.
  - **components/** — Reusable React components (e.g., `Map.jsx`, `Sidebar.jsx`).

---

[← Back to Home](./Home) · [Setup & Run Instructions →](./Setup-&-Run-Instructions)