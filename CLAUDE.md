# CLAUDE.md - AI Assistant Guide for Factory Layout Simulator

## Project Overview

**Project Name:** Factory Layout Simulator (工場レイアウトシミュレーター)
**Type:** Web Application
**Framework:** Streamlit
**Language:** Python 3
**Primary Language:** Japanese (UI and documentation)
**Purpose:** Interactive factory layout design and simulation tool for equipment placement, collision detection, and layout optimization

### Key Features
- Visual factory layout design with customizable dimensions
- Equipment placement with multiple predefined types (robots, machines, conveyors, workstations, AGVs, storage)
- Real-time collision detection between equipment
- Layout save/load functionality with JSON import/export
- Statistical analysis (area usage, equipment count by type)
- Visual rendering with grid overlay and equipment labeling
- Equipment rotation and positioning controls
- Image export functionality (PNG download)

---

## Repository Structure

```
room-arrangement-app/
├── app.py              # Main Streamlit application (661 lines)
├── requirements.txt    # Python dependencies
└── .git/              # Git repository metadata
```

### File Descriptions

#### app.py (Main Application)
The entire application is contained in a single monolithic file with the following sections:

1. **Imports and Configuration** (lines 1-12)
   - Streamlit, NumPy, Pandas, PIL for image processing
   - Session state initialization

2. **CSS Styling** (lines 15-51)
   - Custom styles for buttons, containers, headers
   - Color scheme: Blue theme (#0277BD, #1565C0, #E3F2FD)

3. **Session State Management** (lines 53-69)
   - `equipment_list`: Array of placed equipment objects
   - `current_layout_name`: Active layout identifier
   - `layouts`: Dictionary of saved layouts
   - Display toggles: `show_grid`, `show_collision`, `show_equipment_info`
   - Interaction state: `selected_equipment`, `drag_mode`

4. **Layout Save/Load UI** (lines 82-143)
   - Save layouts to session state
   - Load from saved layouts
   - JSON export/import functionality

5. **Factory Configuration UI** (lines 145-171)
   - Factory dimensions: width (5-30m), length (5-30m)
   - Floor color picker
   - Display options (grid, collision, equipment info)
   - Drag mode toggle

6. **Equipment Addition UI** (lines 173-232)
   - Equipment type selection with defaults
   - Size, color, rotation, position controls
   - Add to layout functionality

7. **Statistics Display** (lines 234-262)
   - Total equipment count
   - Area calculations and usage percentage
   - Equipment type breakdown

8. **Collision Detection** (lines 269-290)
   - Function: `detect_collisions(equipment_list)`
   - Simple AABB (Axis-Aligned Bounding Box) collision check
   - Note: Rotation not considered in collision detection

9. **Layout Rendering** (lines 292-396)
   - Function: `render_layout()`
   - PIL-based image generation
   - Grid overlay, equipment drawing with rotation
   - Collision highlighting (red outline)

10. **Equipment Management UI** (lines 479-566)
    - Equipment list display (DataFrame)
    - Edit/delete/move controls
    - Position adjustment interface

11. **Help and Documentation** (lines 603-660)
    - User guide in Japanese
    - Developer notes and future features

#### requirements.txt
Core dependencies:
- `streamlit` - Web framework
- `numpy` - Numerical operations (rotation matrices)
- `pandas` - Data display
- `Pillow` - Image rendering
- `matplotlib` - (listed but not actively used)
- `streamlit-drawable-canvas` - (listed but not actively used)

---

## Architecture and Design Patterns

### Application Architecture
- **Pattern:** Single-page Streamlit application
- **State Management:** Streamlit session state
- **Rendering:** Server-side image generation with PIL
- **Layout:** Two-column layout (main canvas + sidebar controls)

### Data Models

#### Equipment Object Structure
```python
{
    "type": str,           # Equipment type: robot, machine, conveyor, etc.
    "width": float,        # Width in meters
    "length": float,       # Length in meters
    "color": str,          # Hex color code
    "x": float,            # X position (center, in meters)
    "y": float,            # Y position (center, in meters)
    "rotation": int,       # Rotation angle in degrees (0-359)
    "label": str,          # Display name
    "id": int             # Unique identifier (index in list)
}
```

#### Layout Save Format
```python
{
    "equipment_list": list,      # Array of equipment objects
    "factory_width": float,      # Factory width in meters
    "factory_length": float,     # Factory length in meters
    "floor_color": str,          # Hex color code
    "timestamp": str            # Save timestamp (YYYY-MM-DD HH:MM)
}
```

### Equipment Type Defaults
The application defines 7 equipment types with preset dimensions and colors:

| Type | Label (Japanese) | Default Size | Color |
|------|-----------------|--------------|-------|
| robot | 産業用ロボット | 2m × 2m | Orange (#FF9800) |
| machine | 加工機械 | 3m × 5m | Blue (#2196F3) |
| conveyor | コンベヤー | 1m × 10m | Green (#8BC34A) |
| workstation | 作業台 | 2m × 3m | Purple (#9C27B0) |
| storage | 倉庫/棚 | 5m × 8m | Brown (#795548) |
| agv | AGV/無人搬送車 | 1.5m × 2.5m | Yellow (#FFEB3B) |
| custom | カスタム設備 | 4m × 4m | Gray (#607D8B) |

---

## Key Technical Details

### Coordinate System
- **Origin:** Top-left corner (0, 0)
- **Units:** Meters
- **Scale Factor:** 20 pixels per meter
- **Equipment Position:** Center point (x, y)

### Rendering Pipeline
1. Create blank canvas (width_px × length_px)
2. Fill background with floor color
3. Draw grid lines (optional, 1m spacing)
4. Detect collisions
5. For each equipment:
   - Calculate rotated polygon vertices
   - Draw filled polygon with outline
   - Add label text if space permits
6. Draw factory boundary
7. Convert to PNG for display/download

### Rotation Implementation
Equipment rotation uses 2D rotation matrices:
```python
# Rotation angle in radians
angle_rad = np.radians(equipment["rotation"])
cos_theta = np.cos(angle_rad)
sin_theta = np.sin(angle_rad)

# Rotate point (px, py) around origin
rx = px * cos_theta - py * sin_theta
ry = px * sin_theta + py * cos_theta
```

### Known Limitations
1. **Collision Detection:** Does not account for equipment rotation (uses AABB only)
2. **Drag & Drop:** Incomplete implementation (UI exists but not fully functional)
3. **Interactive Canvas:** Limited interactivity due to Streamlit constraints
4. **Text Rendering:** Font size estimation may be inaccurate
5. **Deprecated API:** Uses `st.experimental_rerun()` (should be `st.rerun()` in newer Streamlit versions)

---

## Development Workflow

### Running the Application
```bash
# Install dependencies
pip install -r requirements.txt

# Run Streamlit app
streamlit run app.py
```

### Testing Changes
1. Make code modifications to `app.py`
2. Streamlit auto-reloads on file save
3. Test in browser (typically http://localhost:8501)
4. Use Streamlit session state viewer for debugging

### Common Development Tasks

#### Adding a New Equipment Type
1. Locate `equipment_defaults` dictionary (line 176)
2. Add new entry with default dimensions and color
3. Update documentation in user guide if needed

#### Modifying Collision Detection
1. Find `detect_collisions()` function (line 270)
2. Current implementation: Simple AABB overlap check
3. To improve: Implement OBB (Oriented Bounding Box) or SAT (Separating Axis Theorem)

#### Changing Visual Appearance
1. Modify CSS in `st.markdown()` block (lines 15-51)
2. Update color constants in equipment defaults or factory config
3. Adjust `scale_factor` for different zoom levels (line 267)

#### Adding New Statistics
1. Locate statistics expander section (line 235)
2. Access `st.session_state.equipment_list` for data
3. Calculate and display using `st.write()` or `st.metric()`

---

## Code Conventions

### Naming Conventions
- **Variables:** snake_case (e.g., `equipment_list`, `factory_width`)
- **Functions:** snake_case (e.g., `detect_collisions`, `render_layout`)
- **Session State Keys:** snake_case (e.g., `current_layout_name`)
- **UI Labels:** Japanese text (工場, 設備, etc.)

### Code Organization
- Single file structure (monolithic)
- Functions defined within main flow
- UI components follow top-to-bottom layout order
- Session state initialization at top

### Comment Style
- Japanese comments for UI descriptions
- English comments for technical details (when present)
- Inline comments for complex logic (rotation, collision detection)

### Streamlit Patterns Used
1. **Session State:** Persistent data across reruns
2. **Columns:** Layout organization (`st.columns([2, 1])`)
3. **Expanders:** Collapsible sections (`st.expander()`)
4. **Widgets:** Interactive controls (sliders, buttons, selectboxes)
5. **Rerun:** Manual page refresh (`st.experimental_rerun()`)

---

## AI Assistant Guidelines

### When Working on This Codebase

#### Understanding the Context
- **Language Barrier:** UI is in Japanese. Translate when necessary for clarity.
- **Domain:** Manufacturing/factory layout design
- **User Base:** Likely Japanese-speaking factory planners or industrial engineers

#### Making Code Changes

1. **Preserve Japanese Text:** Keep all UI labels and help text in Japanese unless explicitly asked to translate
2. **Session State Management:** Always check if session state keys exist before accessing
3. **Streamlit Reruns:** Use `st.rerun()` instead of deprecated `st.experimental_rerun()`
4. **Image Rendering:** Be cautious with scale_factor changes (affects performance)
5. **Collision Detection:** Current implementation is simplified; note limitations when suggesting improvements

#### Common Enhancement Requests

**Improving Collision Detection:**
- Current: Simple AABB (no rotation consideration)
- Better: Implement rotated rectangle collision (SAT algorithm)
- Location: `detect_collisions()` function (line 270)

**Adding New Equipment Types:**
- Modify: `equipment_defaults` dictionary (line 176)
- Consider: Industrial equipment common in Japanese factories

**Export/Import Features:**
- Current: JSON format only
- Potential: CSV, Excel, DXF/DWG for CAD integration
- Location: Export section (lines 119-143)

**Enhanced Statistics:**
- Location: Statistics expander (lines 234-262)
- Ideas: Heat maps, distance analysis, workflow optimization

**UI Improvements:**
- Current: Limited interactivity (Streamlit constraints)
- Potential: Custom components, JavaScript integration
- Caution: May require significant refactoring

#### Debugging Tips

1. **Session State Issues:**
   ```python
   # Add this to debug
   st.sidebar.write("Debug:", st.session_state)
   ```

2. **Rendering Problems:**
   - Check scale_factor calculations
   - Verify coordinate transformations
   - Test with minimal equipment first

3. **Collision Detection:**
   - Log collision pairs
   - Visualize bounding boxes
   - Test with rotated equipment

4. **Performance:**
   - Large equipment lists may slow rendering
   - Consider caching with `@st.cache_data`
   - Optimize PIL image operations

#### Testing Checklist

Before committing changes:
- [ ] Test with empty factory (no equipment)
- [ ] Test with 10+ equipment items
- [ ] Verify collision detection works
- [ ] Check save/load functionality
- [ ] Test JSON export/import
- [ ] Verify image download works
- [ ] Check UI responsiveness
- [ ] Test edge cases (max dimensions, 0 size, etc.)
- [ ] Verify Japanese text displays correctly

---

## Git Workflow

### Branch Strategy
- Work on feature branches starting with `claude/`
- Branch name format: `claude/claude-md-<session-id>`
- Never push to main/master without permission

### Commit Messages
- Current pattern: Simple descriptions ("Update app.py", "Update requirements.txt")
- Recommended: More descriptive messages
  - Good: "Add collision detection for rotated equipment"
  - Good: "Fix layout save/load JSON serialization"
  - Good: "Update equipment type defaults with new AGV model"

### Before Pushing
```bash
# Check status
git status

# Review changes
git diff

# Stage changes
git add app.py requirements.txt

# Commit with descriptive message
git commit -m "Add new feature or fix description"

# Push to feature branch
git push -u origin claude/your-branch-name
```

---

## Dependencies and Environment

### Python Version
- Recommended: Python 3.8+
- Required: Python 3.7+ (for Streamlit compatibility)

### Core Dependencies
```
streamlit      # Web framework
numpy          # Numerical operations
pandas         # Data structures
Pillow         # Image processing
matplotlib     # (Unused, can be removed)
streamlit-drawable-canvas  # (Unused, can be removed)
```

### Potential Additional Dependencies
For future enhancements:
- `shapely` - Advanced geometric operations
- `scipy` - Scientific computing
- `plotly` - Interactive visualizations
- `opencv-python` - Advanced image processing

---

## Future Development Roadmap

As noted in the developer notes (lines 645-660), planned features include:

1. **Complete Drag & Drop** - Full interactive equipment placement
2. **3D Visualization** - Three-dimensional factory view
3. **Pathway Analysis** - Optimize movement routes (動線解析)
4. **Equipment Connections** - Define relationships between equipment
5. **Layout Templates** - Pre-built factory configurations
6. **Custom Equipment Types** - User-defined equipment categories
7. **Layout Comparison** - Side-by-side layout analysis
8. **OBB Collision Detection** - Rotation-aware collision checking
9. **Undo/Redo** - Action history management
10. **Multi-user Collaboration** - Shared layout editing

### Technical Debt
- Refactor monolithic `app.py` into modules
- Replace deprecated `st.experimental_rerun()` with `st.rerun()`
- Remove unused dependencies (matplotlib, streamlit-drawable-canvas)
- Add unit tests for collision detection and layout management
- Implement proper error handling and input validation
- Add logging for debugging and monitoring

---

## Quick Reference

### Key Functions

| Function | Location | Purpose |
|----------|----------|---------|
| `detect_collisions()` | Line 270 | Check for overlapping equipment |
| `render_layout()` | Line 293 | Generate factory layout image |
| `handle_click()` | Line 399 | Process equipment selection/movement |

### Key Session State Variables

| Variable | Type | Purpose |
|----------|------|---------|
| `equipment_list` | list | All placed equipment objects |
| `current_layout_name` | str | Active layout identifier |
| `layouts` | dict | Saved layout collection |
| `factory_width` | float | Factory width in meters |
| `factory_length` | float | Factory length in meters |
| `show_grid` | bool | Toggle grid overlay |
| `show_collision` | bool | Toggle collision highlighting |
| `selected_equipment` | int/None | Currently selected equipment ID |

### Important Constants

| Constant | Value | Purpose |
|----------|-------|---------|
| `scale_factor` | 20 | Pixels per meter |
| Default factory size | 20m × 25m | Initial dimensions |
| Floor color | #CCCCCC | Default gray |
| Grid spacing | 1m | Grid line interval |

---

## Contact and Support

This application is actively maintained. For issues, feature requests, or questions:
- Review the in-app user guide (Japanese)
- Check the developer notes for planned features
- Examine git history for recent changes
- Test changes thoroughly before committing

---

**Last Updated:** 2025-11-18
**Application Version:** Based on commit ef048e3
**Document Version:** 1.0.0
