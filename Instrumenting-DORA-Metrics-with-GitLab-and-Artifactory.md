The four DORA metrics are categorized into throughput (Change lead time and Deployment frequency) and stability (Change fail percentage and Time to restore service), all of which measure software delivery performance.

In a software delivery workflow utilizing **GitLab** for source code management (SCM) and **Artifactory** for release management (artifact repository), the technical means to measure these metrics rely on instrumenting the Continuous Integration/Continuous Delivery (CI/CD) pipeline, linking version control events to deployment outcomes, and integrating comprehensive monitoring tools.

Here is a breakdown of how each metric can be measured based on the capabilities outlined in the sources.

# Throughput Metrics (Velocity)

## 1. Change Lead Time

Change Lead Time (LTC) measures the duration from when code is committed to when it is successfully running in production.

|Metric Component|Technical Source/Mechanism|Role of GitLab/Artifactory|
| :--- | :--- | :--- |
|**Start Time (Commit)**|The change is logged when a developer checks code into the main version of the codebase, ideally via a trunk-based development approach|**GitLab** acts as the definitive source of truth, logging the exact timestamp of the commit that initiates the change pipeline|
|**End Time (Successful Deployment)**|The completion of the deployment process, marked by the execution of deployment automation scripts, which confirm the successful installation and configuration of the packaged artifact in the production environment|The automated deployment process retrieves the canonical packages from **Artifactory**|
|**Measurement**|The elapsed time measured end-to-end from the commit event recorded in version control to the successful deployment log entry|This requires **instrumenting processes** to calculate the duration between the **GitLab commit timestamp** and the **deployment success timestamp** associated with the resultant artifact deployed from **Artifactory**|

## 2. Deployment Frequency

Deployment Frequency (DF) measures how often application changes are successfully deployed to production

.

||
||
|Metric Component|Technical Source/Mechanism|Role of GitLab/Artifactory|
|**Deployable Artifacts**|Artifacts (packages) are created during the Continuous Integration (CI) process and are authoritative, meaning they are used by all downstream processes|

||
||
|.|The deployment scripts download packages from an artifact repository, such as **Artifactory**|

||
||
|.|
|**Deployment Tracking**|The deployment automation process is essential, allowing deployment on demand with the push of a button|

||
||
|.|The deployment logs track the deployment actions and the specific artifact IDs (stored in **Artifactory**) sent to the production environment|

||
||
|.|
|**Measurement**|Counting the number of recorded deployments to the production environment over a specified period (e.g., daily, monthly)|

||
||
|.|Automated deployment tools track and report deployment volume, using the artifact ID from **Artifactory** to identify the unique release candidate being pushed to production|

||
||
|.|



Stability Metrics (Quality and Recovery)

3. Change Fail Percentage

Change Fail Percentage (CFR) measures the percentage of deployments to production that cause failures requiring immediate remediation (hotfix, rollback, fix forward, patch)

.

||
||
|Metric Component|Technical Source/Mechanism|Role of GitLab/Artifactory|
|**Deployment Count (Denominator)**|The total number of deployments attempted in the production environment (tracked as outlined in Deployment Frequency)|

||
||
|.|Determined by tracking deployment records linked to **Artifactory** artifacts|

||
||
|.|
|**Failure Identification (Numerator)**|Detection of degraded service (service impairment or outage) requires comprehensive **monitoring and observability**|

||
||
|.|**Monitoring and observability** tools capture service degradation, triggering an incident response system|

||
||
|.|
|**Failure Confirmation (Remediation)**|The failure event must be logged as requiring a specific remediation action (e.g., rollback or emergency fix)|

||
||
|.|The remediation action (rollback or fix forward) is often executed using the automated deployment process, drawing on artifacts identified in **Artifactory** or previous **GitLab** commits|

||
||
|.|
|**Correlation and Measurement**|Correlate detected production incidents that require remediation back to the specific deployment package (artifact) that preceded the incident|

||
||
|.|Track the relationship between successful deployment logs (artifacts from **Artifactory**) and subsequent urgent changes (**GitLab** commits/deployment events) necessary to restore service|

||
||
|.|

4. Time to Restore Service

Time to Restore Service (TTR) measures the time it takes to recover from a production incident or defect that impacts users

.

||
||
|Metric Component|Technical Source/Mechanism|Role of GitLab/Artifactory|
|**Start Time (Incident Detection)**|Incident detection is based on alerts generated by **monitoring systems** when a service incident or defect occurs|

||
||
|.|Specialized monitoring tools provide the timestamp for the initial alert, marking the beginning of the recovery time|

||
||
|.|
|**End Time (Service Restored)**|The time when the remediation deployment (hotfix, rollback, etc.) successfully executes and service stabilizes|

||
||
|.|The deployment automation tools handle the restoration, logging the completion time of the fix or rollback, using validated packages often derived from **GitLab** commits and stored in **Artifactory**|

||
||
|.|
|**Measurement**|The calculated elapsed time between the detection of the incident and the verified restoration of service|

||
||
|.|This metric gauges the effectiveness of the organization’s **recovery value stream**|

||
||
|.|

\--------------------------------------------------------------------------------

Summary of Technical Implementation Needs

Effective measurement requires treating these underlying tools and configurations as code, allowing for robust automation and auditability:

1. **Version Control (GitLab):** All production artifacts, including application code, configuration, deployment scripts, and database changes, must be stored in the version control system

.

2. **Artifact Management (Artifactory):** The CI process must create canonical, deployable packages that are stored in **Artifactory**

.

3. **Deployment Automation:** The deployment system must be fully automated, using the artifact IDs from **Artifactory**, and must log every deployment attempt, success, and the specific artifacts involved, thus serving as the core data source for Deployment Frequency and providing the end-time for Lead Time

.

4. **Monitoring & Observability:** Comprehensive monitoring must track system health, provide early (proactive) failure notifications, and capture the initiation and resolution times of incidents, which are essential inputs for Change Fail Rate and Time to Restore Servicee (Saved responses are view only) The  
 four DORA metrics are categorized into throughput (Change lead time and  
 Deployment frequency) and stability (Change fail percentage and Time to  
 restore service), all of which measure software delivery [performance.In](http://performance.In) a software delivery workflow utilizing GitLab for source code management (SCM) and Artifactory  
 for release management (artifact repository), the technical means to   
measure these metrics rely on instrumenting the Continuous   
Integration/Continuous Delivery (CI/CD) pipeline, linking version   
control events to deployment outcomes, and integrating comprehensive   
monitoring [tools.Here](http://tools.Here) is a breakdown of how each metric can be measured based on the capabilities outlined in the sources:Throughput Metrics (Velocity)1. Change Lead TimeChange Lead Time (LTC) measures the duration from when code is committed to when it is successfully running in production.Metric Component  
	  
Technical Source/Mechanism  
	  
Role of GitLab/Artifactory  
  
  
Start Time (Commit)  
	  
The  
 change is logged when a developer checks code into the main version of   
the codebase, ideally via a trunk-based development approach. This event is timestamped by the version control system.  
	  
GitLab acts as the definitive source of truth, logging the exact timestamp of the commit that initiates the change pipeline.  
  
  
End Time (Successful Deployment)  
	  
The  
 completion of the deployment process, marked by the execution of   
deployment automation scripts, which confirm the successful installation  
 and configuration of the packaged artifact in the production   
environment.  
	  
The automated deployment process retrieves the canonical packages from Artifactory. The deployment tooling must record which builds (identified via their artifact ID) are currently in each environment.  
  
  
Measurement  
	  
The elapsed time measured end-to-end from the commit event recorded in version control to the successful deployment log entry.  
	  
This requires instrumenting processes to calculate the duration between the GitLab commit timestamp and the deployment success timestamp associated with the resultant artifact deployed from Artifactory.2. Deployment FrequencyDeployment Frequency (DF) measures how often application changes are successfully deployed to production.Metric Component  
	  
Technical Source/Mechanism  
	  
Role of GitLab/Artifactory  
  
  
Deployable Artifacts  
	  
Artifacts  
 (packages) are created during the Continuous Integration (CI) process   
and are authoritative, meaning they are used by all downstream processes.  
	  
The deployment scripts download packages from an artifact repository, such as Artifactory. The frequency of new, deployable versions reaching Artifactory is a key indicator of CI effectiveness.  
  
  
Deployment Tracking  
	  
The deployment automation process is essential, allowing deployment on demand with the push of a button. Logs must be kept of all deployments executed.  
	  
The deployment logs track the deployment actions and the specific artifact IDs (stored in Artifactory) sent to the production environment.  
  
  
Measurement  
	  
Counting the number of recorded deployments to the production environment over a specified period (e.g., daily, monthly).  
	  
Automated deployment tools track and report deployment volume, using the artifact ID from Artifactory to identify the unique release candidate being pushed to production.  
\--------------------------------------------------------------------------------  
Stability Metrics (Quality and Recovery)3. Change Fail PercentageChange  
 Fail Percentage (CFR) measures the percentage of deployments to   
production that cause failures requiring immediate remediation (hotfix,   
rollback, fix forward, patch).Metric Component  
	  
Technical Source/Mechanism  
	  
Role of GitLab/Artifactory  
  
  
Deployment Count (Denominator)  
	  
The total number of deployments attempted in the production environment (tracked as outlined in Deployment Frequency).  
	  
Determined by tracking deployment records linked to Artifactory artifacts.  
  
  
Failure Identification (Numerator)  
	  
Detection of degraded service (service impairment or outage) requires comprehensive monitoring and observability. Systems should monitor predefined metrics and expose system state as experienced by customers.  
	  
Monitoring and observability tools capture service degradation, triggering an incident response system.  
  
  
Failure Confirmation (Remediation)  
	  
The failure event must be logged as requiring a specific remediation action (e.g., rollback or emergency fix). This reliance on rework serves as a proxy measure for quality.  
	  
The  
 remediation action (rollback or fix forward) is often executed using   
the automated deployment process, drawing on artifacts identified in Artifactory or previous GitLab commits.  
  
  
Correlation and Measurement  
	  
Correlate  
 detected production incidents that require remediation back to the   
specific deployment package (artifact) that preceded the incident.  
	  
Track the relationship between successful deployment logs (artifacts from Artifactory) and subsequent urgent changes (GitLab commits/deployment events) necessary to restore service.4. Time to Restore ServiceTime to Restore Service (TTR) measures the time it takes to recover from a production incident or defect that impacts users.Metric Component  
	  
Technical Source/Mechanism  
	  
Role of GitLab/Artifactory  
  
  
Start Time (Incident Detection)  
	  
Incident detection is based on alerts generated by monitoring systems when a service incident or defect occurs. Proactive failure notification systems, which alert when metrics approach failure thresholds, can speed up this detection phase.  
	  
Specialized monitoring tools provide the timestamp for the initial alert, marking the beginning of the recovery time.  
  
  
End Time (Service Restored)  
	  
The time when the remediation deployment (hotfix, rollback, etc.) successfully executes and service stabilizes. The fix path (the "recovery value stream") involves rapidly deploying urgent breakfixes.  
	  
The  
 deployment automation tools handle the restoration, logging the   
completion time of the fix or rollback, using validated packages often   
derived from GitLab commits and stored in Artifactory.  
  
  
Measurement  
	  
The calculated elapsed time between the detection of the incident and the verified restoration of service.  
	  
This metric gauges the effectiveness of the organization’s recovery value stream.  
 Fast TTR depends heavily on having comprehensive tooling and the   
ability to rapidly deploy changes (including known-good   
configurations/artifacts from Artifactory).  
\--------------------------------------------------------------------------------  
Summary of Technical Implementation NeedsEffective  
 measurement requires treating these underlying tools and configurations  
 as code, allowing for robust automation and auditability:1. Version Control (GitLab):  
 All production artifacts, including application code, configuration,   
deployment scripts, and database changes, must be stored in the version   
control system.  
 This establishes the definitive starting point for measuring Lead Time   
and ensures that all changes (including hotfixes/remediation) are   
tracked back to a source commit.2. Artifact Management (Artifactory): The CI process must create canonical, deployable packages that are stored in Artifactory.  
 The metadata associated with these artifacts (such as which commits   
they contain) is crucial for tracing deployments and calculating metrics  
 accurately.3. Deployment Automation: The deployment system must be fully automated, using the artifact IDs from Artifactory,  
 and must log every deployment attempt, success, and the specific   
artifacts involved, thus serving as the core data source for Deployment   
Frequency and providing the end-time for Lead Time.4. Monitoring & Observability:  
 Comprehensive monitoring must track system health, provide early   
(proactive) failure notifications, and capture the initiation and   
resolution times of incidents, which are essential inputs for Change   
Fail Rate and Time to Restore Service.