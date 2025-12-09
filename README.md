---
title: Glacier Backend
emoji: ❄️
colorFrom: blue
colorTo: green
sdk: docker
sdk_version: "0.0.1"
app_file: main.py
pinned: false
---

This Space hosts the **backend API** for the Glacier Shrinkage Analyzer web application. It provides endpoints to analyze glacier images from different years and return shrinkage data in JSON format. The backend is built using **FastAPI** and **OpenCV**, and is containerized using **Docker**.

### Usage

- The API expects a POST request to `/analyze` with images of glaciers from two different years.
- Returns a JSON response containing the processed mask images and shrinkage statistics.
- The frontend can interact with this API to display glacier analysis results.