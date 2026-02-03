# VTU Internship Diary Automation Tool

**Disclaimer:** This tool is developed strictly for educational purposes to demonstrate API automation and Python scripting. It is not intended to bypass security measures, spam servers, or violate the terms of service of the target platform. Use responsibly and ensure all data submitted is accurate and verified.

## Overview
This tool automates the process of filling out daily internship diary entries on the VTU Internyet portal. Instead of manually clicking through the calendar and typing entries one by one, this tool reads a CSV file containing your logs and uploads them via the portal's API.

## Project Structure
To run this tool, ensure the following three files are in the same folder:
1. `main.exe` (The automation application)
2. `config.json` (Configuration settings like login tokens)
3. `data.csv` (Your diary entries)

---

## Step 1: Prepare Your Data (`data.csv`)
Create a CSV file named `data.csv`. The tool expects a specific structure. The headers must match exactly.

**Required CSV Headers:**
`date`, `description`, `hours`, `links`, `blockers`, `learnings`, `mood_slider`, `skill_ids`

**Example Row:**
```csv
date,description,hours,links,blockers,learnings,mood_slider,skill_ids
2025-08-25,"Orientation and Onboarding...",8,,,,"Learned company hierarchy",5,"['63']"
2025-08-26,"Worked on backend API...",8,"http://link-to-pr",,,"Learned about REST",5,"['69', '1']"

```

*Note: For `skill_ids`, ensure you use brackets and quotes like `['63']`. If you don't know the ID for a skill, submit one manually on the website and check in inspect element for skill value ID.*

---

## Step 2: Configure the Tool (`config.json`)

You need to tell the tool who you are. This requires grabbing your session cookie and internship ID from the browser.

### How to get your Credentials (The "Network Tab" Method)

1. Open Chrome or Edge and go to the VTU Internyet diary page.
2. Press **F12** (or right-click -> Inspect) to open Developer Tools.
3. Click on the **Network** tab in the Developer Tools panel.
4. **Manually fill and submit** one diary entry on the website.
5. Look for a new entry in the Network list named `store` (or `internship-diaries/store`).
6. Click on it and look at the **Headers** tab on the right.

### What to copy:

* **Cookie:** Scroll down to "Request Headers" and find `Cookie`. Copy the **entire** string (it usually starts with `_ga=` or `access_token=`).
* **Internship ID:** Click the **Payload** (or Request) tab next to Headers. Look for `internship_id` (e.g., `10133`).

### Update `config.json`:

Open `config.json` with Notepad and paste your values:

```json
{
    "url": "[https://vtuapi.internyet.in/api/v1/student/internship-diaries/store](https://vtuapi.internyet.in/api/v1/student/internship-diaries/store)",
    "cookie": "PASTE_YOUR_LONG_COOKIE_STRING_HERE",
    "internship_id": 99999,
    "csv_filename": "data.csv",
    "min_sleep": 2,
    "max_sleep": 5
}

```

---

## Step 3: Run the Automation

1. Double-click `main.exe`.
2. The console will open and verify your files.
3. It will process entries one by one, showing a ✅ for success or ❌ for failure.
4. If you see **401 Unauthorized** errors, your cookie has expired. Repeat Step 2 to get a fresh cookie.

## Troubleshooting

* **"CSV not found"**: Ensure the file is named exactly `data.csv` (not `data.csv.txt`).
* **"KeyError: internship_id"**: Check your `config.json` formatting. Ensure there are commas at the end of every line except the last one.
* **"JSONDecodeError"**: Your `data.csv` might have bad formatting in the `skill_ids` column. Ensure it looks like a list.

```

```
