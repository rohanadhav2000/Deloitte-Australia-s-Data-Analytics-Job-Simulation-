# Deloitte-Australia-s-Data-Analytics-Job-Simulation-
 I recently participated in Deloitte's job simulation on the Forage platform, and it was incredibly useful to understand what it might be like to be part of the team at Deloitte.
-Completed a Deloitte job simulation involving data analysis and forensic technology 
-Created a data dashboard using Tableau 
-Used Excel to classify data and draw business conclusions
I solved two tasks:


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
