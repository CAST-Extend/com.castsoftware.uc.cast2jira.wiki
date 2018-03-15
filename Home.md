# Overview
The CAST AIP Action Plan to Jira Jenkins plugin is designed to allow the user to export the contents of the CAST Engineering Portal (CEP) Action Plan to Jira as a bug.  The export will contain the following information:  
1.	Business Criteria
2.	Technical Criteria
3.	A description of the issue
4.	A reason for the issue 
5.	Any available references for the issue
6.	An example of what is wrong with the code
7.	An example of what is needed to correct the code
8.	An extract of the code showing where the issue can be found
When the issue is resolved and a new analysis run on the application the plugin will mark the issue as “Resolved”.   

## Target audience
This document is to be used by the CAST Delivery Specialist or onsite administrator with a working knowledge of Jenkins. 

## Summary
This document provides installation, deployment and usage instructions for the CAST SLA Plugin.  

# Release History 
| Version  | Author | Description |
| ----- | -------------------- | --------- |
| 1.0.0 | Julian Award | Initial Version |
| 1.2.0 | Nevin Kaplan | Enable plugin to work with AED |
| 1.3.2 | Nevin Kaplan | Added ability to compare latest snapshot health factor with previous production snapshot values |
|  |  |  |

# Use Cases
* Prevent the continuation of a Jenkins job when CAST Health factors do not meet specific criteria
* Prevent the continuation of a Jenkins job when user specified CAST finding are created during the most recient snapshot.  
