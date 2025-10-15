# Stream-Verse-SQL-Data-Analysis
A complete SQL project on Stream-Verse, a simulated streaming platform database. Includes database schema creation, data insertion, and 10 advanced SQL challenges showcasing joins, subqueries, aggregation, and filtering techniques.
# 🎬 StreamVerse SQL Project

This project showcases the design and analysis of a simulated streaming platform database called **StreamVerse**.  
It includes database creation, data insertion, and ten analytical SQL challenges focused on user activity, content performance, and producer insights.

---

## 🗂️ Project Summary

The project demonstrates:
- SQL **database schema creation** (Users, Producers, Content, Watch_History)
- Use of **primary and foreign keys** to maintain referential integrity
- Complex **analytical queries** using:
  - `JOIN` (INNER, LEFT, RIGHT)
  - `GROUP BY`, `HAVING`
  - **Correlated and non-correlated subqueries**
  - **Aggregate functions** (`SUM`, `AVG`, `COUNT`)

---

## ⚙️ Example Database Setup
```sql
CREATE DATABASE StreamVerse;
USE StreamVerse;

CREATE TABLE Users (...);
CREATE TABLE Producers (...);
CREATE TABLE Content (...);
CREATE TABLE Watch_History (...);
🧠 Highlight Queries
Some example queries from the project include:

sql
Copy code
-- Top 3 most popular genres by total watch time
SELECT TOP 3 c.Genre, SUM(Watch_Time_Minutes) AS Total_WatchTimeMinutes
FROM Content c 
INNER JOIN Watch_History w ON c.Content_ID = w.Content_ID
GROUP BY c.Genre
ORDER BY Total_WatchTimeMinutes DESC;

-- Users with no watch history
SELECT u.User_ID, u.Region, u.Join_Date
FROM Users u
LEFT JOIN Watch_History w ON u.User_ID = w.User_ID
WHERE w.Watch_ID IS NULL;

-- Average duration of content watched by Premium users
SELECT AVG(c.Duration_Minutes) AS Average_Duration
FROM Users u 
INNER JOIN Watch_History w ON u.User_ID = w.User_ID
INNER JOIN Content c ON w.Content_ID = c.Content_ID
WHERE u.Subscription_Tier = 'Premium';

📊 Dashboard & Visuals
Below are screenshots showing query results and dashboard visualizations from the analysis:

<img width="1226" height="729" alt="image" src="https://github.com/user-attachments/assets/c81fd5a9-bd9b-4751-8f01-3f358625c65e" />
<img width="1397" height="746" alt="image" src="https://github.com/user-attachments/assets/ada5d731-2774-4a9e-9f15-82d6b12e7356" />
<img width="1422" height="740" alt="image" src="https://github.com/user-attachments/assets/4bd469c6-3a47-40a8-a041-37f71b7fa43d" />
<img width="1328" height="611" alt="image" src="https://github.com/user-attachments/assets/b9da2cad-0443-4cee-95fe-a70b428e2333" />
<img width="1409" height="536" alt="image" src="https://github.com/user-attachments/assets/364d03f3-d6c6-4eed-8ebb-54b14e8aec38" />
<img width="1395" height="650" alt="image" src="https://github.com/user-attachments/assets/7645d4f9-5463-4bdc-8f3b-660512fe7be9" />
<img width="1458" height="589" alt="image" src="https://github.com/user-attachments/assets/2ede24f9-a409-419b-a96c-3057b1bc04ec" />
<img width="1312" height="662" alt="image" src="https://github.com/user-attachments/assets/4ac4aab9-f8e9-42f4-9053-ec5c4ae14566" />


🧩 Key Learnings
Creating and managing relational databases

Writing complex SQL queries to extract insights

Applying subqueries, filtering, and joins effectively

Presenting SQL analytics in PowerPoint dashboards

👤 Author
Samuel Enemona Salifu
📍 Data Analyst | SQL Enthusiast
💼 LinkedIn | ✉️ www.linkedin.com/in/samuel-enemona-salifu

📄 License
This project is open-source and available under the MIT License.
