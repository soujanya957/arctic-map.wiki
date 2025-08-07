# 🧭 Arctic Map

**Arctic Map** is a web-based tool for exploring and downloading geospatial layers, combining a lightweight frontend with a powerful spatial data backend.

This wiki contains everything you need to get started, understand the architecture, and contribute to the project.

---

## What is Arctic Map?

Arctic Map allows users to:

- Interactively explore spatial datasets directly on a Mapbox-rendered interface
- Download data as either a zipped shapefile for a layer's entire dataset, or a custom GeoJSON file for a specific defined area or query
- Read detailed feature information in pop-up windows
- Zoom into specific locations through search bar functionality
- Create thematic maps that color-code regions based on a specific attribute
- Access metadata about any dataset

---

## Tech Stack

| Layer     | Technology            |
|-----------|------------------------|
| Frontend  | React + Vite           |
| Backend   | FastAPI (2 services)   |
| Mapping   | Mapbox GL JS           |
| Scripting | Python (zip utilities) |
| Runner    | Tmux-based shell script|

---

## Quick Start

1. **Clone the repository**:

   ```bash
   git clone https://github.com/soujanya957/arctic-map.git
   cd arctic-map
   ```


2. **Set up your environment**:
[Setup & Run Instructions](./Setup-&-Run-Instructions)

3. **Run the app**:

   ```bash
   tmux
   ./run_0.sh
   ```

4. **Visit the frontend**:
   [http://localhost:5173/](http://localhost:5173)

✅ Make sure you have a valid [[Mapbox token](https://account.mapbox.com/access-tokens)](https://account.mapbox.com/access-tokens) saved in `frontend/.env`.

---

## Wiki Pages

* [Setup & Run Instructions](./Setup-&-Run-Instructions)
* [Project Structure](./Project-Structure)

---

## Contributing

Thinking of contributing? We welcome:

* New features (e.g., map tools, UI enhancements)
* Bug fixes and performance improvements
* Documentation improvements

Get started:

1. Fork the repository
2. Create a feature branch
3. Submit a pull request with a clear description of your changes

---

## 📄 License

This project is licensed under the [[MIT License](https://opensource.org/licenses/MIT)](https://opensource.org/licenses/MIT).