---
header: TeamCity
layout: resources
toc: true
show_toc: 3
description: TeamCity
---

## Setup

### Self-hosted setup

For SignPath to integrate with the TeamCity server, you need two components:

* The **SignPath Pipeline Connector** container image, deployed in a location that can reach the TeamCity server. Contact our [support](https://signpath.io/support) team for access.
* The **SignPath TeamCity Plugin**, which provides the build runner. It requires TeamCity 2024.07 or higher.

To install the plugin, open _Administration > Plugins_ on your TeamCity server, select _Browse plugins repository_ and install [SignPath Code Signing](https://plugins.jetbrains.com/plugin/35759-signpath-code-signing) from the JetBrains Marketplace. If your TeamCity server cannot access the Marketplace, download the ZIP file from the plugin page and select _Upload plugin zip_ instead.

### On SignPath

1. Add a custom trusted build system and copy the _Trusted Build System Token_ to your Pipeline Connector configuration.
2. Link the trusted build system with all projects built on TeamCity.


## Checks performed by SignPath {#checks}

The Pipeline Connector performs the following checks:

* **Control plane verification:** 
  * The build was actually performed by a TeamCity build configuration, not by some other entity in possession of the API token.
  *  [Origin metadata](/origin-verification) is provided by the TeamCity server, not the build script, and can therefore not be forged.
* **Artifact integrity:** The artifact is published as an interim TeamCity artifact before it is submitted for signing. This ensures the actual provenance of the artifact.
* **No [personal builds](https://www.jetbrains.com/help/teamcity/personal-build.html)**: Prevents signing of builds containing uncommitted changes.

## Usage

### Usage with versioned settings
The SignPath TeamCity Plugin provides a build runner that can be used for submitting signing requests to SignPath.

{% raw %}
```kotlin
import jetbrains.buildServer.configs.kotlin.buildSteps.signPathSubmitSigningRequest

project {
    buildType {
        // Other build type settings ...
        steps {
            // Other build steps ...
            signPathSubmitSigningRequest {
                connectorUrl = "https://<your Pipeline Connector>/TeamCity/<endpoint slug>"
                organizationId = "%SignPath.OrganizationId%"
                apiToken = "credentialsJSON:<token id>" // secure value, never the plain-text token
                projectSlug = "<SignPath project slug>"
                signingPolicySlug = "<SignPath signing policy slug>"
                inputArtifactPath = "path/to/your/artifact => tc_artifact_name"
                outputArtifactPath = "path/to/store/the/signed/artifact"
                waitForCompletion = true
                parameters = """
                    version: 1.0.0
                    other_param: other value
                """.trimIndent()
            }
        }
    }
}
```
{% endraw %}

### Usage without versioned settings

Add a build step of type _SignPath: Submit Signing Request_

### Build step parameters

| Parameter                                         | Default Value                 | Description 
|---------------------------------------------------|-------------------------------|---------------------------
| `connectorUrl`                                    | (mandatory)                   | The URL of the TeamCity endpoint of the Pipeline Connector: `https://<your Pipeline Connector>/TeamCity/<endpoint slug>`. The endpoint slug is defined in the configuration of the Pipeline Connector.
| `organizationId`                                  | (mandatory)                   | The SignPath organization ID.
| `apiToken`                                        | (mandatory)                   | The _API token_ for a user with submitter permissions in the specified project/signing policy. Do not store it in plain text in the versioned settings, use a secure value (`credentialsJSON:...`) or a password parameter instead.
| `projectSlug`                                     | (mandatory)                   | The SignPath project slug.
| `signingPolicySlug`                               | (mandatory)                   | The SignPath signing policy slug.
| `artifactConfigurationSlug`                       |                               | The SignPath artifact configuration slug. If not specified, the default is used.
| `inputArtifactPath`                               | (mandatory)                   | The path to the artifact to be signed. Both absolute paths and relative paths from the checkout directory are accepted, but the path must be located within the checkout directory. The artifact is published as an [interim artifact](#checks). You can also use the TeamCity syntax `<file_path> => <published_artifact_name>` to specify the name of the published artifact. (No directories, wildcards, commas, or target archives supported.)
| `waitForCompletion`                               | `false`                       | If `true`, the build step will wait for the signing request to complete.
| `outputArtifactPath`                              |                               | Path to where the signed artifact will be stored. Both absolute paths and relative paths from the checkout directory are accepted, but the path must be located within the checkout directory. Can only be set if `waitForCompletion` is `true`. If not specified, the signed artifact is not downloaded.
| `parameters`                                      |                               | Multiline-string of values that map to [user-defined parameters](/artifact-configuration/syntax#parameters) in the Artifact Configuration. Use one line per parameter with the format `<name>: <value>`.
| `waitForCompletionTimeoutInSeconds`               | `600`                         | Maximum time in seconds that the build step will wait for the signing request to complete. Must be at least 10.
| `serviceUnavailableTimeoutInSeconds`              | `600`                         | Total time in seconds that the build step will wait for a single service call to succeed (across several retries). Must be at least 10.
| `uploadAndDownloadTimeoutInSeconds`               | `300`                         | HTTP timeout used for upload or download of the artifact.
| `publishUnsignedArtifactTimeoutInSeconds`         | `300`                         | Timeout used for publishing the unsigned artifact to the TeamCity server before sending the signing request.


### Build step output parameters

After the build step is run, the following parameters will be available to subsequent build steps:

- `signingRequestID`: ID of the created signing request
- `signingRequestWebUrl`: URL of the signing request in SignPath UI
- `signPathApiUrl`: SignPath API base URL
- `signedArtifactDownloadUrl`: Download URL of the signed artifact in SignPath

## Example

For a reference implementation, see the [demo repository](https://github.com/signpath/demo-teamcity).