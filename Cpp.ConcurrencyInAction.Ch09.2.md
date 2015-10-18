### 9.2 Interrupting threads

- long-running thread를 정지시키는데는 singnal로 처리하는 것이 좋습니다.
  - thread pool에 의해 동작중인 thread가 있는 상태에서 thread pool을 해제해야 할 경우
  - thread 동작을 사용자가 명시적으로 취소할 경우
  - 기타 다른 상황들에서 이런 작업이 필요한 경우가 있습니다.

- 어떤 상황이든 그 처리 방법은 같습니다.
  - thread의 처리가 원래대로 종료시점까지 실행되기 전에 signal을 보내서, 더 이상 실행되지 않고 빠져나오게 해야 합니다.

- 각각의 경우별로 구현을 해도 되지만, 우리 그러지 맙시다. 예 ?
  - thread 관련 구현은 의도대로 잘 되지 않을 경우가 많아서 제대로 돌아가는지 확인을 해야 합니다.
  - 하지만, 일반적인 메커니즘으로 구현하면, 한번만 검증을 제대로 마친 뒤 계속해서 믿고 쓸 수 있습니다.

- C++11에서 interrupting thread와 관련된 기능을 제공해주지는 않습니다.
  - 하지만 어렵지 않게 구현할 수 있습니다.
  - interrupting thread를 보기전에 먼저 thread의 시작 및 interrupt에 대한 interface 부터 살펴보기로 하겠습니다.

#### 9.2.1 Launching and interrupting another thread

- 우선 external interface부터 생각해 보겠습니다.
  - thread가 interrupt 가능하게 하기 위해서는 뭐가 필요할까요 ?
  - 당연히 std::thread 에 interrupt() 함수를 추가해야 합니다.

```C++
class interruptible_thread
{
public:
    template<typename FunctionType>
    interrputible_thread(FunctionType f);
    void join();
    void detach();
    bool joinable() const;
    void interrput();
};
```

