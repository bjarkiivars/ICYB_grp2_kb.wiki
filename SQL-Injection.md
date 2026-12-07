# SQL Injection - Information from ICYB_grp2_kb Wiki

## Overview
SQL Injection (SQLi) is a critical web security vulnerability where untrusted user data is treated as a command rather than data, allowing attackers to manipulate SQL queries.

---

## 1. **What is SQL Injection?**

### Definition
SQL Injection occurs when user input is read as a SQL command, allowing attackers to execute arbitrary database queries.

### Core Problem
Concatenating untrusted user input directly into SQL query strings treats the input as code rather than data.

---

## 2. **Example Attack Scenario**

### Vulnerable Code
```sql
query = "SELECT * FROM users " +
"WHERE name = '" + userIn + "'";
```

### Exploitation
If an attacker provides input: `' OR '1'='1`

The resulting query becomes:
```sql
SELECT * FROM users WHERE name = '' OR '1'='1'
```

### Result
- The condition `'1'='1'` is always true
- Returns **ALL records** from the users table
- Complete data breach of user information

---

## 3. **Advanced Attack: UNION-Based Injection**

### Technique
Attackers can use UNION to combine results from multiple tables

### Example Attack
```sql
' UNION SELECT username, password FROM users --
```

### Resulting Query
```sql
SELECT name, grade FROM grades WHERE student = 10050
UNION SELECT username, password FROM users
```

### How It Works
- UNION appends the results of two SELECT statements
- Must have the same number of columns in both queries
- Can extract sensitive data from any table if column count matches
- Comment `--` closes the original query

### Impact
- Access to passwords, credentials, and other sensitive data
- Complete database compromise
- Lateral movement in the system

---

## 4. **How to Prevent SQL Injection**

### ✅ The Solution: Parameterized Queries

**Key Principles:**
- **Never concatenate** user input into SQL strings
- Use **placeholders** instead of string concatenation
- Let the database driver **bind parameters**
- Input arrives as **data**, never as **code**

### Example of Secure Code
```
// Use parameterized query with placeholder
query = "SELECT * FROM users WHERE name = ?"
// Pass userInput separately
execute(query, [userInput])
```

### Why This Works
- The database treats the placeholder value strictly as data
- Special characters in input won't be interpreted as SQL commands
- Maintains the integrity of the query structure

---

## 5. **Common Attack Payloads**

### Authentication Bypass
```sql
' OR '1'='1
' OR 1=1 --
admin' --
```

### Data Extraction
```sql
' UNION SELECT username, password FROM users --
' UNION SELECT table_name FROM information_schema.tables --
```

### Database Exploration
```sql
'; DROP TABLE users; --
' ; DELETE FROM users --
```

---

## 6. **Automated Exploitation Tools**

### SQLMap
- Automates SQL injection attacks
- Identifies vulnerable parameters
- Can automatically extract data from databases
- Used by both attackers and security testers

---

## 7. **Connection to Other Vulnerabilities**

### Prompt Injection in LLMs
- **Similarity to SQL Injection**: Both mix instructions with data
- **SQL Injection Problem**: Instructions and data are concatenated
- **Prompt Injection Problem**: "SQL injection without the fix"
  - No placeholders can separate instructions from data in LLMs
  - LLM output must be treated as untrusted user input

### Common Pattern
Both vulnerabilities stem from failure to separate:
- **Code/Instructions** from **Data**
- Example: Buffer overflow, XSS, SQL Injection all follow similar patterns

---

## 8. **Key Takeaways**

| Aspect | Details |
|--------|---------|
| **Root Cause** | Treating user input as code instead of data |
| **Attack Vector** | Manipulating SQL query logic |
| **Impact** | Full database compromise, data theft |
| **Prevention** | Parameterized queries / Prepared statements |
| **Testing Tool** | SQLMap |
| **Defense Principle** | Input validation + Parameterized queries |

---

## 9. **Review Questions from Wiki**

1. **Inadequate Input Filtering**: Why deleting `'` and `;` characters doesn't prevent SQL Injection
   - Answer: Attackers can use alternative encoding, comments, or other SQL syntax

2. **Core Attack Mechanism**: What does `' OR '1'='1` do?
   - Answer: Closes the original string condition and creates a tautology that's always true

3. **Prevention Methods**: What's the best way to prevent SQL Injection?
   - Answer: Use parameterized queries/prepared statements

---

**Source**: ICYB_grp2_kb Wiki - Web-Security.md and Lecture-9---‐-AI-Security.md
