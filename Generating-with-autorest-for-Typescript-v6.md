## Install autorest v3

- npm install -g autorest

# Generate

Make sure to do an "autorest --reset" if you don't have a core v3 >= 3.0.6267

You can find the latest (v6) release [here](https://github.com/Azure/autorest.typescript/releases).

**Note**: when you must pass the flag `--version=3.0.6267` to the autorest command i.e. `autorest --version=3.0.6267` plus any other flags needed

You must pass `--use` to the tgz file. Current version at the time of this writing:

> `--use=@autorest/typescript@6.0.0-dev.20200807.2`

Or when using a markdown config:

```yaml
v3: true
use-extension:
  "@autorest/typescript": "6.0.0-dev.20200807.2"
```

Example:

```bash
autorest 
--version="3.0.6267" 
--typescript 
--package-name=@azure/arm-adhybridhealthservice
--use="@autorest/typescript"@"6.0.0-dev.20200807.2"
https://github.com/Azure/azure-rest-api-specs/blob/49fc16354df7211f8392c56884a3437138317d1f/specification/adhybridhealthservice/resource-manager/readme.md
```



