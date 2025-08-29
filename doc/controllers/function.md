# Function

```java
FunctionController functionController = client.getFunctionController();
```

## Class Name

`FunctionController`

## Methods

* [Create Function](../../doc/controllers/function.md#create-function)
* [Delete Function](../../doc/controllers/function.md#delete-function)
* [Get Function](../../doc/controllers/function.md#get-function)
* [List Functions](../../doc/controllers/function.md#list-functions)


# Create Function

```java
CompletableFuture<Void> createFunctionAsync(
    final String code,
    final String deadLetterConfig,
    final String description,
    final String environment,
    final String functionName,
    final String handler,
    final String kMSKeyArn,
    final String layers,
    final String memorySize,
    final String publish,
    final String role,
    final String runtime,
    final String tags,
    final String timeout,
    final String tracingConfig,
    final String vpcConfig,
    final String action)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code` | `String` | Query, Required | The code for the function. |
| `deadLetterConfig` | `String` | Query, Required | A dead letter queue configuration that specifies the queue or topic where Lambda sends                                 asynchronous events                                 when they fail processing. For more information, see Dead Letter Queues. |
| `description` | `String` | Query, Required | A description of the function. |
| `environment` | `String` | Query, Required | Environment variables that are accessible from function code during execution. |
| `functionName` | `String` | Query, Required | The name of the Lambda function. |
| `handler` | `String` | Query, Required | The name of the method within your code that Lambda calls to execute your function.                                 The format includes the                                 file name. It can also include namespaces and other qualifiers, depending on the runtime.                                 For more information,                                 see Programming Model. |
| `kMSKeyArn` | `String` | Query, Required | The ARN of the AWS Key Management Service (AWS KMS) key that's used to encrypt your                                 function's environment                                 variables. If it's not provided, AWS Lambda uses a default service key. |
| `layers` | `String` | Query, Required | A list of function layers                                 to add to the function's execution environment. Specify each layer by its ARN, including                                 the version. |
| `memorySize` | `String` | Query, Required | The amount of memory that your function has access to. Increasing the function's memory                                 also increases its CPU                                 allocation. The default value is 128 MB. The value must be a multiple of 64 MB. |
| `publish` | `String` | Query, Required | Set to true to publish the first version of the function during creation. |
| `role` | `String` | Query, Required | The Amazon Resource Name (ARN) of the function's execution role. |
| `runtime` | `String` | Query, Required | The identifier of the function's runtime. |
| `tags` | `String` | Query, Required | A list of tags to apply to the                                 function. |
| `timeout` | `String` | Query, Required | The amount of time that Lambda allows a function to run before stopping it. The default                                 is 3 seconds. The                                 maximum allowed value is 900 seconds. |
| `tracingConfig` | `String` | Query, Required | Set Mode to Active to sample and trace a subset of incoming requests with AWS                                 X-Ray. |
| `vpcConfig` | `String` | Query, Required | For network connectivity to AWS resources in a VPC, specify a list of security groups                                 and subnets in the VPC.                                 When you connect a function to a VPC, it can only access resources and the internet                                 through that VPC. For more                                 information, see VPC Settings. |
| `action` | `String` | Query, Required | - |

## Response Type

`void`

## Example Usage

```java
String code = "Code0";
String deadLetterConfig = "DeadLetterConfig0";
String description = "Description6";
String environment = "Environment6";
String functionName = "FunctionName4";
String handler = "Handler0";
String kMSKeyArn = "KMSKeyArn8";
String layers = "Layers0";
String memorySize = "MemorySize0";
String publish = "Publish4";
String role = "Role6";
String runtime = "Runtime4";
String tags = "Tags6";
String timeout = "Timeout0";
String tracingConfig = "TracingConfig6";
String vpcConfig = "VpcConfig8";
String action = "CreateFunction";

functionController.createFunctionAsync(code, deadLetterConfig, description, environment, functionName, handler, kMSKeyArn, layers, memorySize, publish, role, runtime, tags, timeout, tracingConfig, vpcConfig, action).thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Delete Function

```java
CompletableFuture<Void> deleteFunctionAsync(
    final String functionName,
    final String qualifier,
    final String action)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `functionName` | `String` | Query, Required | The name of the Lambda function or version. |
| `qualifier` | `String` | Query, Required | Specify a version to delete. You can't delete a version that's referenced by an alias. |
| `action` | `String` | Query, Required | - |

## Response Type

`void`

## Example Usage

```java
String functionName = "FunctionName4";
String qualifier = "Qualifier0";
String action = "DeleteFunction";

functionController.deleteFunctionAsync(functionName, qualifier, action).thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Get Function

```java
CompletableFuture<Void> getFunctionAsync(
    final String functionName,
    final String qualifier,
    final String action)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `functionName` | `String` | Query, Required | The name of the Lambda function, version, or alias. |
| `qualifier` | `String` | Query, Required | Specify a version or alias to get details about a published version of the function. |
| `action` | `String` | Query, Required | - |

## Response Type

`void`

## Example Usage

```java
String functionName = "FunctionName4";
String qualifier = "Qualifier0";
String action = "GetFunction";

functionController.getFunctionAsync(functionName, qualifier, action).thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# List Functions

```java
CompletableFuture<Void> listFunctionsAsync(
    final String functionVersion,
    final String marker,
    final String masterRegion,
    final String maxItems,
    final String action)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `functionVersion` | `String` | Query, Required | Set to ALL to include entries for all published versions of each function. |
| `marker` | `String` | Query, Required | Specify the pagination token that's returned by a previous request to retrieve the                                 next page of results. |
| `masterRegion` | `String` | Query, Required | For Lambda@Edge functions, the AWS Region of the master function. For example, us-east-2 or                                 ALL. If specified, you must set FunctionVersion to ALL. |
| `maxItems` | `String` | Query, Required | Specify a value between 1 and 50 to limit the number of functions in the response. |
| `action` | `String` | Query, Required | - |

## Response Type

`void`

## Example Usage

```java
String functionVersion = "FunctionVersion8";
String marker = "Marker0";
String masterRegion = "MasterRegion0";
String maxItems = "MaxItems6";
String action = "ListFunctions";

functionController.listFunctionsAsync(functionVersion, marker, masterRegion, maxItems, action).thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

