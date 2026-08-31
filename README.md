# Deloitte-Australia-Data-Analytics-Job-Simulation-
 I recently participated in Deloitte's job simulation on the Forage platform, and it was incredibly useful to understand what it might be like to be part of the team at Deloitte.
-Completed a Deloitte job simulation involving data analysis and forensic technology 
-Created a data dashboard using Tableau 
-Used Excel to classify data and draw business conclusions
I solved two tasks:

#Task 1: Machine Downtime Analysis — Daikibo Industrials (Tableau)
Background

Daikibo collects telemetry from 9 machine types across 4 factories (Tokyo, Osaka, Berlin, Shenzhen), with each machine sending a status message every 10 minutes throughout May 2021. The client wanted two questions answered:

Which factory location had the most machine downtime?
Which machine type broke down most often at that location?
Approach
Imported daikibo-telemetry-data.json into Tableau, expanding all schema levels.
Created a calculated field, Unhealthy, assigning a value of 10 to every "unhealthy" status message (10 minutes of potential downtime per message, matching the 10-minute reporting interval).
Built two bar chart sheets:
Down Time per Factory — total potential downtime (SUM of Unhealthy) by factory.
Down Time per Device Type — total potential downtime by machine type.
Combined both into a single Dashboard, using the factory chart as a filter so selecting a factory bar drills the device-type chart down to that location only.
Selected the factory with the highest downtime to produce the final filtered view.
Tools

Tableau
<img width="1385" height="710" alt="Screenshot 2026-08-31 at 2 10 11 PM" src="https://github.com/user-attachments/assets/4c9f654c-2ffb-44d8-8902-3c7a9580ad38" />

Key Findings
Daikibo Factory Seiko (Osaka) had the highest potential downtime at 480 minutes, ahead of Shenzhen (420 min), Meiyo (110 min), and Berlin (20 min).
Within Factory Seiko, the LaserWelder was responsible for all 480 minutes of downtime — the single most problematic device type at that location.
Recommendation

Investigate LaserWelder units at Daikibo Factory Seiko for recurring faults — this device/location combination accounts for the largest share of downtime company-wide and is the clearest target for preventive maintenance.

#Task 2: Gender Pay Equality Classification — Daikibo Industrials
Background

Following internal complaints about gender pay inequality, Daikibo Industrials' Forensic Tech team computed an Equality Score (-100 to +100, 0 = ideal) for each job role at each factory. This task classifies those scores into three equality classes to make the data actionable for HR and leadership.

Objective

Add a 4th column, Equality class, to Equality Table.xlsx, classifying each Equality Score as:

Class	Score Range
Fair	-10 to +10
Unfair	-20 to -11, or +11 to +20
Highly Discriminative	below -20, or above +20
Approach

Used an Excel formula (nested IF + ABS) rather than a hardcoded value, so the classification recalculates automatically if scores change:

=IF(ABS(C2)<=10,"Fair",IF(ABS(C2)<=20,"Unfair","Highly Discriminative"))

Applied across all 37 job role / factory rows in the dataset (4 factories × up to 11 job roles each).

#Tools

Microsoft Excel

Files
Task_5_Equality_Table.xlsx — final output with the Equality class column added
Key Takeaway

Most roles fall into Unfair or Highly Discriminative, concentrated in senior roles (VP, Director, Sr. Manager) and Operational Support — indicating the pay gap is more pronounced at higher seniority levels and in that specific role, and warrants further investigation by HR/leadership.
