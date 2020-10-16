## Install autorest v3

- npm install -g autorest

# Generate

Make sure to do an "autorest --reset" if you don't have a core v3 >= 3.0.6320

You can find the latest (v6) release [here](https://github.com/Azure/autorest.typescript/releases).

**Note**: when you must pass the flag `--version=3.0.6320` to the autorest command i.e. `autorest --version=3.0.6320` plus any other flags needed

You must pass `--use` to the tgz file. Current version at the time of this writing:

> `--use=@autorest/typescript@6.0.0-dev.20200807.2`

Or when using a markdown config:

```yaml
v3: true
use-extension:
  "@autorest/typescript": "6.0.0-dev.20200807.2"
```

## CLI Example:

```bash
autorest --version="3.0.6320"
--typescript --package-name=@azure/ai-anomaly-detector
--use="@autorest/typescript"@"6.0.0-dev.20201013.1"
--input-file=https://raw.githubusercontent.com/Azure/azure-rest-api-specs/master/specification/cognitiveservices/data-plane/AnomalyDetector/preview/v1.0/AnomalyDetector.json
```

## Config File Example

* Readme.md

```yaml
v3: true
package-name: "@azure/ai-anomaly-detector"
title: GeneratedClient
description: AnomalyDetector Client
generate-metadata: false
license-header: MICROSOFT_MIT_NO_VERSION
output-folder: ../
source-code-folder-path: ./src/generated
input-file: https://raw.githubusercontent.com/Azure/azure-rest-api-specs/master/specification/cognitiveservices/data-plane/AnomalyDetector/preview/v1.0/AnomalyDetector.json
add-credentials: false
use-extension:
  "@autorest/typescript": "6.0.0-dev.20200817.1"
package-version: "3.0.0-beta.1"
```

Run in terminal:

```bash
autorest --version="3.0.6320" Readme.md --typescript
```
