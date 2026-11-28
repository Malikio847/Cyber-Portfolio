# SQL Login Investigation

## What I did
-I created a fake login table in SQLite and wrote SQL queries to find suspicious activity, like a security analyst would.
-Here is the three queries I created:

---

SELECT * FROM logins WHERE status = 'failed';

SELECT * FROM logins WHERE time(login_time) BETWEEN '00:00:00' AND '05:00:00';

SELECT ip_address, COUNT(*) AS failed_count FROM logins WHERE status = 'failed' GROUP BY ip_address;

---

## Tools Used
- DB Browser for SQLite
- SQL

## What I found
- Query 1 found 5 failed logins.
- <img width="1920" height="1020" alt="Query 1" src="https://github.com/user-attachments/assets/fe15b4dd-3fb4-4eed-8cf0-52c27ed0e01d" />

- Query 2 found logins at odd hours (midnight to 5 AM).
- <img width="1920" height="1020" alt="Query 2" src="https://github.com/user-attachments/assets/d190d051-3059-41a1-afca-e2b74505d8a4" />

- Query 3 showed the IP 203.0.113.7 had 4 failed logins in under a minute, then a successful. This was a brute force attack pattern.
- <img width="1920" height="1020" alt="Query 3" src="https://github.com/user-attachments/assets/e2cfcbdb-df0f-4327-83df-906213a7333c" />


## What I learned
- How to create and modify a login table in SQLite.
- How fake logins work and operate.
- A brute force can come in many ways such as mutiple logins on one IP address in a short-span of time.
- SQL can be very useful for filtering and breaking down the failed attepts while counting them.
