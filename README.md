# Academy Performance Dashboard (Excel)

An Excel-based football academy analytics tool that combines training load monitoring, attendance tracking, match performance KPIs, and player-level reporting into a clean dashboard.

This project is designed to simulate the workflow of an Academy Analyst: tracking player availability, training load, and match output, while providing quick decision support for coaches and staff.

---

## 📌 Key Features

### 1) Training Monitoring (Training Summary)
- Attendance % tracking per player
- Total Load and Avg Load per session
- High Load Days count
- Simple Risk Flags:
  - High Load Risk
  - Rehab Watch
  - Low Attendance
  - Normal

### 2) Match Performance Tracking (Match Summary)
- Minutes, Goals, Assists
- GA (Goals + Assists)
- Per 90 metrics:
  - GA/90
  - Shots/90
- Passing and duel efficiency:
  - Pass %
  - Duels Win %

### 3) Player Profile (Auto Report Card)
- Player dropdown selection
- Auto-filled player bio (age group, position, foot, height, weight)
- Training KPIs + Risk Flag
- Match KPIs + per90 metrics
- Last 7 Training Sessions load trend chart

### 4) Dashboard View (Academy Overview)
- Squad KPIs (Total players, Avg attendance, Rehab/Load risk counts)
- Risk list table (players needing attention)
- Top 5 lists:
  - Top 5 GA/90
  - Top 5 Attendance %
  - Top 5 High Load Days

---

## 📂 Dataset Structure (Sheets)

- **Players** → player master data (bio + positions)
- **Training_Log** → session-wise training entries (Date × PlayerID)
- **Training_Summary** → attendance, load totals, risk flags
- **Match_Log** → match-by-match performance stats
- **Match_Summary** → per-player match totals + per90 metrics
- **Player_Profile** → single-player report + trend chart
- **Dashboard** → academy overview KPIs + top lists

---

## 🧠 Football Analytics Logic Used

- Load = Duration (minutes) × RPE (intensity)
- Per 90 metrics normalize output across different minutes played
- Risk flags are rule-based to simulate availability monitoring:
  - High load exposure
  - Rehab monitoring
  - Attendance drop alerts

---

## 🛠 Excel Skills Demonstrated

- Structured Tables (Table Design)
- Data Validation (Dropdowns)
- XLOOKUP (player-level reporting)
- SUMIFS / COUNTIFS (aggregation)
- FILTER (dynamic lists)
- RANK.EQ (top performer lists)
- Conditional Formatting (risk highlighting)
- Charts (training load trend)
- Dashboard design + navigation buttons

---

## 📸 Screenshots
(Add screenshots here after uploading)

- Dashboard Preview
- Player Profile Preview

---

## 🚀 Future Improvements
- Monthly player development ratings (trend tracking)
- Session planning (microcycle structure)
- Position-specific KPIs (CB vs CM vs ST)
- Injury availability tracking (days missed, return timeline)
- Power Query automation for importing new logs

---

## 👤 Author
Netritva Patel
