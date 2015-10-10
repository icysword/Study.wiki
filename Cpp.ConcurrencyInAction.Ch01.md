### 1. Concurrency의 이해와 C++ Thread의 역사  

1998년 `C++98` 표준안 이후 13년 만인 2011년에 `C++11`표준이 만들어 졌습니다.  
`C++11`은 C++을 좀 더 쉽고 생산성 높게 만들었습니다.  
그 표준안 중에는 `Multi-threading` 도 포함되어 있습니다.  
`C++11`에서 재공하는 `Thread Library`를 사용하면 platform 별로 따로 구현할 필요없이 하나의 code로 모든 platform에서 동일하게 동작하는 `Multi-threading program`의 개발이 가능합니다.  

#### 1.1 Concurrency란 ?  

둘 이상의 분리된 작업을 동시에 수행하는 것을 뜻합니다.  

#####1.1.1 Computer System에서의 Concurrency  

여러 개의 독립적인 작업(task)들을 순서대로(sequential)하게가 아니라 병렬로(parallel) 수행하는 것을 의미합니다.  

과거의 `Single-core CPU`에서는 한번에 하나의 task만 수행이 가능했습니다.  
Task 여러개를 동시에 수행하게 하더라도 각각의 task를 덩어리(chunk)로 분리하여 번갈아 가면서 수행(task switching)하였습니다.  

요즘은 `Multi-core CPU`를 대부분 사용합니다.  
이제는 task 들이 정말로 동시에(concurrency) 수행됩니다. 즉, `hardware concurrency`가 지원됩니다.  

2개의 tak를 수행하는 경우, 각각의 task는 10개의 chunk로 분리하여 수행한다고 가정했을 경우 `Dual-core CPU`에서는 각각의 core가 task를 하나씩 맡아서 수행이 가능합니다.  
하지만 `Single-core CPU`에서는 task를 chunk단위로 번갈아 가면서 수행합니다.  

![그림 1.1](https://github.com/icysword/Study/wiki/cpp/ConcurrencyInAction/image/CiA_1.1.png) 

task 간에 전환하는 과정을 `context switching`이라 합니다.
`context switching`을 할때마다 CPU상의 register 상태 (instruction pointer 등...)에 대한 정보를 어딘가에 저장하고 다시 읽어오는 등의 별도 작업 overhead가 발생합니다.  

여러 task를 concurrency하게 수행시 `hardware thread` 개수를 고려하는 것이 좋습니다.  
예를 들어 `Dual-core CPU`에서 4개의 task를 수행하게되면 다음 그림과 같이 `context switching`이 발생합니다.  

![그림 1.2](https://github.com/icysword/Study/wiki/cpp/ConcurrencyInAction/image/CiA_1.2.png)  


