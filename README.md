# CS-305 Software Security Portfolio

**Charles "Eddie" Richardson** · Southern New Hampshire University · CS-305 Software Security

## Artifact

**[CS305_Project_Two_Practices_for_Secure_Software.docx](CS305_Project_Two_Practices_for_Secure_Software.docx)**: the Practices for Secure Software Report for Artemis Financial. It documents refactoring a Spring Boot web application to add a SHA-256 checksum service and HTTPS with a self-signed certificate, then verifying the changes with static dependency testing and manual functional testing.

## Reflection

### Who was the client, and what did they need?

Artemis Financial is a consulting company that builds individualized financial plans covering savings, retirement, investments, and insurance. It wanted to modernize its RESTful web application and protect its customers' financial data from external threats. In Project One, I performed a vulnerability assessment of its code base. In Project Two, Artemis asked for secure communications: a checksum to verify that transferred data arrives unchanged, and encrypted connections over HTTPS.

### What did I do well, and why does secure coding matter?

I did well at tying each vulnerability to where it lives and why it matters. My Project One assessment listed eleven findings with the exact class and line numbers, such as database credentials hard-coded as "root" and an endpoint that accepted any request with no authentication, and every finding had a matching fix. I also looked past the obvious: I flagged an outdated cryptography library and an unrestricted file-upload setting that were in configuration files, not in the Java code. Secure coding matters because the developer is the cheapest and earliest place to stop a vulnerability. For a company like Artemis, a breach means regulatory penalties under the FTC Safeguards Rule, legal costs, and lost customer trust, and trust is the core of a financial consulting business. Security protects the company's reputation, not just its data.

### What was challenging or helpful?

The most challenging part was the static testing. The dependency-check plug-in version in the course code bases failed because NIST had retired the data feeds it relied on, so I had to upgrade the plug-in, get an NVD API key, and supply it safely through an environment variable instead of writing it in the project files. Interpreting the results was also harder than I expected: a single Spring Boot application inherited more than 250 known vulnerabilities from its libraries. Learning to separate real risks from false positives, which I practiced by writing a suppression file with a documented reason for each entry, was one of the most useful skills I took from the course.

### How did I add layers of security, and how will I assess vulnerabilities in the future?

I added security in layers so no single control had to be perfect: TLS encryption for data in transit, a SHA-256 checksum to verify integrity, a certificate to identify the server, GET-only routes, generic error messages that do not leak internal details, and static and manual testing to verify all of it. In the future, I will start with the vulnerability assessment process flow diagram to decide which areas of security apply, review the code manually against the OWASP and Oracle secure coding guidelines, and run OWASP Dependency-Check in every build. To choose mitigations, I will prioritize by severity, starting with anything on the CISA Known Exploited Vulnerabilities list, and check whether a finding actually applies to how the application uses the library.

### How did I make sure the code was functional and secure?

I tested iteratively. When the application would not compile, I matched the Java compiler version to what the project's Spring version supports. When the /hash route returned 404 Not Found, I turned on Spring's route-mapping log, which showed the controller was never registered; I moved it into its own class and confirmed the route was mapped before retesting. I verified that the checksum in the browser matched the expected SHA-256 value for my data string, and I confirmed in the browser's certificate viewer that the HTTPS connection was using the certificate I generated. After refactoring, I re-ran the dependency check. Because my checksum code used only Java's built-in MessageDigest and added no new libraries, the report showed no new vulnerabilities from my changes.

### What resources, tools, and practices will help me in the future?

- **OWASP Dependency-Check** with the Maven plug-in, and suppression files for documented false positives
- **The National Vulnerability Database** and the **CISA Known Exploited Vulnerabilities** list for researching and prioritizing CVEs
- **Java Keytool** for generating key pairs and certificates
- **Oracle's Secure Coding Guidelines for Java SE** and the **OWASP Secure Coding Practices** guide
- Practices: keeping secrets out of source code, using NIST-approved algorithms such as SHA-256 and AES, returning generic error messages, and reading logs to diagnose problems instead of guessing

### What would I show future employers?

I would show the Practices for Secure Software Report as evidence that I can take an existing application, add secure communications, and prove that the changes work without introducing new vulnerabilities. It shows hands-on Java and Spring Boot work, cryptography, certificate management, static analysis, and troubleshooting, including how I diagnosed and fixed a broken route. Together with my Project One vulnerability assessment, it shows I can both find security problems and fix them, which is the skill set a secure software developer needs.

---

*I used Claude (Anthropic) to help organize this reflection and reviewed all content for accuracy.*
