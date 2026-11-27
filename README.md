# week-4-penetration-testing
Hands-on penetration testing project covering authentication weaknesses, PDF retrieval, password recovery, and security assessment documentation in an authorized lab environment.

Week 4 – Penetration Testing Project

Project Overview

This project involved a hands-on penetration-testing assessment conducted in an authorized educational lab environment. The objective was to identify security weaknesses, retrieve designated PDF reports, examine their encryption, and investigate information related to the hospital.

Project Objectives

- Identify weaknesses in the web application's authentication mechanism.
- Retrieve three designated PDF laboratory reports.
- Investigate PDF encryption and password recovery.
- Examine the requested hospital-related information.
- Document findings and recommend security improvements.

Methodology and Progress

M1 – Initial Access

Status: Completed

- Identified an authentication weakness in the lab application.
- Successfully accessed the designated application.
- Retrieved three PDF laboratory reports.

M2 – Data Extraction

Status: Partially Completed

- Investigated the encryption protecting the retrieved PDF reports.
- Successfully recovered the passwords for two PDF files.
- The third PDF remains unresolved and requires further investigation.

M3 – Attack (Cracking)

Status: In Progress

The objective was to identify staff salary information and hospital shareholder details.

These details have not yet been successfully identified or verified. Further investigation is required.

M4 – Penetration Testing Report

Status: Documentation in Progress

This repository documents the work completed, current findings, limitations, and recommended security improvements.

Key Security Observations

1. Authentication weakness: The application accepted an administrative login without a password in the authorized lab.
2. Document encryption: The retrieved PDF reports contained password protection.
3. Incomplete investigation: The required staff salary and shareholder information remains outstanding.

Security Recommendations

- Enforce strong authentication for all administrative accounts.
- Reject blank and default credentials.
- Apply appropriate access controls to sensitive documents.
- Use strong document encryption and secure password management.
- Monitor authentication attempts and maintain security logs.
- Restrict access to confidential hospital information.

Project Limitations

This submission represents partial completion of the assigned project. The third PDF password and the M3 information requirements remain under investigation.

Ethical Considerations

All testing was performed within the designated educational lab environment. Confidential patient information and sensitive credentials are excluded from this public repository.

Evidence
![Screenshot 1](Screenshot%202026-11-27%20061643.png)

![Screenshot 2](Screenshot%202026-11-27%20061828.png)

![Screenshot 3](Screenshot%202026-11-27%20072345.png)

![Screenshot 4](Screenshot%202026-11-28%20062512.png)
Conclusion

This project provided practical exposure to web application authentication weaknesses, document encryption, password recovery, and vulnerability assessment.

The experience highlighted the importance of secure authentication, proper access controls, and protecting confidential information.

Further investigation will be conducted to complete the outstanding milestones.
