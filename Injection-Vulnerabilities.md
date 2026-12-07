# Injection Vulnerabilities - Comprehensive Guide

## Overview
Injection vulnerabilities occur when **untrusted input is folded into a command, query, or template** without proper sanitization or parameterization. The input is treated as code rather than data, allowing attackers to execute unintended operations.

---

## 1. SQL Injection (SQLi)

### What It Is
Untrusted data is treated as part of a SQL query, allowing attackers to manipulate database operations.

### Vulnerable Example
```sql
query = "SELECT * FROM users WHERE name = '" + userIn + "'";
```

### Attack Payload
```
' OR '1'='1
```

### Result Query
```sql
SELECT * FROM users WHERE name = '' OR '1'='1'
```

### Impact
- Retrieve all database records
- Extract sensitive data via UNION SELECT
- Modify or delete database records
- Complete data breach

### Prevention
✅ **Use Parameterized Queries (Prepared Statements)**
```
query = "SELECT * FROM users WHERE name = ?"
execute(query, [userInput])
```

**Key Principle**: Never concatenate user input into query strings. Use placeholders.

---

## 2. Command Injection

### What It Is
Untrusted input is passed directly to shell commands, allowing attackers to inject arbitrary system commands.

### Vulnerable Example
```bash
rm $filename
```

### Malicious Input
```
file.txt; rm -rf /
```

### Resulting Execution
```bash
rm file.txt; rm -rf /
```

The semicolon (`;`) chains commands together, executing the second command after the first.

### Attack Scenarios
- Delete critical files
- Create backdoors
- Exfiltrate data
- Establish reverse shells
- Modify system configuration

### Prevention
✅ **Use Proper Quoting and Flag Suppression**
```bash
rm "$filename" --
```

**Best Practices:**
- Use double quotes around variables: `"$filename"`
- Use `--` to suppress flag interpretation (indicates end of options)
- Avoid shell interpretation of special characters
- Use allowlist validation for expected inputs
- Never use `eval()` or similar functions with user input

**Better Alternative**: Use APIs/libraries instead of shell commands
```bash
# Instead of shell, use language APIs
os.remove(filename)  # Python
File.delete(filename)  # Java
```

---

## 3. Server-Side Template Injection (SSTI)

### What It Is
Untrusted data is embedded into a template engine without proper escaping, allowing attackers to inject template directives.

### Vulnerable Example
```python
template = "Hello " + username + "!"
render(template)
```

### Attack Payload (Jinja2 example)
```
{{ 7 * 7 }}  # or more dangerous: {{ self.__init__.__globals__.__builtins__.__import__('os').popen('whoami').read() }}
```

### Impact
- Remote Code Execution (RCE)
- Server compromise
- Access to sensitive data
- Privilege escalation

### Prevention
✅ **Auto-Escape User Input**
- Use template engines with auto-escaping enabled
- Never render user input as template code

✅ **Separate Data from Template Logic**
```python
# BAD: Template as string
template = "Hello " + username  
render(template)

# GOOD: Use template variables
template = "Hello {{ username }}"  # With auto-escape enabled
render(template, {'username': username})
```

---

## 4. Common Pattern Across All Injection Types

| Injection Type | Input Source | Vulnerable Operation | Attack Vector |
|----------------|--------------|----------------------|----------------|
| **SQL Injection** | User form input | String concatenation into SQL | `' OR '1'='1` |
| **Command Injection** | User form input | Direct shell execution | `; malicious_command` |
| **SSTI** | User form input | Template rendering without escaping | `{{ code }}` |
| **XSS (related)** | User form input | HTML rendering | `<script>alert('xss')</script>` |
| **LDAP Injection** | User form input | Directory queries | `*)(uid=*))(|(uid=*` |

---

## 5. Universal Prevention Strategies

### 🔒 Input Validation (Allowlist Approach)
```
Accept only known-good patterns
Reject everything else
```

### 🔒 Output Encoding/Escaping
```
Encode output for the target context (HTML, URL, SQL, etc.)
Different contexts need different escaping
```

### 🔒 Parameterized Queries/Prepared Statements
```
Separate code from data structurally
Database driver handles escaping
```

### 🔒 Avoid Dangerous Functions
```
Never use: eval(), exec(), system() with untrusted input
Use safe alternatives: APIs, libraries, built-in functions
```

### 🔒 Template Safety
```
Enable auto-escaping in template engines
Treat user input as data, never template code
```

### 🔒 Principle of Least Privilege
```
Run processes with minimal required permissions
Limits damage if injection occurs
```

---

## 6. Testing & Detection

### Automated Tools
- **SQLMap** - Automates SQL injection detection and exploitation
- **Burp Suite** - Web application security testing
- **OWASP ZAP** - Open-source security scanner

### Manual Testing
- Try injection payloads with special characters: `' " ; | & < > ( )`
- Look for error messages that reveal database/system information
- Test boundary conditions and format strings

---

## 7. Real-World Impact Examples

### SQL Injection
- 2013 Target breach: 40M credit card numbers stolen via SQL injection
- Many website database breaches

### Command Injection
- ShellShock (2014): Bash vulnerability allowing code execution through environment variables
- RCE in web applications running system commands

### SSTI
- Jinja2/Python applications vulnerable to code execution
- Flask/Django applications not properly escaping templates

---

## 8. Key Takeaways

✅ **Core Principle**: Treat all user input as untrusted and dangerous  
✅ **Never concatenate** user input into queries, commands, or templates  
✅ **Always use parameterized queries** for databases  
✅ **Always escape/encode** output for the target context  
✅ **Avoid dangerous functions** like eval(), exec(), system()  
✅ **Use allowlist validation** to accept only known-good input  
✅ **Enable auto-escaping** in template engines  

---

**Sources**: ICYB_grp2_kb Wiki - Web-Security.md, Operating-System-Basics.md, Lecture-9---‐-AI-Security.md
