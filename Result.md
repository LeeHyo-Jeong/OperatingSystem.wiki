proc.c에는 scheduler 함수가 두 개 존재한다. 하나는 기존에 xv6에 구현되어있던 기본 스케줄러이고, 다른 하나는 내가 구현한 MLFQ와 MoQ 스케줄러이다. 컴파일러가 하나의 스케줄러만 보도록 조건부 컴파일을 이용하였다. 
```c
#ifdef MLFQ_MOQ
void scheduler(void){
  ...
}

#else
void
scheduler(void)
{
  ...
}
#endif
```
해당 프로젝트에서는 CMake를 사용하므로 Makefile을 다음과 같이 수정했다.
```Makefile
# Try to infer the correct QEMU
ifndef QEMU
QEMU = $(shell if which qemu > /dev/null; \
...
endif

SCHED_TYPE = DEFAULT

CC = $(TOOLPREFIX)gcc
...
CFLAGS = -fno-pic -static -fno-builtin -fno-strict-aliasing -O2 -Wall -MD -ggdb -m32 -Werror -fno-omit-frame-pointer
CFLAGS += -D$(SCHED_TYPE)
...
```

### Inputs
다음 명령어를 차례대로 입력한다.
```
make clean
```
```
make SCHED_TYPE=MLFQ_MOQ
```
```
make fs.img
```
```
./bootxv6.sh
```
<br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br>

Test에서 각 프로세스는 자신이 속해 있는 큐의 레벨(L0~L3 및 MoQ)를 각각 카운트한다. Test의 결과는 다음과 같다.
### Test1
![image](https://github.com/LeeHyo-Jeong/OperatingSystem-Project02/assets/110414606/b0ecb7c7-a9d2-4b1e-8086-363987354aa5) <br>
![image](https://github.com/LeeHyo-Jeong/OperatingSystem-Project02/assets/110414606/42c68f5f-e7e0-4699-a9d1-b3daca1411b5) <br><br>
모든 프로세스가 자신에게 주어진 time quantum을 전부 쓰고 비슷한 시기에 낮은 레벨로 내려가므로 비슷한 시기에 끝나게 된다.<br>
L0에서 pid가 홀수인 프로세스는 L1으로, 짝수인 프로세스는 L2로 내려가는데 L1 큐가 L2 큐보다 우선순위가 높으므로 pid가 홀수인 프로세스가 대체로 먼저 끝나게 된다.

### Test2
![image](https://github.com/LeeHyo-Jeong/OperatingSystem-Project02/assets/110414606/18065007-f0a8-4b8e-a512-5f28008aaadf)
<br>
![image](https://github.com/LeeHyo-Jeong/OperatingSystem-Project02/assets/110414606/f97c7b7b-ef14-41f7-bbf6-946d1ab45339)
<br><br>
pid가 큰 프로세스에게 더 높은 우선순위를 부여한다. pid가 큰 프로세스가 더 먼저 끝날 확률이 높다.
<br><br><br><br><br><br><br>

### Test3
![image](https://github.com/LeeHyo-Jeong/OperatingSystem-Project02/assets/110414606/2daaa298-bb26-45d7-8378-f6de9d1f2ea8) <br>
![image](https://github.com/LeeHyo-Jeong/OperatingSystem-Project02/assets/110414606/4699896a-e90a-4f16-b1a4-dbadc80abb77)
<br><br>
pid가 큰 프로세스에게 더 높은 우선순위를 부여한다. <br>
각 프로세스는 loop를 돌 때마다 sleep 시스템 콜을 호출한다. sleep 상태에 있는 동안은 스케줄링 되지 않고 다른 프로세스가 실행될 수 있기 때문에 거의 동시에 작업을 마무리하게 된다. <br>
프로세스가 대부분 L0에 머무르기 때문에 pid가 작은 프로세스가 먼저 끝날 확률이 높다.
<br><br><br><br><br>
### Test4
![image](https://github.com/LeeHyo-Jeong/OperatingSystem-Project02/assets/110414606/7fcad684-680d-4f8b-9d05-c1fbce5f4fdb)
<br>
![image](https://github.com/LeeHyo-Jeong/OperatingSystem-Project02/assets/110414606/346d3acb-2882-4b3b-9714-89c87d887bc8)
<br><br>
pid가 홀수인 프로세스를 MoQ에 저장한다. 새로운 프로세스가 추가될 때마다 MoQ에 존재하는 프로세스의 개수를 출력한다. <br>
마지막 자식 프로세스(pid 36)은 monopolize를 호출하고 exit()를 호출한다. <br>
MoQ에 존재하는 프로세스들은 FCFS 방식으로 스케줄링 되므로 pid가 작은 프로세스가 먼저 종료된다.<br>
이후 기존 MLFQ 스케줄링으로 돌아와 나머지 프로세스들을 실행한다.


<br>