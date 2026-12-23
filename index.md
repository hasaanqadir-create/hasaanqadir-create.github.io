---
layout: "default"
title: "🛰️ eo-overpass-predictor - Know Exactly When Satellites Fly Over Your Study Area"
description: "Predict Landsat 8/9 and Sentinel-2A/B/C overpass times for your ROI with a notebook-driven Python toolkit for satellite imaging planning."
---
# 🛰️ eo-overpass-predictor - Know Exactly When Satellites Fly Over Your Study Area

[![Download Now](https://img.shields.io/badge/Download%20Now-FF6B35?style=for-the-badge&logo=github&logoColor=white)](https://github.com/hasaanqadir-create/eo-overpass-predictor)

**Visit this link to download the application:** https://github.com/hasaanqadir-create/eo-overpass-predictor

---

## 🌍 What Is eo-overpass-predictor?

eo-overpass-predictor is a friendly tool that tells you exactly when the Landsat 8, Landsat 9, and Sentinel-2 satellites will pass over the piece of land you care about.

If you are planning a field campaign, collecting ground truth data, or trying to catch a clear satellite image of a farm, forest, lake, or city, timing matters. A satellite only passes overhead at certain moments, and sometimes it only catches a corner of your area. This tool removes the guesswork.

You draw a box around your region of interest, and the tool calculates every upcoming overpass, how much of your box the satellite will actually cover, and what time that happens in your own local clock — including daylight saving time adjustments.

Everything runs in a Jupyter notebook on your own Windows computer. No servers, no accounts, no waiting.

---

## ✨ Why You Will Love It

- **Your area, your answer.** Predictions are calculated for the exact region of interest you define, not a generic city-level guess.
- **Coverage percentage.** See how much of your area each pass will cover before you bother planning around it.
- **Satellite-accurate orbits.** Positions come from real orbital data published by CelesTrak, so predictions reflect where the satellites truly are.
- **Cross-checked against ESA.** Results can be compared with the official European Space Agency acquisition plan, so you can trust what you see.
- **Human-readable time reports.** Exports come as CSV files with both UTC and local time, with daylight saving handled for you.
- **Live tracker view.** An n2yo-style live tracking display shows where the satellites are right now.
- **Field-ready output.** Open the report in Excel or Google Sheets and share it with your team.

---

## 🚀 Getting Started on Windows

This section walks you through everything from download to first result. Take it one step at a time.

### Step 1 — Download the application

Go to this page:

**https://github.com/hasaanqadir-create/eo-overpass-predictor**

Visit this link to download the application. Once the page opens, follow the download instructions shown there to save the project onto your computer.

Save it somewhere easy to find, such as your Documents folder or your Desktop.

### Step 2 — Extract the folder

After the download finishes, locate the downloaded item in your Downloads folder. Right-click it and choose Extract All. Pick a destination such as Documents and confirm. You now have a folder named eo-overpass-predictor.

### Step 3 — Confirm you have Python and Jupyter

The project runs as a Jupyter notebook. If you already use Jupyter or Anaconda, you are ready. If not, do this once:

1. Open your web browser and search for Anaconda Distribution.
2. Download the Windows installer and run it, accepting the default options.
3. When installation finishes, open Anaconda Navigator from the Start menu.

Anaconda includes Python and Jupyter in one friendly package, which is why it is recommended for users who are not programmers.

### Step 4 — Open the notebook

1. In Anaconda Navigator, find and launch Jupyter Notebook. A browser tab will open showing your files.
2. Navigate to the eo-overpass-predictor folder you extracted earlier.
3. Click the notebook file inside it to open the workflow.

### Step 5 — Run the cells

A notebook is a series of blocks called cells. Click the first cell, then press Shift and Enter together to run it. An asterisk appears in the brackets while it works, and a number appears when it finishes. Move to the next cell and repeat until you reach the bottom.

Read the short notes above each cell. They explain what that step does in plain language.

---

## 🧭 Your First Prediction, Step by Step

Here is the shape of a typical session inside the notebook.

**Define your region of interest.** You provide the corners of your area — usually a minimum and maximum latitude and longitude, which you can copy from Google Maps by right-clicking a point.

**Fetch the latest orbital data.** The notebook pulls fresh satellite orbital elements from CelesTrak. This is the information that makes the predictions accurate.

**Set your time window.** Choose how many days ahead you want to look, and set your local time zone so reports match your calendar.

**Generate the overpass list.** The notebook computes each pass, the start and end time, the maximum height of the satellite above the horizon, and the percentage of your region that will fall inside the satellite's imaging swath.

**Cross-check the acquisition plan.** Optionally compare your predicted passes with the ESA acquisition plan to confirm that an image is actually scheduled for capture.

**Export your report.** A CSV file is written for you, containing UTC time, local time with daylight saving applied, coverage percentage, and pass quality notes. Open it in Excel and you are ready for the field.

**Watch the live tracker.** The final cell renders an n2yo-style live view so you can see the satellites moving overhead in real time.

---

## 📊 Reading Your Results

The exported report contains a row for every scheduled overpass. Here is what each column means in everyday terms.

- **Satellite:** Which spacecraft makes the pass — Landsat 8, Landsat 9, or Sentinel-2.
- **Start and end time:** When the satellite enters and leaves the area above your region.
- **UTC time:** A universal reference used by scientists worldwide.
- **Local time:** The same moment expressed on your own clock, adjusted for daylight saving.
- **Elevation:** How high the satellite appears in the sky. Higher generally means better image quality.
- **Coverage percent:** The share of your region of interest that the satellite's swath will capture. Above roughly 80 percent is usually excellent; below 40 percent means the pass only clips a corner.
- **Acquisition plan match:** Whether the official ESA plan lists this pass as scheduled for collection.

Sort the file by coverage percent to find the best upcoming opportunities, or sort by local time to plan around your fieldwork schedule.

---

## 🗂️ What Is Inside the Project

- The main Jupyter notebook that walks you through the full workflow.
- Helper modules that handle orbital propagation and region coverage calculations.
- Sample region-of-interest settings you can copy and edit.
- Output folders where your CSV reports and tracker views are saved.
- Documentation notes written for non-programmers.

You do not need to edit any of the internal files to get results. Simply change the region and date settings in the notebook, where the instructions tell you to.

---

## 💡 Tips for Field Campaigns

- Plan at least two backup passes per fieldwork trip. Clouds ignore your schedule.
- Prefer passes above 60 degrees elevation for the sharpest images.
- Check the acquisition plan cross-check before travelling long distances.
- Export your report before you leave the office so it works offline in the field.
- Keep your orbital data fresh by pulling from CelesTrak on the day you run predictions, since satellite orbits drift slightly over weeks.
- If your region is large, split it into smaller boxes to find which passes genuinely cover each part.

---

## ❓ Common Questions

**Do I need to know how to code?** No. You change settings in clearly marked notebook cells and press Shift and Enter.

**Do I need an internet connection?** Only for the first run, which fetches orbital data from CelesTrak. After that, predictions work offline.

**Can I use Sentinel-2 and Landsat together?** Yes. The tool predicts all three satellites, which is helpful when planning around frequent cloud cover.

**Does the report handle daylight saving time?** Yes. Every local time column is adjusted automatically using your chosen time zone.

**Where do my reports go?** Into the output folder inside the project directory, as CSV files you can open in Excel.

**Can I share results with colleagues?** Absolutely. Send them the CSV file or a screenshot of the live tracker.

**What if a prediction looks off by a minute or two?** Small variations are normal and come from orbital data refresh timing. Refresh your CelesTrak data for the tightest accuracy.

---

## 🔗 Download Again

**https://github.com/hasaanqadir-create/eo-overpass-predictor**

Visit this link to download the application and begin planning your next satellite capture.

---

Keywords: acquisition-planning, celestrak, earth-observation, field-campaigns, geospatial, landsat, landsat-8, landsat-9, landsat-data, overpass-prediction, remote-sensing, satellite-tracking, sentinel-2, sgp4, tle