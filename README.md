# Street View JSON Generator

## Description

This web application allows you to **generate a JSON file of Google Street View locations** from provided links. Users can input Street View links, optionally specify panorama dates, and choose whether to calculate zoom from the field of view (FOV). Each record in the generated JSON includes:

- `lat` – latitude of the panorama  
- `lng` – longitude of the panorama  
- `heading` – camera heading in degrees  
- `pitch` – camera pitch in degrees  
- `fov` – field of view  
- `zoom` – calculated zoom (optional)  
- `panoId` – Google Street View panorama ID  
- `panoDate` – user-provided panorama date 

The application also displays markers on an interactive **Leaflet map** and maintains a list of added points for easy reference.

---

## Installation

1. Clone or download the repository.  
2. Open `index.html` in a web browser (no server required).  
3. Ensure you have an internet connection to load Leaflet's CSS and JS.  

---

## Usage

### Adding Points

1. Enter a Google Street View link in the **Street View Link** input.  
2. Optionally, provide a **Panorama Date** (e.g., `2024-07`).  
3. Check **Use zoom from FOV** if you want zoom to be calculated automatically.  
4. Click **Add to JSON** to add the point. The point will appear on the map and in the list below.  

### Viewing Points

- Each added point is displayed as a **marker on the map**.  
- Clicking a marker shows the heading, pitch, and zoom.  
- The **List of Added Points** shows all points with their full details.

### Downloading JSON

- Click **Download JSON** to export all added points into a formatted JSON file (`streetview.json`).  
- The JSON file contains an array `customCoordinates` with all added points and their metadata.

---

## Notes

- Only valid Street View links will be accepted. Invalid links trigger an alert.  
- Zoom calculation from FOV is optional; by default, zoom is set to 1.  
- Multiple points can be added before downloading.  
- Map uses OpenStreetMap via **Leaflet** for visualization.  
