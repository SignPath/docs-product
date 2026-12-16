---
header: Build System Integration
layout: resources
toc: true
show_toc: 3
redirect_from: /integrations
description: Documentation for integrating SignPath with Continuous Integration (CI) platforms and pipelines
---

## Abstract

This section describes how SignPath can be integrated into automated builds using continuous integration software. You can use the PowerShell module provided by SignPath, directly call the Web API to submit signing requests, or integrate SignPath as part of your AppVeyor build step.

{:.panel.info}
> **Locating ID values**
>
> All necessary IDs can be found on the signing policy details page, including a code snippet that calls the PowerShell module.

## Authentication {#authentication}

You need an API token to access the API, whether directly or through any connector. 

The following options are available:

* Use a dedicated [CI user](/users#ci).
* [Add an API token](/users#interactive-api-token) to your own user account for personal API access.

## PowerShell

[![PowerShell Gallery][powershellGalleryImage]][powershellGalleryLink]

Use our PowerShell modules for command-line access on Windows, Linux, and MacOS. See the [SignPath PowerShell reference](powershell).

## HTTP REST API {#rest-api}

You can use the SignPath REST API to submit Signing Requests and perform many other operations including access to configuration settings and reading audit logs.

All API requests are executed with the permissions of the accessing user account.

### Base URL and authentication

SignPath uses bearer authentication.

| Common API arguments      |  Value                                      
|---------------------------|-------------------------------------------- 
| Base URL                  | `{{site.sp_api_url}}/v1/$(OrganizationId)`
| Authorization HTTP header | `Authorization: Bearer $(token)`

You need to provide these values for every single API request.

### API reference documentation

The full OpenAPI documentation is available at [app.signpath.io/Api/swagger][swagger]. 

Read on for detailed information about the APIs for submitting and retrieving signing requests.

### Submitting signing requests

| Endpoint                                   | Description                                                            | When to use
|--------------------------------------------|------------------------------------------------------------------------|------------------
| [SubmitWithArtifact](#SubmitWithArtifact)  | Submit a signing request with an artifact                              | Simple calling convention
| [SubmitWithArtifactRetrievalLink][swagger] | Submit a signing request with an artifact retrieval link               | Preferred for huge files
| [SubmitWithoutArtifact][swagger]           | Submit an empty signing request, upload artifact in a separate request | Separate caller requirements for security (tokens) and resource usage

When the signing request is finished, download the signed artifact using the [`SignedArtifact`endpoint](#SignedArtifact). You can poll the processing status using the [`Status` endpoint](#Status). 

#### `SubmitWithArtifact`: Submit a signing request with an artifact {#SubmitWithArtifact}

| Synopsis                    |
|-----------------------------|----------------
| URL                         | `/SigningRequests/SubmitWithArtifact`
| Method                      | `POST`
| Encoding                    | `multipart/form-data`

| Field name                  | Description
|-----------------------------|------------------
| `projectSlug`               | The project for which you want to create the signing request
| `signingPolicySlug`         | Signing policy for which you want to create the signing request
| `artifactConfigurationSlug` | Optional: artifact configuration to use for the signing request (default if not specified)
| `artifact`                  | Artifact file
| `description`               | Optional: description for your signing request (e.g. version number)

**Example:**

~~~ bash
curl -H "Authorization: Bearer $API_TOKEN" \
     -F "projectSlug=$PROJECT" \
     -F "signingPolicySlug=test-signing" \
     -F "artifactConfigurationSlug=v2.4" \
     -F "artifact=@$PATH_TO_ARTIFACT" \
     -F "description=$DESCRIPTION" \
     https://app.signpath.io/Api/v1/$ORGANIZATION_ID/SigningRequests/SubmitWithArtifact
~~~

**Success result:** HTTP status code `201`. A HTTP `Location` response-header field is returned with the URL of the created entity.

#### User-defined parameters

{% include editions.md feature="artifact_configuration.user_defined_parameters" %}

Values for [user-defined parameters](/artifact-configuration/syntax#parameters) in the artifact configuration can be provided by adding another multipart/form-data field prefixed with `parameters.`

Example: `-F "parameters.productVersion=1.2.0"`

### Get signing request status {#Status}

| Synopsis   | 
|------------|------
| URL        | `/SigningRequests/$(SigningRequestId)/Status` 
| Method     | GET
| Parameters | none

Response: 

| JSON Property      | Description
|--------------------|------------------
| `signingRequestId` | Signing request ID
| `status`           | `InProgress`, `WaitingForApproval`, `Completed`, `Failed`, `Denied`, `Canceled`
| `workflowStatus`   | `Submitted`, `RetrievingArtifact`, `WaitingForApproval`, `QueuedForMalwareScanning`, `ScanningForMalware`, `QueuedForProcessing`, `Processing`, `Completed`, `ProcessingFailed`, `MalwareScanFailed`, `MalwareDetected`, `ArtifactRetrievalFailed`, `Denied`, `Canceled` 
| `isFinalStatus`    | `true` for the following `status` values: `Completed`, `Failed`, `Denied`, `Canceled`; `false` for `InProgress`, `WaitingForApproval`

**Example response:**

~~~ json
{
  "signingRequestId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "status": "WaitingForArtifactUpload",
  "workflowStatus": "Submitted",
  "isFinalStatus": true
}
~~~

### Get signing request data {#GetSigningRequest}

| Synopsis   | 
|------------|------
| URL        | `/SigningRequests/$(SigningRequestId)` <br> (`Location` response-header from the call that submitted the signing request)
| Method     | GET
| Parameters | none

**Example:**

~~~ bash
curl -H "Authorization: Bearer $API_TOKEN" \
     https://app.signpath.io/Api/v1/$ORGANIZATION_ID/SigningRequests/$SIGNING_REQUEST_ID
~~~

**Success result:** HTTP status code `200`. Signing request data in JSON format:

~~~ json
{
  "status":"Completed",
  "isFinalStatus":true,
  "workflowStatus":"Completed",
  "description":"Called by cURL",
  "projectId":"c90eb2c7-d34e-49fc-9e90-c00235ecaf1a",
  "projectSlug":"test-project",
  "projectName":"Test project",
  "artifactConfigurationId":"24b767a6-092f-4104-869d-25f0da159576",
  "artifactConfigurationSlug":"Default",
  "artifactConfigurationName":"Default",
  "signingPolicyId":"137ada35-fc11-4719-a3a4-269983692197",
  "signingPolicySlug":"test-signing",
  "signingPolicyName":"test-signing",
  "unsignedArtifactLink":"https://app.signpath.io/Api/v1/c2099ac1-b4b5-4b30-934e-3933c2d9922d/SigningRequests/a4559e13-9e95-480a-9567-5b8a3252bb27/UnsignedArtifact",
  "signedArtifactLink":"https://app.signpath.io/Api/v1/c2099ac1-b4b5-4b30-934e-3933c2d9922d/SigningRequests/a4559e13-9e95-480a-9567-5b8a3252bb27/SignedArtifact",
  "origin": {
    "buildData": {
      "buildSettingsFile": {
        "downloadLink": "https://app.signpath.io/Api/v1/c2099ac1-b4b5-4b30-934e-3933c2d9922d/SigningRequests//a4559e13-9e95-480a-9567-5b8a3252bb27/BuildSettingsFile",
        "fileName": "AppVeyorSettings.json"
      },
      "url": "https://ci.appveyor.com/project/TestUser/Test-Project/builds/12345678/job/03rba4p8tlr2t4f7"
    },
    "repositoryData": {
      "url": "https://github.com/name/project",
      "branchName": "main",
      "commitId": "efe8bbc00c5484bfd38ce13a749ea2103a8ea713",
      "sourceControlManagementType": "git"
    }
  },
  "parameters": {
    "param1": "value1",
    "param2": "value2"
  }
}
~~~

Remarks: 

* Available `status` and `workflowStatus` status: see [`Status` endpoint](#Status).
* `origin` is only available for signing requests with origin verification.

### Download the signed artifact {#SignedArtifact}

Once the signing request is successfully completed, the status response contains a `signedArtifactLink` field with a link to the signed artifact file. It can easily be retrieved by issuing the following command:

| Synopsis   |
|------------|------
| URL        | `/SigningRequests/$(SigningRequestId)/SignedArtifact` <br> (`signedArtifactLink` field from `GET SigningRequests/`id)
| Method     | GET  |
| Parameters | none

**Example:**

~~~ bash
curl -H "Authorization: Bearer $API_TOKEN" \
     -o $LOCAL_PATH_TO_DOWNLOADED_ARTIFACT \
     https://app.signpath.io/Api/v1/$ORGANIZATION_ID/SigningRequests/$SIGNING_REQUEST_ID/SignedArtifact
~~~

**Success result:** HTTP status code `200`. Returns the binary content of the signed artifact.

### Resubmit a signing request {#Resubmit}

See [Resubmit an existing signing request](/signing-code#resubmit) for more information.

| Synopsis                    |
|-----------------------------|--------------------------------
| URL                         | `/SigningRequests/Resubmit`
| Method                      | `POST`
| Encoding                    | `multipart/form-data`
| `originalSigningRequestId`  | ID of the signing request which you want to resubmit
| `signingPolicySlug`         | Signing policy for which you want to create the signing request
| `description`               | Optional: description for your signing request (e.g. version number)

**Example:**

~~~ bash
curl -H "Authorization: Bearer $API_TOKEN" \
     -F "originalSigningRequestId=$ORIGINAL_SIGNING_REQUEST_ID" \
     -F "signingPolicySlug=release-signing" \
     -F "description=$DESCRIPTION" \
     https://app.signpath.io/Api/v1/$ORGANIZATION_ID/SigningRequests/Resubmit
~~~

**Success result:** HTTP status code `201`. A HTTP `Location` response-header field is returned with the URL of the created entity.

## CI integrations with origin verification

[Origin Verification](origin-verification) ensures that a signed artifact is the result of building a specific source code version.

It provides verified origin metadata including:

* The repository, branch and commit ID of the source code that was built
* The URL and configuration of the build that created the signing request

SignPath supports the following Trusted Build Systems with origin verification:

* [GitHub](trusted-build-systems/github)
* [Jenkins](trusted-build-systems/jenkins)
* [AppVeyor](trusted-build-systems/appveyor)
* [Azure DevOps](trusted-build-systems/azure-devops)
* [TeamCity](trusted-build-systems/teamcity)

## Other CI integrations

### Azure DevOps

[![Azure DevOps installations](https://img.shields.io/visual-studio-marketplace/azure-devops/installs/total/SignPath.signpath-tasks?color=blue&label=Visual+Studio+Marketplace+installs)](https://marketplace.visualstudio.com/items?itemName=SignPath.signpath-tasks)

For Azure DevOps, you can use build pipeline tasks from the [official SignPath extension on Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=SignPath.signpath-tasks).

## Webhook notifications

To react on completed signing requests, you can add a Webhook notification to your project.

For each completed signing request, SignPath will post the following JSON information to the specified URL:

~~~ json
{
  "OrganizationId": "094f5736-6b8c-4ca7-9514-0933c8b928e2",
  "SigningRequestId": "b4596ce6-1b8d-4527-9cce-16b3e174fb3d",
  "Status": "Completed"
}
~~~

Failed webhook requests will be repeated up to 5 times in increasing intervals.

{:.panel.info}
> **Status changes triggers**
> 
> Notifications are sent for the following status changes: `Completed`, `Failed`, `Denied` and `Canceled`.

A handler for this Webhook can use the Web API for further activities, such as pushing the signed artifact to a repository. Use the Web API to get signing request data including build information.

{:.panel.info}
> **Webhook authentication**
>
> Webhooks will send the `Authentication` header exactly as specified. Don't forget to add the method, for example:
>
> `Bearer JEAG1OrTXZ/t4URp5URt40DLBlA3WtcJmbwfeosyBkTABr6r`

[swagger]: https://app.signpath.io/Api/swagger/index.html
[powershellGalleryImage]: https://img.shields.io/powershellgallery/v/SignPath.svg?style=flat-square&label=PowerShell%20Gallery
[powershellGalleryLink]: https://www.powershellgallery.com/packages/SignPath/