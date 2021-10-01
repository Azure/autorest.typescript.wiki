## Import Changes
* `createPipelineFromOptions` - Need not be used after the migration
* `InternalPipelineOptions` - Change it to `InternalClientPipelineOptions`
* `allowedHeaderNames` - Change it to `additionalAllowedHeaderNames`
* `RequestPolicyFactory`  - Need not be used after the migration
* `PipelineOptions` - Change it to `CommonClientOptions`
* `bearerTokenAuthenticationPolicy` - Change it to use `bearerTokenAuthenticationPolicy` from `core-rest-pipeline`
* `RestError` -  Change it to use `RestError` from `core-rest-pipeline`
* `OperationOptions` - Change it to use `OperationOptions` from `core-rest-pipeline`
* `delay` - Use a local copy of the `delay` (until `core-util` package is released)
* `isNode` - Use a local copy of the `isNode` (until `core-util` package is released)

## Constructor Changes
### Pipeline Changes
While using the `core-http`, we create a pipeline using `createPipelineFromOptions`. This pipeline is passed to the constructor of the GenerateClient. The code looks like:

```js
const pipeline = createPipelineFromOptions(internalPipelineOptions, requestPolicyFactory);
this.client = new GeneratedClient(this.endpoint, apiVersion, pipeline);
```

As mentioned in the Import Changes section, `createPipelineFromOptions` import has been removed. Now, we could pass the `internalClientPipelineOptions` directly to the constructor of the genereate client. The code looks like:

```js
this.client = new GeneratedClient(this.endpoint, apiVersion, internalClientPipelineOptions);
```

### RequestPolicyFactory Changes
While using the `core-http`, we create a `RequestPolicyFactory` object (before creating an instance of the GeneratedClient) and add or remove policies to it. The code looks like:

```js
const requestPolicyFactory: RequestPolicyFactory = isTokenCredential(credential)
      ? bearerTokenAuthenticationPolicy(credential, utils.DEFAULT_SEARCH_SCOPE)
      : createSearchApiKeyCredentialPolicy(credential);

const pipeline = createPipelineFromOptions(internalPipelineOptions, requestPolicyFactory);

if (Array.isArray(pipeline.requestPolicyFactories)) {
   pipeline.requestPolicyFactories.unshift(odataMetadataPolicy("minimal"));
}
```

With the migration, the `RequestPolicyFactory` has been removed. The policies should be added/removed **AFTER** the creating an instance of the GeneratedClient. The code looks like:

```js
this.client = new GeneratedClient(this.endpoint, apiVersion, internalClientPipelineOptions);

if (isTokenCredential(credential)) {
   this.client.pipeline.addPolicy(
      bearerTokenAuthenticationPolicy({ credential, scopes: utils.DEFAULT_SEARCH_SCOPE })
   );
} else {
   this.client.pipeline.addPolicy(createSearchApiKeyCredentialPolicy(credential));
}

this.client.pipeline.addPolicy(createOdataMetadataPolicy("minimal"));
```

## Method Changes
### Removal of operationOptionsToRequestOptionsBase
While using the `core-http`, we call the method `operationOptionsToRequestOptionsBase` with the user passed options, before calling the generated methods. This is done to ensure the options are modified to specific structure (of `RequestOptions`). The code looks like:

```js
public async listSynonymMaps(options: ListSynonymMapsOptions = {}): Promise<Array<SynonymMap>> {
    const { span, updatedOptions } = createSpan("SearchIndexClient-listSynonymMaps", options);
    try {
      const result = await this.client.synonymMaps.list(operationOptionsToRequestOptionsBase(updatedOptions));
```

This requirement of changing the options to specific structure has been removed with the migration. Now, it can be passed directly. The code looks like:

```js
public async listSynonymMaps(options: ListSynonymMapsOptions = {}): Promise<Array<SynonymMap>> {
    const { span, updatedOptions } = createSpan("SearchIndexClient-listSynonymMaps", options);
    try {
      const result = await this.client.synonymMaps.list(updatedOptions);
```

### Change to the `_response` property
While using the `core-http`, there are times where we read `_response` property (in both `src` and `test` code). The code looks like:

```js
public async indexDocuments(batch: IndexDocumentsBatch<T>, options: IndexDocumentsOptions = {}): Promise<IndexDocumentsResult> {
    const { span, updatedOptions } = createSpan("SearchClient-indexDocuments", options);
    try {
      const result = await this.client.documents.index(
        { actions: serialize(batch.actions) },
        operationOptionsToRequestOptionsBase(updatedOptions)
      );
      if (options.throwOnAnyFailure && result._response.status === 207) {
```

With the migration, the `_response` has been removed. We should access the value using the `onResponse` method. The code looks like:

```js
public async indexDocuments(batch: IndexDocumentsBatch<T>, options: IndexDocumentsOptions = {}): Promise<IndexDocumentsResult> {
    const { span, updatedOptions } = createSpan("SearchClient-indexDocuments", options);
    try {
      let status: number = 0;
      const result = await this.client.documents.index(
        { actions: serialize(batch.actions) },
        {
          ...updatedOptions,
          onResponse: (response) => {
            status = response.status;
          }
        }
      );
      if (options.throwOnAnyFailure && status === 207) {
```

### Need of `Extract` property
While using the `core-http`, there are places where you could use `Fields extend keyof T`. The code looks like:

```js
public async getDocument<Fields extends keyof T>(key: string, options: GetDocumentOptions<Fields> = {}): Promise<T> {}
```

With the migration, it has to be modified with `Extract` property. The code should be modified as:

```js
public async getDocument<Fields extends Extract<keyof T, string>>(key: string, options: GetDocumentOptions<Fields> = {}): Promise<T> {
```

