# Basic Structure
The Backend can be separated in 3 Major Design Components:
1. **Critical Processes** that have to complete for Data Integrity and need Rollback and or Failover Handling
2. **Supportive Processes** that do not require that same level of Safety but still need generic handling and processing
3. **Small Functionalities** that are used all over the Backend (e.g. Conversion or other supportive Features)

Whenever new functionalities are required, the change can be located in one of these 3 Categories. Depending on the scope, importance and requirements of the change, the implementation will fall into exactly one of these. The higher importance the more likely it will be that it will be a critical/supportive process and make use of smaller functionalities defined in other supportive processes and/or small functionalities.

For an overview of all packages and their respective domains, please refer to [the dedicated Wiki Page](https://github.com/corona-warn-app/cwa-app-android/wiki/Packages)

## Critical Process
Critical Processes are handled through a special Type of Interaction defined in the [transaction](https://github.com/corona-warn-app/cwa-app-android/tree/master/Corona-Warn-App/src/main/java/de/rki/coronawarnapp/transaction) package. This package is responsible for every critical backend process handling.

Transactions and critical processes are defined by the core functionality of the application and should be designed and managed with intensive care. You should never spontaneously create a transaction for some logic, and it should be a major enhancement that changes the way the app works. If that is not the case, you should consider your change not critical enough for this category of enhancement.

Transactions never call each other as they define a clearly defined process and doing so would mean that the two transactions should actually be called as one.

## Supportive Process
Supportive Processes are handled by domain with their respective owning package. In implementation that means that different components are handled in the typical java-like packages for different use cases. 

The main use cases are Client Implementations of Web Services in the [service](https://github.com/corona-warn-app/cwa-app-android/tree/master/Corona-Warn-App/src/main/java/de/rki/coronawarnapp/service) and [http](https://github.com/corona-warn-app/cwa-app-android/tree/master/Corona-Warn-App/src/main/java/de/rki/coronawarnapp/http) package, internal API interaction with the exposure notification framework from Google in the [nearby](https://github.com/corona-warn-app/cwa-app-android/tree/master/Corona-Warn-App/src/main/java/de/rki/coronawarnapp/nearby) package and generic application functionality used for interaction with native android components ([notification](https://github.com/corona-warn-app/cwa-app-android/tree/master/Corona-Warn-App/src/main/java/de/rki/coronawarnapp/notification) for push notifications, [receiver](https://github.com/corona-warn-app/cwa-app-android/tree/master/Corona-Warn-App/src/main/java/de/rki/coronawarnapp/receiver) for broadcast events, [worker](https://github.com/corona-warn-app/cwa-app-android/tree/master/Corona-Warn-App/src/main/java/de/rki/coronawarnapp/worker) for background jobs, [storage](https://github.com/corona-warn-app/cwa-app-android/tree/master/Corona-Warn-App/src/main/java/de/rki/coronawarnapp/storage) for data persistence to the device)

Usually, there is no need for an additional package that would count under these categories unless a completely new scoped functionality has to be implemented from scratch. Please make sure to review your needs accordingly before even considering adding a package with dedicated domain logic.

Supportive Processes can call each other and are meant for majority of use in the application and are the most common enhancement case for new functionality.

## Small Functionalities
Smaller Functionalities are defined in [util](https://github.com/corona-warn-app/cwa-app-android/tree/master/Corona-Warn-App/src/main/java/de/rki/coronawarnapp/util) as Helper Functions, Extensions and Classes to extract small logic out of the actual process handling to ensure readability, package decoupling and/or readability. Exceptions are located in their own [exception](https://github.com/corona-warn-app/cwa-app-android/tree/master/Corona-Warn-App/src/main/java/de/rki/coronawarnapp/exception) package.

Here the guideline is that if there is a necessity in a supportive process that could be used across processes and/or is not directly bound to the domain logic, it should be extracted to a helper in order to decouple responsibilities. The helpers have the least amount of runtime restrictions and often times just contain simple functions without huge implications on runtime (relatively speaking).

Small Functionalities are usually smaller enhancements made to already existing process implementations and or convenience changes out of refactoring or similar code quality enhancements.

## Concurrency
We make strong use of [coroutines](https://kotlinlang.org/docs/reference/coroutines/shared-mutable-state-and-concurrency.html) and it should be the only form of concurrency used throughout the backend, as state and thread pool handling is done through the built-in Dispatcher System.

Special Attention should be taken when using a legacy callback that needs to be combined with a coroutine context. For this we regularly make use of the [suspendCoroutine](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.coroutines.experimental/suspend-coroutine.html) to bridge the gap between a callback and the corresponding suspending function. Here it is important to note that an exception should be caught generically and the coroutine resumed with an exception as the Thread can otherwise never "return" the result and will result in the application turning to deadlock.

For Transactions we make use of the [mutex](https://kotlinlang.org/docs/reference/coroutines/shared-mutable-state-and-concurrency.html#mutual-exclusion) core concept as the implementation of Mutual Exclusion for fine-grained state control. There the lock feature is used to make a transaction run thread-safe. Thus Transactions should be used sparingly and only for major lifecycle-affecting essential logic. For more information on transaction interaction, please refer to the extensive [transaction documentation](https://github.com/corona-warn-app/cwa-app-android/blob/master/Corona-Warn-App/src/main/java/de/rki/coronawarnapp/transaction/Transaction.kt) in the code. We explicitly chose not to go for message bus patterns or direct threading to ensure consistent behaviour throughout essential logic parts without reducing code usability, readability and ease of use. The Transaction makes use of some internal state handling to ensure a reporting of failure states no matter where a potential failure occurs and also has a potential for rollback behavior and resilience like timeout. We did not include any library for this to ensure maximum control over our most critical parts of the application. 

## Web Requests (HTTP/HTTPS Communication)
Depending on the nature of the needed requests (oriented at the android developer documentation), we differentiate between:
* long-running, error-prone requests with big payloads and/or constraints
* short, small requests with a small scope

[DownloadManager](https://developer.android.com/reference/android/app/DownloadManager) is used as Framework for long running requests and makes use of a dedicated receiver and queue management for url management. We are aware of the current constraints regarding resilience, however choose to take the disadvantages as trade-off for os-managed, low overhead resilient http calls. This might change in the future (e.g. towards an own service implementation based on a more low-level web api) but should suffice most of our needs for now.

[Volley](https://developer.android.com/training/volley) is used as Framework for communication for small requests. There is a WebRequestBuilder available that serves as SPOC towards API-Driven Service calls through a designated RequestQueue Singleton. It is used for smaller calls and can make use of the integrated caching layer to make communication faster. However it is not suitable for our large requests towards the key retrieval process, as it holds the result data in-memory and could run into heap problems for large payloads (considering the probable key amount).

We are especially open to suggestions on improving this part of our application and would be glad to receive feedback from the developer community on this one!

### (Un)Marshalling
We use the dedicated [Server-Protocol-Buffer](https://github.com/corona-warn-app/cwa-app-android/tree/master/Server-Protocol-Buffer) module to integrate [protobuf](https://developers.google.com/protocol-buffers) for serialization and communication with our server.

The scope of this is fixed and changes here require both server and client approval, so this should be considered quite stable on release.
