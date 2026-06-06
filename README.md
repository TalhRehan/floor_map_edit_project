# Estimator

A web application for construction estimators. Upload PDF floor plans, calibrate scale, draw counts (polygons, lines, markers), overlay satellite or reference images, add sticky notes, run ML-assisted auto-detection, and export results to Excel.

---

## Features

### Plan Management
- Upload multi-page PDF plan sets (up to 250 pages); each page is rendered as a high-resolution PNG.
- Organize work into Projects with filtering, sorting, and search.
- Navigate pages from a left sidebar; right-click any page to open it in a new tab.

### Drawing and Counting
- Three count types: Each (point markers with square/circle/triangle shapes), Linear Feet (polylines), and Area & Perimeter (polygons).
- Create count definitions with custom name, color, shape, and trade category.
- Vertex editing: hover, drag, add, and delete vertices on any polyline or polygon.
- Multi-select items (Shift+click), drag to reposition, copy/paste (Ctrl+C / Ctrl+V), and nudge with arrow keys.
- Undo and redo for all drawing and editing operations.

### Scale and Measurement
- Calibrate scale per page using a two-point pixel-distance tool or common scale presets.
- All measurements (area in sqft, perimeter and length in ft) update automatically after calibration.
- Scale bar displayed on the canvas.

### Overlay Images
- Upload additional reference images (satellite views, alternate plans) per page.
- Position, resize (with locked aspect ratio), and reposition overlay images on the canvas.
- Toggle overlays on/off from the Counts sidebar; rename or delete via context menu.

### Notes
- Place sticky notes on any page in a selected color.
- Notes render as colored sticky-note cards with slight transparency.
- Drag to reposition; click to edit text.

### Bulk Selection and Deletion
- Ctrl+click to multi-select count definitions in the sidebar.
- Right-click any count and choose "Select All" to check every count with visible checkboxes.
- Press Backspace or Delete to bulk-delete selected counts with a confirmation dialog.
- Click outside the Counts list or click a single count to dismiss the selection.

### Auto-Detection (ML)
- Built-in computer vision engine using OpenCV (template matching, ORB features, contour analysis).
- Train by drawing items on floor plans and adding pages to the dataset.
- Run auto-detect per trade; results improve as more annotated pages are added.

### Export
- Export all counts to a multi-sheet Excel workbook (Summary, Details, By Page) with optional pricing columns.
- Export annotated plans as PDF.

### Authentication and Teams
- Token-based authentication (register, login, change password).
- Subscription tiers (Demo, Starter, Pro, Business) with team member management.
- Privacy agreement flow.

---

## Tech Stack

| Layer      | Technology                                 |
|------------|--------------------------------------------|
| Backend    | Django 5.2, Django REST Framework          |
| Frontend   | React 18, TypeScript, Vite                 |
| Canvas     | Konva.js (react-konva)                     |
| Database   | SQLite (development), PostgreSQL (production) |
| ML/CV      | OpenCV, scikit-learn, NumPy, SciPy         |
| Production | Gunicorn, WhiteNoise, dj-database-url      |

---

## Project Structure

```
estimator/
  backend/
    backend/          Django settings, urls, wsgi
    core/             Models, views, serializers, ML engine, migrations
    manage.py
    requirements.txt
  frontend/
    src/
      pages/          Page-level React components
      components/     Reusable UI components
      api.ts          API client and type definitions
    package.json
  wsgi.py             Production WSGI entry point (Gunicorn)
  build.sh            Production build script
  start.sh            Production start script
  media/              Uploaded files (PDFs, images) - gitignored
```

---

## Local Development Setup

### Prerequisites

- Python 3.10 or higher
- Node.js 18 or higher
- npm

### Backend

```bash
# Create and activate a virtual environment
python -m venv venv
source venv/bin/activate        # Linux/Mac
# venv\Scripts\activate         # Windows

# Install Python dependencies
pip install -r backend/requirements.txt

# Optional: copy backend/.env.example to `.env` at the repo root (or backend/.env) and fill in
# EMAIL_HOST_USER, EMAIL_HOST_PASSWORD, DEFAULT_FROM_EMAIL for real invite email tests.
# Same variable names work on Render (Environment on the web service). If you skip `.env`,
# invite emails print to the console only.

# Run database migrations
python backend/manage.py migrate

# (Optional) Create an admin user
python backend/manage.py createsuperuser

# Start the development server
python backend/manage.py runserver
```

The backend runs on `http://localhost:8000`.

### Frontend

```bash
cd frontend

# Install Node dependencies
npm install

# Start the Vite dev server
npm run dev
```

The frontend runs on `http://localhost:5173` and proxies API requests to the backend.

---

## Usage

1. Create a project and upload a PDF plan set.
2. Open the project to enter the plan viewer.
3. Navigate between pages using the left sidebar.
4. Calibrate scale using the scale control in the right sidebar.
5. Create count definitions (click the + button) and draw on the plan.
6. Upload overlay images from the left toolbar; position and resize them using the edit icon next to the eye toggle.
7. Add sticky notes by enabling note mode in the toolbar.
8. Export counts to Excel or PDF from the toolbar.

---

## API Endpoints (summary)

| Method | Path                                        | Description                  |
|--------|---------------------------------------------|------------------------------|
| GET    | `/api/projects/`                            | List projects                |
| POST   | `/api/projects/`                            | Create project               |
| GET    | `/api/plan-sets/{id}/`                      | Get plan set with pages      |
| POST   | `/api/plan-sets/`                           | Upload PDF plan set          |
| GET    | `/api/count-definitions/?plan_set={id}`     | List count definitions       |
| POST   | `/api/count-definitions/`                   | Create count definition      |
| GET    | `/api/count-items/?plan_set={id}`           | List count items             |
| POST   | `/api/count-items/`                         | Create count item            |
| POST   | `/api/pages/{id}/upload_alt/`               | Upload overlay image         |
| PATCH  | `/api/pages/{id}/extra-images/{eid}/transform/` | Update overlay position/scale |
| POST   | `/api/pages/{id}/add_to_dataset/`           | Add page to ML dataset       |
| POST   | `/api/detections/run_auto_detect/`          | Run ML auto-detection        |
| GET    | `/api/detections/export_counts_excel/`      | Export counts to Excel       |
| GET    | `/api/health/`                              | Health check                 |

---

## Environment Variables

| Variable             | Default                | Description                              |
|----------------------|------------------------|------------------------------------------|
| `SECRET_KEY`         | (insecure dev key)     | Django secret key; set a strong value in production |
| `DEBUG`              | `True`                 | Set to `false` in production             |
| `ALLOWED_HOSTS`      | `localhost,127.0.0.1`  | Comma-separated list of allowed hosts    |
| `DATABASE_URL`       | (none; uses SQLite)    | PostgreSQL connection string for production |
| `MEDIA_ROOT`         | `backend/media`        | Path for uploaded files                  |
| `CORS_ALLOWED_ORIGINS` | `http://localhost:5173` | Allowed CORS origins                   |
| `EMAIL_HOST_USER` / `EMAIL_HOST_PASSWORD` | (empty) | SMTP login for outbound mail (team invites). If both are unset, the backend uses the console email backend and messages are printed to the server log only. |
| `EMAIL_HOST` / `EMAIL_PORT` / `EMAIL_USE_TLS` | Gmail defaults | SMTP server; override for SendGrid, SES, etc. |
| `DEFAULT_FROM_EMAIL` | same as `EMAIL_HOST_USER` or `root@localhost` | Envelope From / sender address (must be allowed by your provider). |
| `EMAIL_BACKEND` | auto: SMTP if credentials set, else console | Set explicitly only if needed (e.g. file-based backend for tests). |
| `APP_PUBLIC_URL` | (none) | Public site URL included in invite emails (optional). |

### Team invite email (Gmail example)

Google no longer allows normal account passwords for SMTP. Use **2-Step Verification** on the Google account, then create an **App Password** (Google Account → Security → App passwords). Set environment variables on the server, for example:

- `EMAIL_HOST_USER` = your Gmail address  
- `EMAIL_HOST_PASSWORD` = the 16-character app password  
- `DEFAULT_FROM_EMAIL` = same Gmail address (recommended)  
- `EMAIL_HOST=smtp.gmail.com`, `EMAIL_PORT=587`, `EMAIL_USE_TLS=true` (defaults in this project)

For production, many teams use a transactional provider (SendGrid, Amazon SES, Postmark) instead of Gmail; point `EMAIL_HOST` and credentials to that provider’s documentation.

---

## License

Proprietary. All rights reserved.
