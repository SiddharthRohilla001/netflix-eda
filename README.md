# netflix-eda
📌 Netflix Data Analysis
📖 Overview

This project performs Exploratory Data Analysis (EDA) on a Netflix dataset consisting of 8,790 records. The analysis highlights trends in content distribution, genres, ratings, durations, and correlations.

The dataset includes attributes such as:

show_id

type (Movie/TV Show)

title

director

country

date_added

release_year

rating

duration

listed_in (Genres)

🔍 Key Insights

Movies vs TV Shows:

Movies: 6,126

TV Shows: 2,664

Netflix has more Movies (70%) compared to TV Shows.

Top 3 Content Producing Countries:

United States (3,240)

India (1,057)

United Kingdom (638)

Genres:

Most common: International Movies, Dramas, Comedies.

Ratings:

Dominated by TV-MA, showing Netflix targets mature audiences.

Movie Durations:

Average duration: 90–120 minutes.

📊 Visualizations

The analysis includes:

Countplot of Movies vs TV Shows.

Bar chart of Top 10 Countries.

Histogram of Release Years.

Barplot of Top 10 Genres.

Rating distribution.

Movie duration distribution & boxplots.

Heatmap of correlations.

🛠️ Tools & Libraries

Python 🐍

Pandas – Data manipulation

Matplotlib & Seaborn – Data visualization

Scikit-learn – Label encoding & preprocessing

ReportLab – PDF report generation

📂 Files

netflix_analysis_report.pdf → Final report in PDF format.

latest D.A file.pdf → Source data analysis file.

README.md → Project documentation.

🚀 How to Run

Clone this repository or download the files.

Install required Python libraries:

pip install pandas matplotlib seaborn scikit-learn reportlab


Run the Jupyter Notebook / Colab file for analysis.

View the generated PDF report.

✅ Conclusion

Netflix has a larger share of movies than TV shows.

Content is dominated by USA and India.

Netflix focuses heavily on mature-rated content (TV-MA).

Most movies are in the 90–120 minute range.
