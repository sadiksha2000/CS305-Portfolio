# Artemis Financial Security Portfolio Artifact

## Reflection

**Client and software requirements**

My client was Artemis Financial, a consulting company that develops individualized financial plans for customers, covering savings, retirement, investments, and insurance. As part of its modernization efforts, Artemis Financial wanted to strengthen the security of its RESTful web application and asked for a vulnerability assessment, followed by refactored code that added secure communication mechanisms, including data checksums and HTTPS, to protect its clients' sensitive financial information.

**What went well, and the importance of secure coding**

I did well identifying vulnerabilities that were easy to overlook on the surface but had serious real-world impact, such as hardcoded database credentials, a cryptography library that was over a decade old, and classes that exposed sensitive fields without any access control. Coding securely matters because a single overlooked vulnerability, like a hardcoded password or an outdated library, can expose an entire application and the sensitive data it holds. Software security adds real value to a company's overall well-being by protecting client trust, avoiding costly breaches and legal liability, and supporting a company's reputation as a business that customers and partners can rely on.

**Challenging and helpful parts of the assessment**

The most challenging part was manually reviewing the code base to identify vulnerabilities that were not immediately obvious, since it required looking past whether the code simply ran and instead asking how each piece could be misused or exploited. The most helpful part was running the OWASP Dependency-Check tool, since it provided a clear, evidence-based list of known vulnerabilities in third-party libraries that would have been extremely difficult to catch through manual review alone.

**Increasing layers of security and future vulnerability assessment**

I increased the application's layers of security by adding a SHA-256 checksum to verify data integrity, generating a self-signed certificate to enable HTTPS, and recommending an appropriate AES-256 encryption cipher for protecting data. In the future, I would continue using a combination of manual code review, guided by an established framework such as the vulnerability assessment process flow diagram, and an automated static analysis tool like OWASP Dependency-Check to decide which mitigation techniques are appropriate, since manual review and automated scanning each catch different categories of issues.

**Verifying functionality and security after refactoring**

After refactoring the code, I ran the application to confirm it compiled and executed without errors, then manually tested the new functionality by connecting to the running server over HTTPS and confirming the checksum endpoint returned the correct data. To check for newly introduced vulnerabilities, I ran the OWASP Dependency-Check tool again on the refactored code and compared the results to the original scan, confirming that no new vulnerable dependencies had been introduced by the changes.

**Resources, tools, and practices for future use**

The OWASP Dependency-Check Maven plug-in, the Java Keytool for generating certificates, and Java's built-in java.security.MessageDigest API for hashing are all tools I expect to use again. Beyond the tools themselves, the broader practice of testing early and often, running static analysis both before and after making changes, is something I plan to carry into future projects, since it turns security testing into a continuous habit rather than a one-time check at the end.

**What to show future employers**

From this project, I could show future employers the completed vulnerability assessment and practices for secure software reports, which demonstrate my ability to manually identify security vulnerabilities in a real code base, interpret and act on results from an industry-standard static analysis tool, and implement concrete security improvements such as data integrity verification, encryption recommendations, and HTTPS configuration, all skills directly relevant to a secure software development role.
