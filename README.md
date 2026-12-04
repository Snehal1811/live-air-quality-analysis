India Air Quality Live Dashboard

An interactive dashboard that pulls hourly air quality data for ten Indian cities and turns it into trends, city rankings, daily patterns and plain-language findings.

Built with AI assistance (Claude). I chose the question and the metrics, tested the dashboard, reported and checked fixes (for example, city titles not updating when the city changed), and reviewed the results and wrote the interpretation below.

Live app: file:///C:/Users/LLIN/Downloads/india-aqi-dashboard%20(3).html

Dashboard overview Weekday vs weekend, limits and anomalies

Why this project

Air quality in Indian cities is usually discussed through a single AQI number for today. That hides the questions people actually need answered: how often does a city breach health limits, at what time of day is the air worst, does it change on weekends, and which days were unusually bad. This dashboard answers those with live data, so the picture stays current and anyone can check it.

Features
Live data: hourly readings from the Open-Meteo Air Quality API (CAMS model), refreshed every 10 minutes.
10 cities, 5 metrics: Delhi, Mumbai, Nashik, Pune, Kolkata, Chennai, Bengaluru, Hyderabad, Ahmedabad and Lucknow, for US AQI, PM2.5, PM10, NO₂ and ozone.
Interactive filters: city, pollutant, time window (7, 30 or 90 days) and a focus city that drives every chart and title.
KPI cards: current AQI, average PM2.5, most and least polluted city right now, and unhealthy hours.
Charts: multi-city trend, city ranking, hour-of-day pattern, weekday vs weekend, share of days above limits, and daily averages with anomalies flagged.
Key findings panel: the five main results calculated from the data, with a copy-as-text button.
Auto-generated insights, CSV export and automatic dark mode.
Method
Request hourly data for all cities in one API call (last 92 days, IST timezone).
Ignore hours that have not happened yet and skip missing readings in every average (a gap is never counted as zero).
For each day, take the mean of its hourly readings. A day needs at least 18 hourly readings to count, which excludes today and days with gaps.
Apply the calculations below to the selected window.
Question	Calculation
Share of days over a limit	Days with daily mean PM2.5 above the limit ÷ days with enough data. Limits: WHO 24-hour guideline 15 µg/m³ and India NAAQS 60 µg/m³.
Peak hour	Average PM2.5 for each hour of the day across all days and all cities.
Weekday vs weekend	Average the 10 cities per date, split into Mon-Fri and Sat-Sun, compare the means, and test the gap with a Welch t-test. Called "real" only if |t| ≥ 2 and the gap is at least 5%.
Anomaly	A city's daily PM2.5 above its own mean + 2 standard deviations for the window (sample standard deviation). Only upward spikes are flagged.
Worst and best city	Average hourly PM2.5 per city over the window.
Key findings

Window: last 90 days to [add date, e.g. 4 Dec 2026]. All figures are PM2.5 from modelled data.

Question	Result
Share of days over the limit	Delhi was above the WHO guideline on 100% of days and above India's NAAQS limit on 72% of days (90 days with enough data).
Worst and best city	Highest average PM2.5 was Delhi (84 µg/m³) and lowest was Bengaluru (22 µg/m³), a 3.7× gap.
Peak hours	PM2.5 peaks around 22:00 IST (52 µg/m³) and is lowest around 15:00 IST (34 µg/m³), averaged across cities.
Weekday vs weekend	Weekends were 2.5% lower (43 vs 44 µg/m³; 26 weekend and 64 weekday days; Welch t = -0.27). Not a meaningful difference, and weekends were higher in 5 of 10 cities.
Anomalies	35 city-days flagged across all cities, the most in Lucknow (7). Nashik had 3.
What the results show
Delhi is in a category of its own. It breached the WHO guideline every day and the national limit on most days, and its average was 3.7× Bengaluru's.
There is a clear daily cycle. A plausible explanation, which this project does not test, is a shallow night-time boundary layer trapping pollution, with evening traffic and burning adding to it.
No weekday effect. Expecting lower weekend traffic to clean the air, I found no significant difference. PM2.5 comes from many sources, and regional pollution travels between cities.
35 anomalies is plausible. A 2-standard-deviation rule flags about 2 days per city in symmetric data, but pollution has a long upper tail because it spikes during episodes.
Limitations
The data is modelled (CAMS via Open-Meteo), not measured by ground sensors, so it can differ from station readings.
The window is 90 days, so these results cover one season and should not be read as annual averages.
The weekday vs weekend test is approximate, because consecutive days of pollution are not independent.
Anomalies depend on the 2-standard-deviation convention, and the anomalies themselves slightly inflate the mean and standard deviation.
The averaged hour-of-day pattern gives more weight to more polluted cities.
AQI uses the US EPA scale, which differs from India's National AQI, so the findings use PM2.5 concentrations.
This is an analysis project, not an official warning or health advice system.
Validation status

Not yet validated against ground stations. Planned: compare modelled PM2.5 with CPCB station readings (via OpenAQ) for the same period and cities, and report bias, MAE, RMSE and correlation. See next steps.

Run locally

No installation is needed. Download index.html and open it in a browser. It needs an internet connection for the API and the Chart.js library (loaded from cdnjs).

To publish it, upload index.html to a GitHub repository and turn on GitHub Pages (Settings → Pages).

Tech stack

HTML, CSS, JavaScript, Chart.js, Open-Meteo Air Quality API.

Next steps
Validate modelled PM2.5 against CPCB ground-station data (OpenAQ) and report the error metrics.
Extend to a full year to compare seasons, such as monsoon against winter.
Reproduce the findings in SQL and Python as an independent check.
Add weather variables (wind, temperature) and test how they relate to PM2.5.
Add more cities and alerts when a city passes a limit.
