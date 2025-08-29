
# Getting Started with AWS Lambda

## Install the Package

Install the SDK by adding the following dependency in your project's pom.xml file:

```xml
<dependency>
  <groupId>io.sdks</groupId>
  <artifactId>apimatic-aws-lambda</artifactId>
  <version>1.0.0</version>
</dependency>
```

You can also view the package at:
https://central.sonatype.com/artifact/io.sdks/apimatic-aws-lambda/1.0.0

## Test the SDK

The generated code and the server can be tested using automatically generated test cases.
JUnit is used as the testing framework and test runner.

In Eclipse, for running the tests do the following:

1. Select the project AWSLambdaLib from the package explorer.
2. Select `Run -> Run as -> JUnit Test` or use `Alt + Shift + X` followed by `T` to run the Tests.

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/MuHamza30/aws-lambda-java-sdk/tree/1.0.0/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| environment | `Environment` | The API environment. <br> **Default: `Environment.PRODUCTION`** |
| httpClientConfig | [`Consumer<HttpClientConfiguration.Builder>`](https://www.github.com/MuHamza30/aws-lambda-java-sdk/tree/1.0.0/doc/http-client-configuration-builder.md) | Set up Http Client Configuration instance. |

The API client can be initialized as follows:

```java
import com.example.AWSLambdaClient;
import com.example.Environment;
import com.example.exceptions.ApiException;
import java.io.IOException;

public class Program {
    public static void main(String[] args) {
        AWSLambdaClient client = new AWSLambdaClient.Builder()
            .httpClientConfig(configBuilder -> configBuilder
                    .timeout(0))
            .environment(Environment.PRODUCTION)
            .build();

    }
}
```

## List of APIs

* [Account Settings](https://www.github.com/MuHamza30/aws-lambda-java-sdk/tree/1.0.0/doc/controllers/account-settings.md)
* [Event Source Mapping](https://www.github.com/MuHamza30/aws-lambda-java-sdk/tree/1.0.0/doc/controllers/event-source-mapping.md)
* [Function Code](https://www.github.com/MuHamza30/aws-lambda-java-sdk/tree/1.0.0/doc/controllers/function-code.md)
* [Function Concurrency](https://www.github.com/MuHamza30/aws-lambda-java-sdk/tree/1.0.0/doc/controllers/function-concurrency.md)
* [Function Configuration](https://www.github.com/MuHamza30/aws-lambda-java-sdk/tree/1.0.0/doc/controllers/function-configuration.md)
* [Layer Version](https://www.github.com/MuHamza30/aws-lambda-java-sdk/tree/1.0.0/doc/controllers/layer-version.md)
* [Layer Version by Arn](https://www.github.com/MuHamza30/aws-lambda-java-sdk/tree/1.0.0/doc/controllers/layer-version-by-arn.md)
* [Layer Version Permission](https://www.github.com/MuHamza30/aws-lambda-java-sdk/tree/1.0.0/doc/controllers/layer-version-permission.md)
* [Layer Version Policy](https://www.github.com/MuHamza30/aws-lambda-java-sdk/tree/1.0.0/doc/controllers/layer-version-policy.md)
* [Versions by Function](https://www.github.com/MuHamza30/aws-lambda-java-sdk/tree/1.0.0/doc/controllers/versions-by-function.md)
* [Alias](https://www.github.com/MuHamza30/aws-lambda-java-sdk/tree/1.0.0/doc/controllers/alias.md)
* [Aliases](https://www.github.com/MuHamza30/aws-lambda-java-sdk/tree/1.0.0/doc/controllers/aliases.md)
* [Async](https://www.github.com/MuHamza30/aws-lambda-java-sdk/tree/1.0.0/doc/controllers/async.md)
* [Function](https://www.github.com/MuHamza30/aws-lambda-java-sdk/tree/1.0.0/doc/controllers/function.md)
* [Layers](https://www.github.com/MuHamza30/aws-lambda-java-sdk/tree/1.0.0/doc/controllers/layers.md)
* [Permission](https://www.github.com/MuHamza30/aws-lambda-java-sdk/tree/1.0.0/doc/controllers/permission.md)
* [Policy](https://www.github.com/MuHamza30/aws-lambda-java-sdk/tree/1.0.0/doc/controllers/policy.md)
* [Resource](https://www.github.com/MuHamza30/aws-lambda-java-sdk/tree/1.0.0/doc/controllers/resource.md)
* [Tags](https://www.github.com/MuHamza30/aws-lambda-java-sdk/tree/1.0.0/doc/controllers/tags.md)
* [Version](https://www.github.com/MuHamza30/aws-lambda-java-sdk/tree/1.0.0/doc/controllers/version.md)
* [Misc](https://www.github.com/MuHamza30/aws-lambda-java-sdk/tree/1.0.0/doc/controllers/misc.md)

## SDK Infrastructure

### Configuration

* [Configuration Interface](https://www.github.com/MuHamza30/aws-lambda-java-sdk/tree/1.0.0/doc/configuration-interface.md)
* [HttpClientConfiguration](https://www.github.com/MuHamza30/aws-lambda-java-sdk/tree/1.0.0/doc/http-client-configuration.md)
* [HttpClientConfiguration.Builder](https://www.github.com/MuHamza30/aws-lambda-java-sdk/tree/1.0.0/doc/http-client-configuration-builder.md)
* [HttpProxyConfiguration](https://www.github.com/MuHamza30/aws-lambda-java-sdk/tree/1.0.0/doc/http-proxy-configuration.md)
* [HttpProxyConfiguration.Builder](https://www.github.com/MuHamza30/aws-lambda-java-sdk/tree/1.0.0/doc/http-proxy-configuration-builder.md)

### HTTP

* [Headers](https://www.github.com/MuHamza30/aws-lambda-java-sdk/tree/1.0.0/doc/headers.md)
* [HttpCallback Interface](https://www.github.com/MuHamza30/aws-lambda-java-sdk/tree/1.0.0/doc/http-callback-interface.md)
* [HttpContext](https://www.github.com/MuHamza30/aws-lambda-java-sdk/tree/1.0.0/doc/http-context.md)
* [HttpBodyRequest](https://www.github.com/MuHamza30/aws-lambda-java-sdk/tree/1.0.0/doc/http-body-request.md)
* [HttpRequest](https://www.github.com/MuHamza30/aws-lambda-java-sdk/tree/1.0.0/doc/http-request.md)
* [HttpResponse](https://www.github.com/MuHamza30/aws-lambda-java-sdk/tree/1.0.0/doc/http-response.md)
* [HttpStringResponse](https://www.github.com/MuHamza30/aws-lambda-java-sdk/tree/1.0.0/doc/http-string-response.md)

### Utilities

* [ApiException](https://www.github.com/MuHamza30/aws-lambda-java-sdk/tree/1.0.0/doc/api-exception.md)
* [ApiHelper](https://www.github.com/MuHamza30/aws-lambda-java-sdk/tree/1.0.0/doc/api-helper.md)
* [FileWrapper](https://www.github.com/MuHamza30/aws-lambda-java-sdk/tree/1.0.0/doc/file-wrapper.md)

