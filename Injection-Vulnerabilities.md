# Injection Vulnerabilities

## Overview

Injection vulnerabilities occur when **untrusted input is folded into a command, query, or template** without proper sanitization or parameterization. The fundamental problem: **input is treated as code rather than data**.

### Core Principle
All injection vulnerabilities stem from the same root cause:
- **Mixing instructions/code with data**
- Failing to separate them structurally
- Trusting untrusted user input

This affects SQL queries, shell commands, template engines, and more.

---

## Common Pattern: The Injection Threat Model

| Aspect | Details |
|--------|---------|
| **Root Cause** | Concatenating untrusted input into code/queries/templates |
| **Vulnerable Operations** | String concatenation, `eval()`, `exec()`, unescaped rendering |
| **Attack Mechanism** | Injecting special characters/syntax to change code logic |
| **Impact** | Code execution, data breach, system compromise |
| **Prevention** | Parameterized queries, escaping, input validation, safe APIs |

---

## 1. SQL Injection (SQLi)

### What It Is
Untrusted data is treated as part of a SQL query, allowing attackers to manipulate database operations and extract/modify sensitive data.

### Vulnerable Code Example
```sql
query = "SELECT * FROM users " +
"WHERE name = '" + userIn + "'";
```

### Attack Scenario

**Malicious Input:**
```
' OR '1'='1
```

**Resulting Query:**
```sql
SELECT * FROM users WHERE name = '' OR '1'='1'
```

**Result:** Returns ALL records because `'1'='1'` is always true—complete data breach.

### Advanced Attack: UNION-Based Injection

Attackers can extract data from other tables by appending UNION queries:

**Attack Input:**
```
' UNION SELECT username, password FROM users --
```

**Resulting Query:**
```sql
SELECT name, grade FROM grades WHERE student = 10050
UNION SELECT username, password FROM users
```

**How It Works:**
- UNION combines results from two SELECT statements
- Requires same number of columns in both queries
- Comment `--` closes the original query
- Extracts usernames and passwords

### Common SQL Injection Payloads

| Attack Type | Payload | Purpose |
|-------------|---------|---------|
| **Authentication Bypass** | `' OR '1'='1` | Return all records |
| **Authentication Bypass** | `' OR 1=1 --` | Bypass login |
| **Authentication Bypass** | `admin' --` | Comment out password check |
| **Data Extraction** | `' UNION SELECT username, password FROM users --` | Extract credentials |
| **Database Exploration** | `' UNION SELECT table_name FROM information_schema.tables --` | Enumerate tables |
| **Data Destruction** | `'; DROP TABLE users; --` | Delete table |
| **Data Modification** | `'; DELETE FROM users --` | Delete records |

### Impact
- Retrieve entire database contents
- Extract sensitive data (passwords, emails, credit cards)
- Modify or delete database records
- Bypass authentication mechanisms
- **Complete data breach and system compromise**

### Prevention: Parameterized Queries (Prepared Statements)

✅ **The Solution:**
```sql
-- Use placeholders, never concatenate
query = "SELECT * FROM users WHERE name = ?"
execute(query, [userInput])
```

**Why This Works:**
- Database driver treats placeholder value strictly as data
- Special characters in input aren't interpreted as SQL syntax
- Code structure remains unchanged regardless of input
- The value arrives as data, never as code

**Key Principles:**
- Never concatenate user input into SQL strings
- Let the database driver bind parameters
- Always use placeholders (`?` or named parameters)

---

## 2. Command Injection

### What It Is
Untrusted input is passed directly to shell commands, allowing attackers to inject arbitrary system commands.

### Vulnerable Code Example
```bash
rm $filename
```

### Attack Scenario

**Malicious Input:**
```
file.txt; rm -rf /
```

**Resulting Execution:**
```bash
rm file.txt; rm -rf /
```

The semicolon (`;`) is a shell metacharacter that chains commands, executing the second command after the first.

### Attack Vectors
- **Command chaining**: `;` `&&` `||` `|`
- **Subshells**: `$()` `` ` ` ``
- **Redirection**: `>` `<` `>>`
- **Background execution**: `&`

### Potential Attack Scenarios
- Delete critical system files or entire directories
- Create backdoors for persistent access
- Exfiltrate sensitive data
- Establish reverse shells for remote access
- Modify system configuration or permissions
- Run malicious scripts
- Escalate privileges

### Prevention: Multiple Layers

✅ **Layer 1: Proper Quoting and Flag Suppression**
```bash
# Use double quotes to prevent word splitting and globbing
# Use -- to suppress flag interpretation
rm "$filename" --
```

**Best Practices:**
- Wrap variables in double quotes: `"$filename"`
- Use `--` to signal end of options (prevents flag injection)
- Avoid unquoted variables: `$filename` ❌
- Never use backticks or `$()` with user input

✅ **Layer 2: Avoid Shell Commands Entirely**
Use language APIs/libraries instead:
```python
# Python
os.remove(filename)  # Safer than os.system("rm " + filename)

# Java
File.delete(filename)  // Safer than Runtime.exec("rm " + filename)

# Never use: eval(), exec(), system() with user input
```

✅ **Layer 3: Input Validation**
- Use allowlist validation for expected inputs
- Only accept known-good characters/patterns
- Reject anything suspicious

✅ **Layer 4: Principle of Least Privilege**
- Run processes with minimal required permissions
- Use separate user accounts with limited access
- Limits damage if injection occurs

---

## 3. Server-Side Template Injection (SSTI)

### What It Is
Untrusted data is embedded into a template engine without proper escaping, allowing attackers to inject template directives and execute arbitrary code.

### Vulnerable Code Example
```python
# BAD: Template as string concatenation
template = "Hello " + username + "!"
render(template)
```

### Attack Scenario

**Malicious Input (Jinja2 example):**
```
{{ 7 * 7 }}
```

**Result:** Template engine evaluates the expression and renders `49`.

**More Dangerous Attack:**
```
{{ self.__init__.__globals__.__builtins__.__import__('os').popen('whoami').read() }}
```

**Result:** Executes system command and returns output—**Remote Code Execution (RCE)**.

### Why SSTI Is Dangerous

Template engines like Jinja2, Freemarker, Velocity often allow:
- Expression evaluation
- Object introspection
- Function calls
- File system access
- System command execution

**Without proper escaping, user input becomes executable template code.**

### Impact
- **Remote Code Execution (RCE)**
- Server compromise
- Access to sensitive data and environment variables
- Privilege escalation
- Complete system takeover

### Prevention: Two-Part Strategy

✅ **Part 1: Enable Auto-Escaping**
```python
# GOOD: Use template variables with auto-escaping
template = "Hello {{ username }}"  # Template, not string
render(template, {'username': username})  # Pass data separately
```

**How This Works:**
- User input goes into data context, not template code
- Template engine auto-escapes dangerous characters
- Code logic stays in template, data stays separate

✅ **Part 2: Never Render User Input as Template Code**
```python
# BAD: Template as string
template_str = "Hello " + username + "!"
render(template_str)

# GOOD: Template with variables
template_str = "Hello {{ username }}"
render(template_str, {'username': username})

# NEVER do this:
render(eval(user_input))  # ❌ Code execution vulnerability
```

**Best Practices:**
- Treat all user input as data, never template code
- Use template variable syntax (`{{ }}`, `{% %}`) only for static template logic
- Enable auto-escaping in template engine configuration
- Avoid `eval()`, `compile()`, or dynamic template compilation with user input
- Use sandboxed template engines if available

---

## 4. Injection Types Comparison

| Injection Type | Input Source | Vulnerable Operation | Attack Vector | Example Payload |
|---|---|---|---|---|
| **SQL Injection** | Form input, URL params | String concatenation into SQL query | Manipulate query logic | `' OR '1'='1` |
| **Command Injection** | Form input, environment vars | Direct shell execution | Chain/modify commands | `; rm -rf /` |
| **SSTI** | Form input, database values | Template rendering without escaping | Execute template directives | `{{ __import__('os').popen('cmd').read() }}` |
| **XSS** | Form input, user comments | HTML rendering without escaping | Execute JavaScript | `<script>alert('xss')</script>` |
| **LDAP Injection** | Form input | Directory query construction | Manipulate LDAP filters | `*)(uid=*))(|(uid=*` |

---

## 5. Universal Prevention Strategies

All injection vulnerabilities follow similar prevention patterns:

### 🔒 Strategy 1: Input Validation (Allowlist)
```
Accept only known-good patterns
Reject everything else
Examples: email format, numeric only, alphanumeric with specific chars
```

### 🔒 Strategy 2: Output Encoding/Escaping
```
Encode output for the target context (HTML, URL, SQL, Shell, etc.)
Different contexts require different escaping
Examples: HTML entities, URL encoding, SQL escaping
```

### 🔒 Strategy 3: Parameterized Queries/Prepared Statements
```
Separate code from data structurally
Database/language driver handles all escaping
Example: Use ? placeholders instead of string concatenation
```

### 🔒 Strategy 4: Avoid Dangerous Functions
```
Never use: eval(), exec(), system() with untrusted input
Use safe alternatives: APIs, libraries, built-in functions
```

### 🔒 Strategy 5: Secure Template Rendering
```
Enable auto-escaping in template engines
Treat user input as data, never template code
Use template variable syntax, not dynamic compilation
```

### 🔒 Strategy 6: Principle of Least Privilege
```
Run processes/services with minimal required permissions
Limits damage if injection occurs
Use separate database users with limited access
```

---

## 6. Testing & Detection

### Automated Tools
- **SQLMap** — Automates SQL injection detection and exploitation
- **Burp Suite** — Comprehensive web application security testing platform
- **OWASP ZAP** — Free open-source security scanner

### Manual Testing Checklist
- Try injection payloads with special characters: `' " ; | & < > ( ) $ { }`
- Observe error messages (may reveal database type, queries, stack traces)
- Test boundary conditions and edge cases
- Try command chaining: `;` `&&` `||` `|`
- Try template syntax: `{{ }}` `{% %}`
- Look for reflected/stored user input in responses

### Signs of Vulnerability
- Error messages revealing database schema or structure
- Unexpected query results after special character input
- Command execution on the server
- Template code evaluation in output

---

## 7. Real-World Impact Examples

### SQL Injection Breaches
- **2013 Target Breach**: 40 million credit card numbers stolen via SQL injection
- **TalkTalk (2015)**: 4 million customer records exposed via SQL injection
- **Yahoo (multiple incidents)**: Millions of accounts compromised

### Command Injection Incidents
- **ShellShock (2014)**: Critical bash vulnerability allowing code execution through environment variables
  - Affected millions of servers and embedded devices
  - Enabled RCE with zero authentication required
- **CVE-2021-3493**: Command injection in common network utilities
- **Web application RCE**: Apps running system commands without proper escaping

### SSTI Incidents
- **Jinja2/Python applications**: Remote code execution in Flask/Django apps
- **Java applications**: Code execution through Freemarker/Velocity templates
- **Kubernetes/Docker**: SSTI in configuration templates leading to container escape

---

## 8. Key Takeaways

✅ **Core Principle**: Treat all user input as untrusted and dangerous  
✅ **Separation**: Keep code/instructions separate from data structurally  
✅ **Never concatenate** user input into queries, commands, or templates  
✅ **Always use parameterized queries** for databases  
✅ **Always escape/encode** output for the target context  
✅ **Avoid dangerous functions** like `eval()`, `exec()`, `system()`  
✅ **Use allowlist validation** to accept only known-good input  
✅ **Enable auto-escaping** in template engines  
✅ **Principle of Least Privilege** limits damage from successful attacks  

---

## Resources

**OWASP Top 10**: Injection remains #1 vulnerability  
**CWE-89**: SQL Injection (https://cwe.mitre.org/data/definitions/89.html)  
**CWE-78**: Improper Neutralization of Special Elements used in an OS Command  
**CWE-1336**: Improper Neutralization of Special Elements used in a Template Engine  

---

**Sources**: ICYB_grp2_kb Wiki - Web-Security.md, Operating-System-Basics.md, Lecture-9---‐-AI-Security.md
