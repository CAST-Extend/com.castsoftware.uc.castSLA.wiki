# Overview
## Target audience
This document is to be used by the CAST Delivery Specialist or onsite administrator with a working knowledge of Jenkins. 

## Summary
This document provides installation, deployment and usage instructions for the CAST SLA Plugin.  

# Application On-board Requirements
* The application must be properly on-boarded into the CAST AIP system
* At least one snapshot, for the application, must exist in the CAST Application Engineering Dashboard (AED).
* An active user account for CAST AED

# Release History 
| Version  | Author | Description |
| ----- | -------------------- | --------- |
| 1.0  | Julian Award | Initial Version |
| 1.3.2 | Nevin Kaplan | To support proactive quality - the tool will fail in the event of health factors falling between snapshots|
|  |  |  |

# Use Cases
* Prevent the continuation of a Jenkins job when CAST Health factors do not meet specific criteria
* Prevent the continuation of a Jenkins job when user specified CAST finding are created during the most recient snapshot.  

# Compatibility
* CAST AIP Release: 8.0.x or better

# Installation Instructions
1. Download the [CastSLA.hpi](https://github.com/CAST-Extend/com.castsoftware.uc.castSLA/blob/master/target/CastSLA.hpi) file. 
1. Login to Jenkins and go to the Manage Plugin screen (Manage Jenkins → Manager Plugins)
1. Go to the Advanced tab - Upload Plugin section
1. Click on the Choose File button and locate the CastSLA.hpi file downloaded in step 1
1. Click the Upload button
1. If requested, restart Jenkins

# Usage 
This plugin is designed to be used as part of the applicaion DevOps process and stops the Jenkins job in the event that specific criteria is NOT met.  It is divided into two parts, REST sevice configuration and criteria selection.  To function properly it must be configured to connect to a CAST Engineering Dashboard (AED), or Analytics Application Dashboard (AAD),  containing the application to be tested. The tool will work equaly well with either dashboard, however it is recomended that it use AED since not all snapshot are pubished to AAD. Once the dashboard url and credentials are entered the Analytics Application Dashboard dropdown will be populated.   If not test your connection and/or credentials. Selecting the Analytics Application Dashboard will Application field.  

The next step is to select the application name
![](https://github.com/CAST-Extend/com.castsoftware.uc.castSLA/blob/master/img/image2018-3-2_13-44-13.png)