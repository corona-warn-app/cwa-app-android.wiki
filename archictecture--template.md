# Architecture CWA Mobile Client - iOS / Android

 

This document outlines the architecture of the CWA mobile client. It not neccessarily reflects the current implementation status in this repository, as development is ongoing.

 

## Overview
The Corona Warn App Client ("CWA-Client") is a native mobile phone application developed for the mobile platforms iOS and Android. The CWA-Client is embedded into the overall Corona Warn App EcoSystem. (For details please refer to the [Solution Architecture Overview](https://github.com/corona-warn-app/cwa-documentation/blob/master/solution_architecture.md))

 

Key functionality of the CWA-Client is devided into the following pillars:
1. Expuosure Tracing Management

 

The reliable activation as well as configuration management of the Exposure Tracing. on the mobile Client using the native implemenations of the Exposure Notification Frameworks of [Google](Link) and [Apple](Link).

 

2. Exposure Risk Level Calculation

 

The calculation of the exposure risk level using the detected exposure events as well as configuration data provided by the [CWA-Backend](Link)

 

3. Test Result Access

 

Access Corona test results by contacting the [Verification Server](Link).

 

4. Diagnosis Key Submission

 

Allowing positive tested User to submit the TemporaryExposureKeys to the [SubmissionService](Link)

 

![Overview Diagram](./images/v1.png)

 

### Exposure Tracing Management
The Exposure Tracing Managment uses the native implemenation of the Exposure Notification Framework to activate, deactivate or check the status of the tracing functionality. If exposure tracing is active the activation-status of required technical services (e.g. Bluetooth) are verified as well. To calculate the Exposure Risk Level of the business user the time were tracing was deactivated for the last 14 days must be considered. As a result the exposure tracing managment component stores information if tracing was deactivted during the last 14 days.

 

### Exposure Risk Level Calculation
 The exposure risk level calculation is implemented using the native implementations of [Google](link) and [Apple](link). To use the API's with the needed data thc client loads the available DiagnosisKeys for the calculation time range of 14 days from the [CWA-Destirbution service](link). To reduce the network footprint a local DiagnosisKey cache is used. With the diagnosisKeys the client passes the fresh downloaded exposure risk calculation configuration to the API of the mobile operation system. Finally the exposure risk level of the user is selected using the matched exposure risk level range for the maximum exposure risk happend in the last 14 days. The calculated exposure risk level and the exposure risk summary (maximumRiskScore, daysSinceLastExposure and matchedKeyCount) together with the calculation timestamp is stored on the client to allow the user the access to his latest result when he is offline. The exposure risk level calculation is implemented as online-only functionality to ensure that the latest diagnosisKeys as well as the latest configuration are used when calculating the data. For configuration and error scenarios happening when the device is offline an assignment to error risk levels is implemented.

 

### Test Result Access
The test result access component implements the HTTP choreography provided by the [CWA-Verification service](link). Within an initial step the a test pairing is implemented which retreives for a Test-GUID or a TeleTAN a registrationToken. With the registrationToken the test result can be accessed. The access to the test result is implemented as online functionaltiy only to access the latest data and store the minimum needed data on the client. To reduce the data footprint shared with push technology infrastructures a periodic polling mechanism verifies if a test result is available and informs the user via a local notification.

 

### Diagnosis Key Submission
Once a user is tested positive the Diagnosis Key Submission component can be used. The software component uses the persisted registrationToken to access a Submission-TAN from the [CWA-Verification service](link). After accessing the Submission-TAN the available TemporaryExposureKeys are accessed as DiagnosisKey by the corresponding [Google](link) and [Apple](link) API's. Every TemporaryExposureKey is enriched with the TransmissionRiskDefaultParameter fitting to the key creation day. The latest TransmissionRiskDefaultParameters are accessed by the [CWA-Destirbution service](link). To allow in the future the introduction of subsequent TemporaryExposureKey submissions the timestamp of the last successful diagnosisKey submission is persisted.