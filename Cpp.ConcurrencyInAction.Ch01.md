### 1. `Concurrency`의 이해와 `C++ Thread`의 역사  

1998년 `C++98` 표준안 이후 13년 만인 2011년에 `C++11`표준이 만들어 졌습니다.  
`C++11`은 C++을 좀 더 쉽고 생산성 높게 만들었습니다.  
그 표준안 중에는 `Multi-threading` 도 포함되어 있습니다.  
`C++11`에서 재공하는 `Thread Library`를 사용하면 platform 별로 따로 구현할 필요없이 하나의 code로 모든 platform에서 동일하게 동작하는 `Multi-threading program`의 개발이 가능합니다.  

#### 1.1 `Concurrency`란 ?  

둘 이상의 분리된 작업을 동시에 수행하는 것을 뜻합니다.  