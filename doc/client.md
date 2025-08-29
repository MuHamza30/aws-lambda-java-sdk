
# Client Class Documentation

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| environment | `Environment` | The API environment. <br> **Default: `Environment.PRODUCTION`** |
| httpClientConfig | [`Consumer<HttpClientConfiguration.Builder>`](../doc/http-client-configuration-builder.md) | Set up Http Client Configuration instance. |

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

## AWS LambdaClient Class

The gateway for the SDK. This class acts as a factory for the Controllers and also holds the configuration of the SDK.

### Controllers

| Name | Description | Return Type |
|  --- | --- | --- |
| `getAccountSettingsController()` | Provides access to AccountSettings controller. | `AccountSettingsController` |
| `getAliasController()` | Provides access to Alias controller. | `AliasController` |
| `getAliasesController()` | Provides access to Aliases controller. | `AliasesController` |
| `getAsyncController()` | Provides access to Async controller. | `AsyncController` |
| `getEventSourceMappingController()` | Provides access to EventSourceMapping controller. | `EventSourceMappingController` |
| `getFunctionController()` | Provides access to Function controller. | `FunctionController` |
| `getFunctionCodeController()` | Provides access to FunctionCode controller. | `FunctionCodeController` |
| `getFunctionConcurrencyController()` | Provides access to FunctionConcurrency controller. | `FunctionConcurrencyController` |
| `getFunctionConfigurationController()` | Provides access to FunctionConfiguration controller. | `FunctionConfigurationController` |
| `getLayerVersionController()` | Provides access to LayerVersion controller. | `LayerVersionController` |
| `getLayerVersionByArnController()` | Provides access to LayerVersionByArn controller. | `LayerVersionByArnController` |
| `getLayerVersionPermissionController()` | Provides access to LayerVersionPermission controller. | `LayerVersionPermissionController` |
| `getLayerVersionPolicyController()` | Provides access to LayerVersionPolicy controller. | `LayerVersionPolicyController` |
| `getLayersController()` | Provides access to Layers controller. | `LayersController` |
| `getPermissionController()` | Provides access to Permission controller. | `PermissionController` |
| `getPolicyController()` | Provides access to Policy controller. | `PolicyController` |
| `getResourceController()` | Provides access to Resource controller. | `ResourceController` |
| `getTagsController()` | Provides access to Tags controller. | `TagsController` |
| `getVersionController()` | Provides access to Version controller. | `VersionController` |
| `getVersionsByFunctionController()` | Provides access to VersionsByFunction controller. | `VersionsByFunctionController` |
| `getMiscController()` | Provides access to Misc controller. | `MiscController` |

### Methods

| Name | Description | Return Type |
|  --- | --- | --- |
| `shutdown()` | Shutdown the underlying HttpClient instance. | `void` |
| `getEnvironment()` | Current API environment. | `Environment` |
| `getHttpClient()` | The HTTP Client instance to use for making HTTP requests. | `HttpClient` |
| `getHttpClientConfig()` | Http Client Configuration instance. | [`ReadonlyHttpClientConfiguration`](../doc/http-client-configuration.md) |
| `getBaseUri(Server server)` | Get base URI by current environment | `String` |
| `getBaseUri()` | Get base URI by current environment | `String` |

