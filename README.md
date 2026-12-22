# Recipes Google Sheets App

**Short Description**

Android app for creating, reading, and editing recipes that are stored in a Google Sheet on Google Drive.
Designed for collaboratively sharing and expanding a recipe book without requiring a server.

---

## How To Use

---

## Project Structure

```
com.example.recipe_book
├── data
│   ├── model                  // Models and Services
│   └── remote                 // Service/API definitions
│
├── ui── theme                 // Theme & styling
│   ├─── screens               // All screens 
│   ├─── components            // Reusable UI widgets 
│   └─── MainActivity
│
└─── viewmodel                 // ViewModel
```

---

## High-Level-Architecture

* **Model/Data**: Services, API (Google Apps Script)
* **View/UI (Jetpack Compose)**: UI rendering, navigation, local validation
* **ViewModel**: State management, UI logic, calling use cases/repository

