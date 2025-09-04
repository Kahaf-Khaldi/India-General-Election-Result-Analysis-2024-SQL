#  Indian General Election 2024 - SQL Analysis  

This project analyzes the **Indian General Election 2024 results** using SQL queries. The goal was to explore constituency-level data, alliances, and party performance to uncover meaningful insights from the dataset.  

---

## Project Objectives  
- Find the **total number of seats** across India and per state.  
- Analyze **seats won by alliances** (NDA, I.N.D.I.A, and Others).  
- Identify **top-performing parties** and their seat counts.  
- Retrieve **winning candidates, runner-ups, and margins of victory**.  
- Compare **EVM votes vs Postal votes** for specific constituencies.  
- Summarize **state-wise performance** in terms of seats, candidates, and votes.  
- Rank candidates to highlight **winners and runner-ups** in each constituency.  

---

## SQL Concepts Used  
- **Aggregate Functions** (COUNT, SUM)  
- **Joins** (INNER JOIN, multiple table joins)  
- **CASE Statements** for classifying party alliances  
- **Window Functions** (ROW_NUMBER for ranking candidates)  
- **GROUP BY & ORDER BY** for summaries  
- **CTEs (Common Table Expressions)** for complex queries  

---

##  Key Insights  
✔ Total seats available across India and state-wise distribution  
✔ NDA vs I.N.D.I.A vs Others seat comparison  
✔ State-level party performance (e.g., Maharashtra, Andhra Pradesh, Uttar Pradesh)  
✔ Top candidates with highest **EVM votes**  
✔ Winners vs Runner-ups across constituencies  
✔ Clear breakdown of **EVM vs Postal votes**  

---

## Project Structure  
- **SQL Queries** → Core analysis queries for each use case  
- **Election Dataset** → Source data tables:  
  - `constituencywise_results`  
  - `partywise_results`  
  - `statewise_results`  
  - `states`  
  - `constituencywise_details`  


