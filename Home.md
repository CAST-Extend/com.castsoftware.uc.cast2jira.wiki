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
### CastToJira CLI
| Version  | Author | Description |
| ----- | -------------------- | --------- |
| 1.0.0 | FME | Initial Version |
| 1.5.4 | Nevin Kaplan | Compatible with CAST 7.3.6 |
|  |  |  |

### CastToJira Jenkins Plugin
| Version  | Author | Description |
| ----- | -------------------- | --------- |
| 1.0.0 | FME | Initial Version |
| 2.11.0 | Nevin Kaplan | Allowed for more than one application |
|  |  |  |


# Use Cases
Transfer the CAST Action Plan to Jira to allow easier access by the clients development team.    

# Installation Instructions
1. Download the [CastSLA.hpi](https://github.com/CAST-Extend/com.castsoftware.uc.castSLA/blob/master/target/CastSLA.hpi) file. 
1. Login to Jenkins and go to the Manage Plugin screen (Manage Jenkins → Manager Plugins)
1. Go to the Advanced tab - Upload Plugin section
1. Click on the Choose File button and locate the CastSLA.hpi file downloaded in step 1
1. Click the Upload button
1. If requested, restart Jenkins

# Usage 
