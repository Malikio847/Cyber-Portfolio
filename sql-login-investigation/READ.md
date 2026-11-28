# SQL Login Investigation

## What I did
I created a fake login table in SQLite and wrote SQL queries to find suspicious activity, like a security analyst would.

## Tools Used
- DB Browser for SQLite
- SQL

## What I found
- Query 1 found 5 failed logins.
- Query 2 found logins at odd hours (midnight to 5 AM).
- Query 3 showed the IP 203.0.113.7 had 4 failed logins in under a minute, then a successful. This was a brute force attack pattern.

## What I learned
- How to create and modify a login table in SQLite.
- How fake logins work and operate.
