## Install autorest v3

- npm install -g autorest

# Generate

Make sure to do an "autorest --reset" if you don't have a core v3 >= 3.0.6267

You can find the latest (v6) release [here](https://github.com/Azure/autorest.typescript/releases).

You must pass `--use` to the tgz file. Current version at the time of this writing:

> `--use=@autorest/typescript@v6.0.0-dev.20200424.1`

Example:

```bash
autorest 
--version="3.0.6267" 
--typescript 
--package-name=@azure/arm-adhybridhealthservice
--use=https://github.com/Azure/autorest.typescript/releases/download/v6.0.0-dev.20200424.1/autorest-typescript-6.0.0-dev.20200424.1.tgz
https://github.com/Azure/azure-rest-api-specs/blob/49fc16354df7211f8392c56884a3437138317d1f/specification/adhybridhealthservice/resource-manager/readme.md
```


