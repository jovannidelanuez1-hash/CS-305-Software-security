CS-305 Portfolio – Artemis Financial Vulnerability Assessment Reflection

1. Client and Software Requirements

My client was Artemis Financial, a financial consulting company that wanted to improve the security of its existing software application. The company needed assistance identifying vulnerabilities in its RESTful web application and protecting sensitive personal and financial information. Its requirements included secure communications, protection against external threats, reliable application functionality, and updated software components that followed modern security practices.

2. Identifying Vulnerabilities and the Importance of Secure Coding

One thing I did well was carefully reviewing the existing Java source code and identifying security weaknesses that could potentially expose the application to attacks. I identified nine findings during my manual review, including hardcoded database credentials, database connections that were not properly closed, exposed exception information, missing authentication and authorization controls, insufficient input validation, and weaknesses in account-balance handling and encapsulation.

I also used OWASP Dependency-Check to identify known vulnerabilities in third-party components. One important finding was CVE-2022-27772, which affected the Spring Boot version identified in the supplied scan evidence.

Secure coding is important because it helps prevent unauthorized access, protects sensitive information, and reduces the risk of security breaches. Software security adds value to a company by protecting its reputation, maintaining customer trust, reducing financial risks, and supporting reliable business operations.

3. Challenging and Helpful Parts of the Vulnerability Assessment

The most challenging part of the vulnerability assessment was identifying weaknesses that were not immediately obvious when reviewing the source code. Understanding how individual coding practices could create security risks required careful analysis.

The most helpful part was learning how to combine manual code reviews with automated static testing. Reviewing files such as DocData.java, CRUDController.java, customer.java, and myDateTime.java helped me understand how vulnerabilities can exist in different parts of an application. Dependency-Check also helped me recognize the importance of monitoring outdated third-party libraries.

4. Increasing Layers of Security

I recommended multiple layers of security to protect Artemis Financial. These included removing hardcoded credentials, using secure secret storage, implementing authentication and role-based authorization, validating user input, improving exception handling, properly managing database connections, and updating vulnerable dependencies.

I also recommended strengthening encryption and secure communications through properly configured HTTPS and TLS.

In future projects, I would continue using OWASP Dependency-Check, manual code reviews, OWASP secure coding guidelines, and the National Vulnerability Database. I would prioritize vulnerabilities according to their severity, likelihood of exploitation, and potential impact before selecting mitigation techniques.

5. Ensuring Functionality and Security

I used Eclipse and Java to examine the application and review its functionality. I also used Maven and OWASP Dependency-Check to identify known vulnerabilities in third-party dependencies. Combining application testing with security reviews helped me understand that software must be both functional and secure.

When making security improvements, I would rerun application tests and dependency scans to determine whether changes introduced new problems or vulnerabilities. An important lesson from my assessment was that scan results must match the exact project being evaluated. My supplied Dependency-Check screenshot identified Spring Boot 2.2.7.RELEASE, while the Project One ZIP contained Spring Boot 2.2.4.RELEASE. I documented this discrepancy rather than assuming the scan represented the exact supplied code base. A fresh scan of the correct project is necessary to verify its dependency status.

6. Helpful Resources, Tools, and Coding Practices

Several tools and resources were helpful throughout this project, including:

Eclipse IDE for Java development.

Java for reviewing and understanding application code.

Maven for project and dependency management.

OWASP Dependency-Check for identifying vulnerable dependencies.

OWASP Secure Coding Practices for understanding secure development techniques.

National Vulnerability Database for researching known vulnerabilities.

Java security documentation for understanding secure programming practices.

I also learned the importance of avoiding hardcoded credentials, validating input, implementing appropriate access controls, handling exceptions securely, updating dependencies, and protecting sensitive information through encryption.

These resources and practices will be useful in future programming assignments and professional software development projects.

7. Skills and Experience to Share With Future Employers

I would include my completed Artemis Financial Vulnerability Assessment Report in my professional GitHub portfolio because it demonstrates my ability to identify, analyze, and document software security vulnerabilities.

This project showcases my experience with Java, Eclipse, Maven, automated dependency scanning, manual code reviews, vulnerability research, and secure software development practices.

I would also highlight my ability to recognize security risks, evaluate vulnerability severity, and recommend practical mitigation strategies. These skills demonstrate my understanding of cybersecurity and my ability to approach software development with security in mind.
