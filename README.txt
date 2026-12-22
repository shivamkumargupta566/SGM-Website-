SARASWATI GYAN MANDIR - SCHOOL MANAGEMENT PORTAL
================================================

This is a frontend-first HTML, CSS and JavaScript demonstration project.
Open index.html for the public school website and portal.html for the management portal.

DEMO LOGIN ACCOUNTS
-------------------
See credentials.txt for the demo usernames and passwords.

ROLE PERMISSIONS IN THIS FRONTEND DEMO
--------------------------------------
ADMIN
- Full access to all modules and all add/edit/delete, settings and backup operations.

TEACHER
- Can take attendance for the demo assigned class (Class 1).
- Can add and edit examination marks only for the demo assigned subject (Mathematics) and class.
- Can assign homework for the demo assigned class.
- Can view notices, timetable and calendar.
- Cannot manage student/teacher records, fees, salary, admissions, settings or delete records.

STUDENT
- Read-only access to attendance, examination results, homework, notices, timetable and calendar.
- The demo student account must be linked to a student record before personal information can appear.

PARENT
- Read-only access to attendance, examination results, homework, notices, timetable and calendar.
- The demo parent account must be linked to a student guardian record before the child's personal information can appear.

IMPORTANT SECURITY LIMITATION
-----------------------------
This project stores data in browser localStorage and uses demo credentials in frontend JavaScript.
Role checks in this version improve the demonstration UI but are NOT production-grade security.
A user with technical access to the browser can inspect or modify frontend code and local data.
Before real school deployment, connect a secure backend/database and enforce authentication,
role permissions, student-parent relationships, and every read/write operation on the server.
Never use the demo credentials for real accounts.

TECHNOLOGY
----------
HTML, CSS, JavaScript, Bootstrap CDN. No React.js or Node.js is required to open the frontend demo.
