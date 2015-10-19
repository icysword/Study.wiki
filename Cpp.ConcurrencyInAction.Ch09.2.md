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

- 기본적으로 std::thread를 이용하고, interruption handling에 일부만 구현하면 됩니다.
- thread 입장에서 뭐가 필요할까요 ?
  - `나(thread)는 여기서 interrupt 처리를 해도 된다.` 는 바로 그 interruption point가 중요합니다.
  - 다른 추가 정보 없이 (parameter 없이) 동작하는 함수 `interruption_point()` 을 추가해 보도록 하겠습니다.
  - thread의 상태를 저장하는 local 변수를 선언하여서 thread가 시작될 때 set 한 다음에 interruption_point() 함수에서 그 값을 제어하도록 구현 하면 됩니다.
- thread_local flag가 필요하기 때문에 일반적인 std::thread를 그대로 사용할 수 없습니다.
  - interruptible_thread를 제어하기 위해서는 이 변수가 필수적입니다.
  - std::thread가 시작되기전에 이 기능이 수행되도록 constuctor로 감싸야 합니다.

```C++
class interrupt_flag
{
public:
    void set();
    bool is_set() const;
};

thread_local interrupt_flag this_thread_interrupt_flag; // #1

class interruptible_thread
{
    std::thread internal_thread;
    interrupt_flag* flag;
public:
    template<typename FunctionType>
    interruptible_thread(FunctionType f)
    {
        std::promise<interrupt_flag*> p;               // #2
        internal_thread = std::thread([f, &p] {        // #3
                p.set_value(&this_thread_interrupt_flag);
                f();                                   // #4
            });
        flag = p.get_future().get();                   // #5
    }
    void interrupt()
    {
        if (flag)
        {
            flag->set();                               //#6
        }
    }
};
```



