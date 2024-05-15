# Design
## Synchronizatioin
multitasking 환경에는 여러 프로세스(또는 스레드)가 공유하는 자원이 있다.<br>이 때 race condition이 발생하면 공유 자원의 신뢰성이 떨어진다.<br>이 문제를 해결하기 위한 메커니즘이 synchronization이다. <br><br>
critical section은 프로세스가 공유 자원에 접근하는 영역이다. <br>synchronization 메커니즘을 이용해 critical section에 한 번에 하나의 프로세스만 접근할 수 있도록 하여 race condition을 막는다.
## Race condition
여러 프로세스가 공유 자원에 동시에 접근할 때 접근 순서에 따라 실행 결과가 달라질 수 있는 상황을 일컫는다.<br> race condition은 공유 자원의 일관성을 해칠 수 있다.
## Lock
동시에 하나의 프로세스만이 특정한 코드 영역이나 자원에 접근할 수 있도록 하는 synchronization 도구이다.<br>xv6에서는 acquire()와 release()를 사용해 Lock을 구현하고, 이를 통해 critical section에 대한 동시 접근을 제어한다.
```C
// only one process or thread can access the code section (critical section) 
// between acquire and release

acquire(&lock);
...
release(&lock);
```

## Scheduling
스케줄링은 운영체제가 프로세스에 CPU를 할당하는 방법을 정의한다.<br>스케줄러는 CPU 자원이 여러 프로세스에게 공정하게 분배되도록 보장한다.

## Round-Robin
시분할 시스템을 위해 설계된 스케줄링이다. <br>프로세스들 사이에 priority를 두지 않고, 순서대로 time quantum만큼 CPU를 할당하는 방식이다.<br>
CPU 자원을 사용할 수 있는 기회를 프로세스들에게 공정하게 부여하기 위한 방법으로, 프로세스가 주어진 time quantum을 모두 사용하면 timer device로부터 interrupt가 와서 ready queue의 끝으로 밀려나게 된다. <br><br>
RR은 context switch의 overhead가 있지만 특정 프로세스의 독점을 방지할 수 있고, 응답이 빨라야 하는 실시간 시스템에 적합하다. 

## Multi-Level Feedback Queue
MLFQ는 여러 계층의 큐를 가지며, 우선순위가 높은 큐부터 작업을 처리한다.<br>
MLFQ는 다음 두 가지 문제를 해결하기 위해 고안됐다.
* 짧은 작업(e.g. I/O bound job)에게 먼저 CPU를 준다.
* 응답이 빨라 보이도록 한다. 

MLFQ는 큐 간의 스케줄링 알고리즘, 큐 내에서 프로세스의 스케줄링 알고리즘이 존재한다.<br>
이번 project에서 MLFQ는 L0~L3 총 4개의 큐로 이루어져 있고, 수가 작을수록 우선순위가 높은 큐이다.<br><br>
스케줄러는 우선순위가 높은 큐의 프로세스부터 스케줄링 한다. <br>
L0, L1, L2는 Round Robin 정책을 따르고, L3은 priority 스케줄링을 한다.<br>
L0 큐에서 실행된 프로세스가 time quantum을 모두 사용했을 때 pid(process id)가 홀수인 프로세스들은 L1 큐로 내려가고, pid가 짝수인 프로세스들은 L2 큐로 내려간다. L1이나 L2 큐에서 실행된 프로세스가 time quantum을 모두 사용했을 때 프로세스는 L3 큐로 내려가게 된다.
## Monopoly Queue
사용자의 요청에 따라 CPU 자원을 길게 사용해야 할 프로세스가 있을 수 있다. 해당 프로세스들의 스케줄링을 위해 FCFS 정책을 따르는 Monopoly Queue가 존재한다. <br>
MoQ에 속한 프로세스들은 평소에는 스케줄링 되지 않다가 monopolize 시스템 콜이 호출되면 즉시 스케줄링 된다. <br>
* 먼저 큐에 들어온 프로세스가 먼저 스케줄링 된다.
* MoQ를 스케줄링 하는 동안 priority boosting은 발생하지 않는다.

## Process State
모든 프로세스는 항상 다음 상태들 중 하나의 상태로 존재한다.<br><br>
`new`   
프로그램이 커널에 PCB를 부여받은 상태   
운영체제는 프로세스를 생성한 후 주기억장치 공간이 여유로운지 확인하고 <br>공간이 충분하면 프로세스 주소 공간을 할당한 후 프로세스를 Ready 상태로 바꾸어준다.
<br><br>
`Ready`   
실행 가능한 준비 상태, CPU가 주어지면 언제든 실행될 수 있다.

`Running`   
CPU에 의해 현재 실행 중인 상태
<br><br>
`Waiting`   
프로세스가 실행되다가 할당받은 CPU를 반납하고 I/O 작업이 완료되어 interrupt가 올 때까지 대기하는 상황

`Terminated`   
프로그램 실행이 종료
<br><br>
![image](https://github.com/LeeHyo-Jeong/OperatingSystem-Project02/assets/110414606/5799df56-7f51-4b99-a06f-fcc3ebd02862)


