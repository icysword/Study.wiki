## 2. thread 관리  

- 이번에 다룰 내용  
  + thread를 실행시키는 여러 가지 방법
  + thread가 끝나기를 기다리는 것과 실행되도록 내버려 두는 것의 비교
  + thread의 식별자 구분  

C++ Standard Library를 사용하면 std::thread 객체의 기능만으로도 thread 처리에 필요한 기능 대부분을 사용할 수 있습니다.  

### 2.1 기본적인 thread 관리  

모든 C++ 프로그램은 최소 1개의 thread ( `main()` )를 생성합니다.  
그런 다음 다른 함수를 실행시키는 thread를 실행 할 수 있습니다.  
main() 이 return 하면 프로그램이 종료하게 되듯이, thread로 실행한 함수가 return 하면 thread가 종료됩니다.  
특정 thread가 종료될 때까지 기다리는 것도 가능합니다. (ch.01의 예제에서 이미 해당 code가 소개되었습니다.)  

#### 2.1.1 thread 실행  





