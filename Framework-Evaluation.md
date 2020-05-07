## AWS SAM
AWS Serverless Application Model (SAM) is a framework for building serverless applications on top of AWS' CloudFormation. Applications are defined declaratively using AWS CloudFormation templates.

See [aws-sam](https://github.com/cldme/aws-lambda/tree/aws-sam) for a possible implementation using AWS SAM. 

**Pros**
1. Supported by AWS and specifically built for Serverless applications.
2. Support for local testing and debugging
3. Since AWS CloudFormation templates are used, we can also use it to deploy other resources like DynamoDB tables.
4. External dependencies are managed automatically
5. Support for editors (VS Code and IntelliJ)

**Cons**
1. Somewhat inflexible compared to alternatives: nested stacks do not work properly, no way to provide exclusions, e.g.
2. Use of Layers for dependencies can only be done manually.

## AWS CDK
AWS CDK is built on top of AWS CloudFormation and provides an imperative API for defining cloud infrastructure using your preferred language.

**Pros**
1. We can define our reproducible setup entirely in Python: might be easier to understand than CloudFormation templates
2. As a result, a lot of freedom in project structure.
3. Support for other resources like DynamoDB or frameworks like Chalice, or even SAM templates.

**Cons**
1. Local testing and debugging requires some workaround via SAM cli.
2. External dependencies need to be packaged manually (!!).
3. Lacks most editor functionality that SAM offers (and only supported in VS Code for now)

## Serverless
Serverless is a framework for declaratively building applications on top of AWS Lambda (and many other FaaS providers).

See [serverless](https://github.com/cldme/aws-lambda/tree/serverless) for a possible implementation using AWS SAM. 

**Pros**
1. Configuration is rather straightforward compared to SAM using `serverless.yml`
2. Support for local testing and debugging via offline mode (and can even simulate DynamoDB or AWS SNS/SQS)
3. External dependencies are managed automatically (with support for tools like `pipenv` or `poetry`) and may optionally use AWS Layers.
4. Easily (un)group functions into a single/multiple lambdas
 
**Cons**
1. Not officially supported by AWS
2. No way to link services (unless we use Serverless Components, at the cost of offline mode).
3. No editor integration
