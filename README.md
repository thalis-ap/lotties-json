# Seasonal Lottie Assets

This repository holds the public Lottie animations used by my Flutter app (Περνάς;) (iOS, Android, and Web). To keep the app fresh and not boring, the active animation files are updated automatically based on the current season.

## Repository Structure

*   **Season Folders**: `spring/`, `summer/`, `fall/`, `winter/`
    *   Each season folder contains two subfolders: `top/` and `bottom/`.
    *   These contain the source `.json` Lottie files for that specific season.
*   **Active Files**: `top.json`, `bottom.json`, `secondary.json`
    *   These sit at the root of the repository.
    *   The mobile and web apps fetch these exact files.
*   **General Files**: `general/` folder contains other lottie files ready to be used for other places in the app. This folder does not have to do with any automation described below and is not indexed by git.

## Automation Logic

A GitHub Actions workflow (`.github/workflows/update-lotties.yml`) runs automatically **every Monday at 00:00 UTC**, or manually via the "Actions" tab.

1.  **Determines the season** based on the current month.
2.  **Picks a random file** from that season's `top/` folder and overwrites the active `top.json`.
3.  **Picks a random file** from that season's `bottom/` folder and overwrites the active `bottom.json`.
4.  **Picks a secondary file** for web:
    *   It picks a *different* random file from the `top/` folder (to guarantee it's not the same as `top.json`).
    *   If there is only one file in the `top/` folder, it falls back to picking a random file from the `bottom/` folder.
    *   This overwrites the active `secondary.json`.
5.  **Commits and pushes** the newly selected files back to the `main` branch automatically.

## How to Manually Trigger an Update

1. Go to the **Actions** tab in this repository.
2. Select **Update Lottie Files** from the left sidebar.
3. Click **Run workflow** > **Run workflow**.