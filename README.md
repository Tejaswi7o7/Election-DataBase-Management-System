# Election-DataBase-Management-System

![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?logo=mysql&logoColor=white)
![SQL](https://img.shields.io/badge/Language-SQL-orange)

A MySQL database project that models a state-level election. It stores and links data about political parties, constituencies, candidates, voters, polling booths, votes, election officers, campaign events, and results.

---

## Table of Contents

- [Overview](#overview)
- [Database Tables](#database-tables)
- [Relationships and Constraints](#relationships-and-constraints)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Example Queries](#example-queries)
- [What This Project Covers](#what-this-project-covers)
- [Limitations](#limitations)

---

## Overview

This project shows how the main parts of an election can be stored in a relational database. Tables are connected using keys, and constraints keep the data correct and consistent.

The database stores:

- Political parties and their leaders
- Constituencies and their polling booths
- Candidates, their parties, nomination details, and phone numbers
- Voters, their personal details, and phone numbers
- Votes cast by voters at polling booths
- Election officers, who they report to, which booths they work at, and their family members
- Campaign events held by candidates, and how many people attended
- Results for each constituency, including vote totals and the winner

---

## Database Tables

The `data.sql` script creates a database called `ElectionDB` with the following tables:

| Table | Description |
|---|---|
| `PoliticalParty` | Party name, symbol, leader, founder, and headquarters |
| `Constituency` | Constituency name, area, district, number of voters, and number of booths |
| `Candidate` | Candidate name, age, party, constituency, ballot number, and nomination date |
| `CandidatePhone` | Phone numbers of candidates (a candidate can have more than one) |
| `Voter` | Voter details and constituency; voters must be at least 18 years old |
| `VoterPhone` | Phone numbers of voters (a voter can have more than one) |
| `PollingBooth` | Booth location, capacity, and booth number within the constituency |
| `Vote` | Links a voter, the candidate they voted for, and the polling booth |
| `ElectionOfficer` | Officer details, reporting manager, linked voter record, and assigned constituency |
| `OfficerBoothAssignment` | Connects officers to the polling booths they work at |
| `FamilyMember` | Family members or dependents of officers |
| `CampaignEvent` | Campaign events held by candidates in constituencies |
| `Result` | Total votes for each candidate and whether they won, by constituency |

---

## Relationships and Constraints

The tables are connected using **primary keys** and **foreign keys**. The schema also includes the following rules:

- **One-to-many:** A constituency can have many candidates and many polling booths.
- **Many-to-many:** An officer can work at many booths, and a booth can have many officers. The `OfficerBoothAssignment` table connects them.
- **One-to-one:** Each officer can have only one family-member record (`FamilyMember.officerId` is unique).
- **One vote per voter:** `Vote.voterId` is unique, so each voter can have only one vote record.
- **Minimum age:** A voter's age must be 18 or more.
- **Composite keys:** Used in `CandidatePhone`, `VoterPhone`, `OfficerBoothAssignment`, and `CampaignEvent`.
- **Unique booth numbers:** The same booth number cannot appear twice in one constituency.

---

## Project Structure

```
Election-DataBase-Management-System/
├── README.md              # Project documentation
├── Design document.pdf    # Database design document
├── data.sql               # Creates ElectionDB with a small sample dataset
└── electionData.sql       # MySQL 8.0 dump of the stateElection database
```

### SQL Files

| File | Description |
|---|---|
| `data.sql` | A complete setup script. It deletes any existing `ElectionDB` database, creates it again, builds all tables, and adds a small set of sample data. |
| `electionData.sql` | A MySQL 8.0 dump of a separate database called `stateElection`. It has its own table definitions and a larger dataset. |

> [!NOTE]
> These two files set up **different** databases. They do not contain the same data. Use the one that fits your needs.

### Design Document

[`Design document.pdf`](Design%20document.pdf) explains the database design in detail.

---

## Getting Started

### Requirements

- MySQL Server 8.0 (or a compatible version)
- MySQL command-line client, or a GUI tool such as MySQL Workbench

### 1. Clone the repository

```bash
git clone https://github.com/Sindhuu1007/Election-DataBase-Management-System.git
cd Election-DataBase-Management-System
```

### 2. Create the database

Run this command from the project folder:

```bash
mysql -u YOUR_USERNAME -p < data.sql
```

This creates the `ElectionDB` database and selects it automatically.

> [!WARNING]
> The script first deletes any existing database named `ElectionDB`. Any data already stored in it will be lost.

### 3. Check that it worked

Log in to MySQL:

```bash
mysql -u YOUR_USERNAME -p
```

Then run:

```sql
USE ElectionDB;
SHOW TABLES;
```

### Optional: Load the larger dataset

To use the separate `stateElection` database instead, run:

```bash
mysql -u YOUR_USERNAME -p < electionData.sql
```

> [!CAUTION]
> This dump creates the `stateElection` database. Read through the file before importing it into a system that has data you want to keep.

---

## Example Queries

Run these after importing `data.sql`.

**Candidates in each constituency**

```sql
SELECT
    c.constituencyName,
    CONCAT_WS(' ', ca.firstName, ca.middleName, ca.lastName) AS candidateName,
    p.partyShortName
FROM Candidate AS ca
JOIN Constituency AS c
    ON ca.constituencyId = c.constituencyId
LEFT JOIN PoliticalParty AS p
    ON ca.partyId = p.partyId
ORDER BY c.constituencyName, ca.ballotNumber;
```

**Total votes for each candidate**

```sql
SELECT
    ca.candidateId,
    CONCAT_WS(' ', ca.firstName, ca.middleName, ca.lastName) AS candidateName,
    COUNT(v.voteId) AS votesReceived
FROM Candidate AS ca
LEFT JOIN Vote AS v
    ON ca.candidateId = v.candidateId
GROUP BY ca.candidateId, ca.firstName, ca.middleName, ca.lastName
ORDER BY votesReceived DESC;
```

**Number of polling booths in each constituency**

```sql
SELECT
    c.constituencyName,
    COUNT(pb.boothId) AS boothCount
FROM Constituency AS c
LEFT JOIN PollingBooth AS pb
    ON c.constituencyId = pb.constituencyId
GROUP BY c.constituencyId, c.constituencyName
ORDER BY c.constituencyName;
```

**Campaign events and attendance**

```sql
SELECT
    eventName,
    location,
    eventDate,
    peopleAttended
FROM CampaignEvent
ORDER BY eventDate;
```

---

## What This Project Covers

- Relational database design and relationships between entities
- Primary keys, foreign keys, and referential integrity
- Composite keys and junction tables
- `UNIQUE`, `CHECK`, and `NOT NULL` constraints
- Creating tables (DDL) and working with data (DML)
- Joins, aggregation, grouping, and sorting
- Modelling real-world election data

---

## Limitations

- This repository contains only the database schema, sample data, a database dump, and a design document. There is no application or API.
- The sample data is for demonstration only. It is not real election data or an actual voter list.
- The database links each vote to a voter, but it is **not** a complete or secure voting system. A real election system would need extra security, privacy, auditing, and access control.
