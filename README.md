# Saikiran Goud Vennachad

**Software & Backend Engineer** · Python APIs, spatial data, applied computer vision
West Haven, CT (NYC metro) · open to remote US or hybrid roles

I build production software for property measurement: customer-facing tools and payments in **React, Node and Firebase**, backend services in **Python, FastAPI and PostgreSQL/PostGIS**, and the computer-vision and geometry pipelines that feed them. Most of what I do is turning messy inputs (noisy segmentation masks, invalid polygons, duplicate detections) into data a system can trust.

**Portfolio:** [saikirangoudvennachad.github.io](https://saikirangoudvennachad.github.io) · **Resume:** [PDF](https://saikirangoudvennachad.github.io/resume.pdf) · **LinkedIn:** [saikiran-vennachad-768767219](https://www.linkedin.com/in/saikiran-vennachad-768767219) · **Email:** vennachadsaikiran@gmail.com

---

## Now

- **Software / Computer Vision Engineer, PropertyMeasure.ai** (Jan 2025 – present, early-stage startup), primary contributor (~45% of main-repo commits) on React, Node and Firebase:
  - Aerial and blueprint measuring tools (snapping, scale calibration, slope area, volume takeoff) behind **100+ customer orders at a ~1.8-hour median turnaround**.
  - **Stripe Connect** card-on-file payments with refunds and idempotency; found and fixed a cross-tenant authorization flaw before launch.
  - Crew scheduling with an offline crew app, used by a live customer to **schedule 165 jobs**.
  - Python workflows that turn aerial segmentation masks into valid spatial polygons; 3,613 automated tests gate every build.
- **Software Engineer, Executive Landscaping Inc.** (Jun 2026 – present): pre-bidding, property-measurement and proposal data workflows.
- **M.S. Computer Science, Adelphi University** (May 2025).

---

## Featured projects

### [Aerial Segmentation Mask → Polygon Cleanup](https://github.com/Saikirangoudvennachad/aerial-polygon-cleanup)
Turns noisy binary masks from overhead imagery into clean, low-vertex GeoJSON polygons. Morphological closing bridges branch gaps, small shadow holes are filled while real courtyards are kept, then topology-preserving RDP and a collinear pass remove staircase edges. Every run reports IoU against the cleaned mask.
**Sample run:** 2,743 → 13 vertices (−99.5%), IoU 0.9928, ~9 ms.
`Python` `OpenCV` `NumPy` `Shapely` `Pytest`

### [Geospatial Parcel API](https://github.com/Saikirangoudvennachad/geospatial-parcel-api)
FastAPI + PostGIS service that validates, repairs, optionally simplifies and stores property parcels, then serves them through GiST-indexed bounding-box search. Repair runs `ST_MakeValid` only when `ST_IsValid` fails; area is measured on the WGS84 ellipsoid.
**Tests:** 42 passing against real PostGIS in CI. Simplifying a 2,000-vertex parcel at 0.5 m: 65 vertices, −97% payload, 0.16% area change.
`FastAPI` `PostgreSQL 16 / PostGIS 3.4` `SQLAlchemy 2 (async)` `GeoAlchemy2` `Pydantic v2` `Docker Compose`

### [Aerial Object Detection Workflow](https://github.com/Saikirangoudvennachad/aerial-detection-workflow)
A detection pipeline kept outside the web server: runs a Roboflow model over overhead tiles, applies confidence gating, class filtering and NMS, and writes Pydantic-validated JSON a backend can ingest. An offline mock backend lets the test suite run with no GPU, network or API key.
**Live run:** 15/15 cars correct, 1 false positive, ~10 misses, reported honestly. 46.8 ms CPU inference per 640² tile. 21 tests passing in CI.
`Python` `Roboflow inference` `supervision` `OpenCV` `Pydantic`

### Also
- [fraud-detection-api](https://github.com/Saikirangoudvennachad/fraud-detection-api): FastAPI + Pydantic inference service for a RandomForest classifier trained with SMOTE on synthetic imbalanced data; Dockerized, p95 6.5 ms.
- [distributed-data-processing](https://github.com/Saikirangoudvennachad/distributed-data-processing): PySpark ETL with data-quality checks and date-partitioned Parquet output.
- [face-attendance-opencv](https://github.com/Saikirangoudvennachad/face-attendance-opencv): desktop attendance app with webcam enrollment, OpenCV LBPH recognition and SQLite.

---

## Stack

**Backend & APIs:** Python (async) · FastAPI · Pydantic v2 · SQLAlchemy 2 · Pytest · Docker / Compose · GitHub Actions
**Product & Full-stack:** React · Node.js · Firebase · Stripe Connect · AI-assisted development
**Data & Spatial:** PostgreSQL · PostGIS · GiST indexing · GeoAlchemy2 · Shapely · GeoJSON · PySpark · SQL
**Vision & Applied AI:** OpenCV · NumPy · PyTorch · Roboflow inference · supervision · scikit-learn
