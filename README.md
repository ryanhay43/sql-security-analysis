# sql-security-analysis
Project Overview

This project demonstrates the use of SQL to support cybersecurity investigations and IT operations within an organization. The focus was on analyzing login activity, identifying potential security risks, and supporting system updates through targeted data queries.

Using structured query techniques, I extracted and analyzed relevant data from organizational databases to simulate real-world security and operational scenarios.

Objectives

Investigate suspicious login behavior

Identify anomalous access patterns

Support incident response through data analysis

Enable targeted system updates across departments

Tools & Skills

SQL (Filtering, Pattern Matching, Conditional Logic)

Data Analysis for Security Use Cases

Incident Investigation Techniques

Operational Query Design

Dataset Overview

log_in_attempts

employee_id

login_time

login_date

location

success

employees

employee_id

department

office

Key Queries & Use Cases
1. After-Hours Failed Login Detection

Identified failed login attempts occurring after business hours (18:00), which may indicate unauthorized access attempts.

SELECT *
FROM log_in_attempts
WHERE login_time > '18:00'
AND success = FALSE;

Investigated login activity surrounding a suspicious event on May 9, 2022.

SELECT *
FROM log_in_attempts
WHERE login_date BETWEEN '2022-05-08' AND '2022-05-09';
3. Geographic Anomaly Detection

Detected login attempts originating outside of approved regions (Mexico).

SELECT *
FROM log_in_attempts
WHERE country NOT LIKE 'MEX%';
4. Targeted Updates – Marketing (East Building)

Identified employee devices in a specific department and location for updates.

SELECT *
FROM employees
WHERE department = 'Marketing'
AND office LIKE 'East%';
5. Department-Specific Updates (Finance & Sales)

Filtered employees requiring a different update configuration.

SELECT *
FROM employees
WHERE department IN ('Finance', 'Sales');
6. Organization-Wide Updates (Excluding IT)

Identified all non-IT employees for broader update deployment.

SELECT *
FROM employees
WHERE department <> 'Information Technology';
Key Insights

After-hours failed logins represent higher-risk access attempts

Security incidents require analysis across multiple time windows

Geographic anomalies can indicate compromised credentials

SQL enables precise targeting of users for operational tasks

Efficient filtering improves response time during investigations

Real-World Relevance

This project simulates tasks commonly performed in:

Security Operations Center (SOC) roles

IT support and system administration

Entry-level cybersecurity analyst positions

Data analyst roles focused on operational insights

What This Demonstrates

Ability to write clean, efficient SQL queries

Understanding of security-focused data analysis

Experience handling real-world data inconsistencies

Translating business/security needs into technical queries
