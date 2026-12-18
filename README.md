# 📊 EdTech Analysis Dashboard (Power BI)

An interactive **Power BI** dashboard that analyses **2,693 online courses** to find which categories, course types, languages, skills and instructors attract the most learners. The repo also includes a Python notebook that prototypes KPI charts, and a report on how AI tools were used to build the project.

---

## 📁 What's in This Repository

```text
Analysis_Dashboard/
│
├── EdTech Analysis.pbix      # Main Power BI dashboard (data is already loaded inside)
├── Analysis_charts.ipynb     # Python notebook: KPI chart prototypes with Plotly
├── AI Usage Report.docx      # How AI tools (ChatGPT, Copilot, v0.dev) were used
└── README.md                 # This file
```

| File | What it is | Open it with |
|---|---|---|
| `EdTech Analysis.pbix` | The finished dashboard, built on the online-courses dataset | Power BI Desktop |
| `Analysis_charts.ipynb` | A quick prototype of a KPI dashboard (Revenue, Users, Conversions, Growth %) using **randomly generated sample data** | Google Colab / Jupyter |
| `AI Usage Report.docx` | Which AI tools were used, the prompts, and the AI vs. manual work split (~60% / 40%) | Microsoft Word / Google Docs |

---

## 📚 Dataset

The dashboard uses an **Online Courses** dataset (`Online_courses.csv`) of courses from online learning platforms. The data is **already stored inside the `.pbix` file**, so you don't need the CSV just to view the dashboard.

| Fact | Value |
|---|---|
| Courses | 2,693 |
| Categories | 11 (Business, Computer Science, Data Science, Health, IT, and more) |
| Course types | Course (2,307), Specialization (382), Professional Certificate (4) |
| Languages | 7 (about 97% of the courses are in English) |

**Columns used:** Course id, Title, Short Intro, Category, Sub-Category, Course Type, Language, Skills, Rating, Number of viewers, Subtitle language count, Instructors, Duration in Hours, Count of Skills Provided.

---

## ⚙️ How It Works

### 1. Data preparation (Power Query)
The CSV is loaded into Power BI and cleaned in Power Query into two tables:

- **`Online_courses`**: one row per course, with category, language, skills, rating, viewers, duration and subtitle count.
- **`Teacher`**: course id, category, sub-category, rating and instructor name, used for instructor analysis.

### 2. Data model
The two tables are linked by **`Course id`** (Teacher → Online_courses, many-to-one), so filtering one table also filters the other.

### 3. DAX measures
| Measure | What it calculates |
|---|---|
| `Rank_category_by_avg_views` | Average viewers per category, shown **only for the top 5 categories** (the rest are left blank) |
| `Instructor_rating` | Average rating per instructor, shown **only for the top 3 instructors** |

```DAX
Rank_category_by_avg_views =
IF(
    RANKX(ALL(Online_courses[Category]), CALCULATE(AVERAGE(Online_courses[Number of viewers]))) < 6,
    CALCULATE(AVERAGE(Online_courses[Number of viewers])),
    BLANK()
)

Instructor_rating =
IF(
    RANKX(ALL(Teacher[Instructors]), CALCULATE(AVERAGE(Teacher[Rating]))) <= 3,
    CALCULATE(AVERAGE(Teacher[Rating])),
    BLANK()
)
```

### 4. Dashboard visuals
The report page **"ONLINE COURSES ANALYSIS"** contains:

| Visual | Question it answers |
|---|---|
| 🔘 **Category slicer** | Filter the whole page by course category |
| 🔘 **Sub-Category slicer** | Filter by sub-category |
| 📊 **Courses as per Languages and Sub-Category** (column chart) | Which sub-categories and languages get the most viewers? |
| 📊 **Course Type Popularity** (bar chart) | Courses vs. Specializations vs. Professional Certificates |
| ☁️ **Demanding Skills** (word cloud) | Which skills are taught most often? |
| 🥧 **Count of Course ID by Language** (pie chart) | How courses are split across languages |
| 📋 **Top categories by average views** (matrix) | Top 5 categories (and their languages) by average viewers |
| 📈 **Number of viewers as per Subtitles** (line chart) | Do more subtitle languages bring more viewers? |
| 📈 **Viewership on the basis of Lecture duration** (line chart) | How course length relates to viewership |
| 📊 **Instructor Rating of Instructors** (column chart) | The 3 highest-rated instructors |

---

## 🚀 How to Run / Use

### A. Open the Power BI dashboard

1. **Install Power BI Desktop** (free, Windows only) from the [Microsoft Store](https://apps.microsoft.com/detail/9ntxr16hnw1t) or the [Power BI download page](https://www.microsoft.com/power-platform/products/power-bi/desktop).
2. **Download the repo:**
   ```bash
   git clone https://github.com/PrajeetDesai/Analysis_Dashboard.git
   ```
   Or click **Code → Download ZIP** on GitHub and extract it.
3. **Open `EdTech Analysis.pbix`** in Power BI Desktop.
4. **Explore:**
   - Click a value in the **Category** or **Sub-Category** slicer to filter every chart.
   - Click a bar or pie slice to cross-filter the other visuals.
   - Hover over any chart to see exact values in tooltips.
   - Press **Ctrl + click** to select several values at once.

> 💡 **On Mac or Linux?** Power BI Desktop only runs on Windows. You can upload the `.pbix` to the [Power BI Service](https://app.powerbi.com) (free account) and view it in your browser instead.

#### Refreshing the data (optional)
The data is already in the file, so **you only need this if you want to reload it from the CSV**:

1. Get `Online_courses.csv` and save it on your computer.
2. In Power BI Desktop go to **Home → Transform data → Data source settings**.
3. Select the old path (`C:\Users\...\Online_courses.csv`), click **Change Source…**, and browse to your copy.
4. Click **Close & Apply**, then **Refresh**.

### B. Run the Python notebook

**Google Colab (easiest, nothing to install):**
1. Open [Analysis_charts.ipynb in Colab](https://colab.research.google.com/github/PrajeetDesai/Analysis_Dashboard/blob/main/Analysis_charts.ipynb).
2. Click **Runtime → Run all**.

**Locally:**
```bash
pip install pandas numpy plotly jupyter
jupyter notebook Analysis_charts.ipynb
```
Then run the cells from top to bottom.

**What the notebook does:**
1. Generates 30 days of **random sample data** (Revenue, Users, Conversions) and calculates daily **Growth %**.
2. Plots a **Daily Revenue Trend** line chart.
3. Plots a **Conversions per Day** bar chart.
4. Plots a **Conversion Share by Channel** pie chart (Organic, Paid, Referral, Social).
5. Shows the 10 most recent days in a table.

> ⚠️ The numbers are random (`np.random`), so they change every run and **do not come from the courses dataset**. The notebook is a prototype of the KPI layout, not an analysis of real data.

---

## 🔍 Key Insights from the Data

- **Business** is the largest category (871 courses), followed by **Computer Science** (434) and **Data Science** (421).
- **English dominates**: about 97% of courses are in English, so there's room for more non-English content.
- Most offerings are **single courses** (2,307). Specializations (382) and Professional Certificates (4) are much rarer.
- The subtitle and duration charts show how **accessibility** and **course length** relate to viewership.

---

## 🛠️ Tools & Technologies

- **Power BI Desktop**: Power Query, data modelling, DAX, custom visuals (Word Cloud)
- **Python**: Pandas, NumPy, Plotly
- **Google Colab / Jupyter Notebook**
- **AI assistance**: ChatGPT, GitHub Copilot, v0.dev (see `AI Usage Report.docx`)

---

## 👤 Author

**Prajeet G Desai** · GitHub: [@PrajeetDesai](https://github.com/PrajeetDesai)

If you found this useful, consider giving the repo a ⭐!
