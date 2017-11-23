### Integration with your Application
Strongbox is **serverless**, meaning that there is no running service or API: everything is done on the client side, including direct communication with DynamoDB and KMS. Strongbox is integrated with your application either as a standard JVM library, or via the CLI. Encryption and decryption of `Secret`s are done client-side.

<img src="https://raw.githubusercontent.com/schibsted/strongbox/images/strongbox-serverless.png" width="600">

### SDK Architecture

The `SecretsGroupManager` manages `SecretsGroup`s. Each `SecretsGroup` has AWS resources associated with it: a DynamoDB table, a KMS key, and two IAM policies (read-only and admin).

<img src="https://raw.githubusercontent.com/schibsted/strongbox/images/strongbox-architecture.png" width="800">
