# Security Automation

## Blogs etc.
* [Taking AppSec to 11](http://www.slideshare.net/mtesauro/taking-appsec-to-11-bsides-austin-2016) (2016/04)
* [Security for Continuous Integration](http://www.hugeinc.com/ideas/perspective/continuous-security) – Automated testing in a world of "evil users" (03/2015)
* [Security DevOps Maturity Model (SDOMM)](https://www.christian-schneider.net/SecurityDevOpsMaturityModel.html)

## Other Lists
* https://github.com/sbilly/awesome-security
* https://github.com/paragonie/awesome-appsec

## Harnesses / Test Runners
* [mittn](https://github.com/F-Secure/mittn) – Security test tool runner for test automation in CI.
* [gauntlt](https://github.com/gauntlt/gauntlt) – A ruggedization framework that embodies the principle "be mean to your code".
* [Mozilla Minion](https://github.com/mozilla/minion) – A security testing framework to bridge the gap between developers and security testers.
* [Jackhammer](https://github.com/olacabs/jackhammer) – DevSecQA collaboration tool to report and propagate results of security scans performed asynchronously, using the OWASP pipeline project.

## Static Code / Project Analysis
* [Jenkins dependency-check-plugin](https://github.com/jenkinsci/dependency-check-plugin) – OWASP Dependency Checker that monitors Java libraries used in an application and reports if there are any known vulnerabilities (e.g. CVEs).
* [openstack/bandit](https://github.com/openstack/bandit) – Security linter designed to find common security issues in Python code, by static AST analysis.

## Container Image / Package Scanners

### FOSS

-   [OWASP Dependency Check](https://www.owasp.org/index.php/OWASP_Dependency_Check) – A
    utility that identifies project dependencies and checks if there are
    any known, publicly disclosed, vulnerabilities. Currently Java and
    .NET are supported; additional experimental support has been added
    for Ruby, Node.js, Python, and limited support for C/C++ build
    systems (autoconf and cmake).
-   [In-Toto Framework](https://in-toto.github.io/) – A framework to
    define and secure the integrity of software supply chains.
-   [GitHub:coreos/clair](https://github.com/coreos/clair)
    – Vulnerability static analysis for containers
    -   [Announcement blog post](https://coreos.com/blog/vulnerability-analysis-for-containers/)
    -   [GitHub:arminc/clair-scanner](https://github.com/arminc/clair-scanner)
        – Integrate Clair into a CI/CD pipeline.
-   [GitHub:anchore/anchore-engine](https://github.com/anchore/anchore-engine)
    – Centralized service for inspection, analysis and certification of
    container images. The Anchore engine is provided as a Docker
    container image that can be run standalone or on an orchestration
    platform such as Kubernetes.
-   [GitHub:eliasgranderubio/dagda](https://github.com/eliasgranderubio/dagda)
    – A tool to perform static analysis of known vulnerabilities,
    trojans, viruses, malware & other malicious threats in Docker
    images/containers, and to monitor running Docker containers for
    detecting anomalous activities.
    - [GitHub:draios/falco](https://github.com/draios/falco)
-   [GitHub:OpenSCAP/container-compliance](https://github.com/OpenSCAP/container-compliance)
    – Assessing compliance of a container
-   [GitHub:docker/docker-bench-security](https://github.com/docker/docker-bench-security)
    – A script that checks for dozens of common best-practices around
    deploying Docker containers in production.
-   [GitHub:RetireJS/retire.js](https://github.com/RetireJS/retire.js)
    – Scans for the use of Javascript libraries with known vulnerabilities
-   [GitHub:openstack/bandit](https://github.com/openstack/bandit)
    – Security linter designed to find common security issues in Python
    code, by static AST analysis.
-   [python-security/pyt](https://github.com/python-security/pyt) –  A
    Static Analysis Tool for Detecting Security Vulnerabilities in
    Python Web Applications.
-   [Node Security Project](https://nodesecurity.io/opensource) –
    Utility for checking used for know vulnerabilities.
-   [vmware/tern: Open Source compliance for containers](https://github.com/vmware/tern)
    – A tool to find the metadata for packages installed in Docker containers, specifically
    the sources, versions and licenses.
-   [VulnWhisperer: Create actionable data from your Vulnerability Scans](https://github.com/austin-taylor/VulnWhisperer)
    – A vulnerability data and report aggregator. It feeds reports of
    different [Vulnerability Frameworks](https://github.com/austin-taylor/VulnWhisperer#vulnerability-frameworks)
    into an Elastic stack, for further analytics and alarming.
    -   [Security Analytics Webinar 1/30 - YouTube](https://www.youtube.com/watch?v=zrEuTtRUfNw)

### Commercial

-   [JFrog Xray](https://www.jfrog.com/xray/) – Performs universal
    component analysis, recursively scanning all layers of an
    organization’s binary packages to provide radical transparency and
    unparalleled insight into their software architecture. JFrog Xray
    works with most package formats and is fully integrated with JFrog
    Artifactory.
-   [VersionEye](https://www.versioneye.com/) – Notifies you
    about out-dated dependencies, security vulnerabilities and license
    violations in your Git repositories.
-   [Twistlock](https://www.twistlock.com/) – Container security scanning and hardening.
    -   [Docker Security Resources & Best Practices](https://www.twistlock.com/docker-security-resources/)
-   [WhiteSource](https://www.whitesourcesoftware.com/)
    – Open Source Security and License Management Solution


## (Web) Appplication Security
* [BDD Security](https://github.com/continuumsecurity/bdd-security) – Automated Security Tests for Web Applications.
* [OWASP OWTF](https://github.com/owtf/owtf) – The Offensive (Web) Testing Framework is an OWASP+PTES-focused project that unites great tools and makes pen testing more efficient.
* [OWASP ZAP](https://github.com/zaproxy/zaproxy/) – Zed Attack Proxy, an easy to use integrated penetration testing tool for finding vulnerabilities in web applications.
* [Arachni](https://github.com/Arachni/arachni) – Web Application Security Scanner Framework.
* [Prodder](https://github.com/garethr/prodder) – An opinionated test suite focused on generally applicable web application security rules.

## Network Scans