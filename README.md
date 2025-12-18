# Secure Software Development Project - Fall 2025
## Full-Spectrum Web App Hardening

This project demonstrates the process of identifying, analyzing, fixing, and monitoring vulnerabilities in a Node.js Express application.

### 1. Installation & Run
To run this project locally:

```bash
# Clone the repository
git clone <your-repo-link>
cd vuln-node.js-express.js-app

# Install dependencies
npm install

# Run the application
npm run dev

The server will start on: http://localhost:5000


2. DAST Scanning (OWASP ZAP)

   Automated scanning was performed using OWASP ZAP.
       Target: http://localhost:5000
       Approach: Automated Scan + Manual exploration via Postman.
   
3. SAST Scanning (Semgrep)

   Static analysis was performed to find code-level vulnerabilities.
   
   Command to run Semgrep with base rules:
   semgrep --config "p/javascript" --config "p/nodejs" --config "p/security-audit" .

   Command to run Semgrep with CUSTOM rules (Created for this project):
   semgrep --config semgrep-rules/ .
   
   
4. Vulnerabilities Fixed

We successfully identified and patched 8 vulnerabilities, including:
     1- SQL Injection (Parameterized queries applied).
     2- RCE (Input validation & removal of execSync).
     3- Hardcoded Secrets (Moved to environment variables).
     4- Reflected XSS (Context-aware escaping & template engine fixing).
     5- Authentication Bypass (Logic correction).
     6- Path Traversal.
     7- IDOR.
     8- SSRF.


5. Custom Rules

Check the semgrep-rules/ directory for custom YAML rules created to detect:
      SQL Injection via concatenation.
      Remote Code Execution (RCE).
      Hardcoded JWT Secrets.



