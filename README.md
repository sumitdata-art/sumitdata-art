# Hi, I’m Sumit 👋

**Software testing & quality assurance** · Final-year BCA student at CSJMU · Class of 2027

I’m looking for a **Software Test Engineer internship**. I test web applications, write small Selenium scripts in Python and use SQL to check data quality. I’m especially interested in what happens when someone enters incomplete information or loses their connection midway through a task.

[LinkedIn](https://www.linkedin.com/in/sumit-shakya-267b37379/) · [QA portfolio](https://github.com/sumitdata-art/HostelCare-V2-QA-Testing) · [Live weather dashboard](https://sumitdata-art.github.io/WeatherSphere/)

## Software testing projects

### [HostelCare V2](https://github.com/sumitdata-art/HostelCare-V2-QA-Testing) · Student portal testing

I designed **28 test cases** covering sign-in, registration, mobile layouts, complaint tracking and logout. I documented the expected and observed behavior for each case.

| Scenario | What I checked |
| --- | --- |
| Missing login details | With both fields blank, the browser focused Student ID. With only an ID entered, it focused Password. |
| Complaint search | A query with no matches displayed “No matching complaints” and kept the selected sort order. |
| Incomplete report | After selecting Electrical, leaving the title blank kept the form on the same step and showed the five-character minimum. |

**Execution results** · 26 cases passed in an agent-assisted browser run. Account creation and ticket submission were blocked pending an isolated test environment. All five Selenium scripts passed when repeating selected cases.

[Test cases in Excel](https://github.com/sumitdata-art/HostelCare-V2-QA-Testing/blob/main/Test-Cases/HostelCare-Test-Cases.xlsx) · [Selenium scripts](https://github.com/sumitdata-art/HostelCare-V2-QA-Testing/tree/main/Selenium-Automation) · [Test report](https://github.com/sumitdata-art/HostelCare-V2-QA-Testing/blob/main/Test-Reports/Test-Summary.md) · [Screenshots](https://github.com/sumitdata-art/HostelCare-V2-QA-Testing/tree/main/Evidence)

### [WeatherSphere](https://github.com/sumitdata-art/WeatherSphere) · Web development and API integration

I built a weather dashboard with JavaScript and Open-Meteo. It combines hourly charts, a seven-day forecast, air quality readings and an interactive map.

- Switched from Mumbai to London and checked that the selected city changed while Mumbai stayed pinned.
- Checked temperature conversion, chart rendering and the retry option after simulating a network outage in Chrome.

[Live demo](https://sumitdata-art.github.io/WeatherSphere/) · [JavaScript source](https://github.com/sumitdata-art/WeatherSphere/blob/main/script.js)

## Data analytics

### [Customer Behavior Analysis](https://github.com/sumitdata-art/customer_behavior_analysis) · Python, SQL and Power BI

I checked **3,900 shopping records** for missing values using Pandas, then used SQL to compare purchases by category, discount, shipping method and subscription status. I built a Power BI dashboard to compare customer segments.

[Python notebook](https://github.com/sumitdata-art/customer_behavior_analysis/blob/main/customer_shopping_behavior_analysis.ipynb) · [SQL queries](https://github.com/sumitdata-art/customer_behavior_analysis/blob/main/Customer_Behavior_sql_queries.sql) · [Analysis report](https://github.com/sumitdata-art/customer_behavior_analysis/blob/main/Customer%20Shopping%20Behavior%20Analysis.pdf)

## Skills and tools

- **Manual testing** — Test case design, functional testing, regression testing, boundary value analysis and defect reporting
- **Browser automation** — Python, Selenium WebDriver, locators, explicit waits and assertions
- **API and database testing** — Postman, REST APIs, JSON, Chrome DevTools, SQL and MySQL
- **Reporting and collaboration** — Excel, Power BI, Jira, Git and GitHub

## Education

**Bachelor of Computer Applications** · Chhatrapati Shahu Ji Maharaj University, Kanpur  
2024–2027 (expected)
