# Implement
## Structures
### proc
![image](https://github.com/LeeHyo-Jeong/OperatingSystem-Project02/assets/110414606/9e826f9b-87c2-4b81-b66a-a72d69a8fa9a)      
기존의 proc 구조체에서 새로 추가한 부분은 다음과 같다.<br><br>
`int priority`      
MLFQ 안에 있는 프로세스의 priority <br><br>
`int proctick`   
process가 자신의 job을 수행한 시간 <br>MLFQ에서 proctick이 queue의 time quantum보다 커지면 주어진 time quantum 내에 모든 job을 수행하지 못한 것이다. <br><br>
`int queuelevel`   
process가 들어가있는 MLFQ의 level <br><br>
`int isMoQ`   
process가 MoQ 안에 있어서 MoQ 스케줄링을 받을 대상인지 나타내는 flag <br><br>
`struct proc* next`   
queue 안에 있는 다음 프로세스를 가리키는 포인터이다. queue가 Linked list 형식이므로 다음 process를 찾을 때 사용된다.
<br>

### Queue
![image](https://github.com/LeeHyo-Jeong/OperatingSystem-Project02/assets/110414606/90045723-de9e-47e4-a6cd-29ddd2fdb932)   
Queue는 Linked list 형식으로 구현된다. 다음은 Queue의 대략적인 구조이다.   
![image](https://github.com/LeeHyo-Jeong/OperatingSystem-Project02/assets/110414606/d47df4e2-f6ad-4998-98d0-6b6afd0deeb9)      
`struct proc* front`<br>
Queue의 첫 번째 프로세스를 가리키는 포인터 <br><br>
`struct proc* rear` <br>
Queue의 마지막 프로세스를 가리키는 포인터 <br><br>
`int tq`<br>
Round Robin 스케줄링을 하는 큐(MLFQ)의 time quantum, MoQ에서는 사용되지 않는다. <br><br>
`int level`<br>
MLFQ의 level, MoQ에서는 사용되지 않는다.<br><br>
`int size`<br>
MoQ의 크기(MoQ에서 RUNNABLE한 프로세스의 개수), MLFQ에서는 사용되지 않는다.
<br><br>
구조체 내에서 proc 구조체가 갖는 next 필드를 이용해 프로세스간 연결을 해준다.

## Global Variables
### MLFQ
```
struct Queue mlfq[4]
```
mlfq는 다음과 같은 구조를 갖는다.<br>
![image](https://github.com/LeeHyo-Jeong/OperatingSystem-Project02/assets/110414606/5eb8c117-15d9-4b01-92fe-0b2ff311c719) <br>

MLFQ의 각 레벨별로 front, rear 프로세스를 갖고 같은 큐 내의 프로세스들은 연결되어있다. <br>
MLFQ에서는 Queue 구조체의 size 필드는 사용되지 않는다.

### MoQ
```
struct Queue moq
```
moq는 다음과 같은 구조를 갖는다. <br>
![image](https://github.com/LeeHyo-Jeong/OperatingSystem-Project02/assets/110414606/9590ffdd-27c5-4da1-a681-8f5c6812126b) <br>
MoQ는 front, rear 프로세스를 갖고 같은 큐 내의 프로세스들은 연결되어있다. <br>
MoQ에서는 Queue 구조체의 tq, level 필드는 사용되지 않는다.

### ticks
xv6 시스템 내에 선언되어있는 global tick이다. <br><br>
![image](https://github.com/LeeHyo-Jeong/OperatingSystem-Project02/assets/110414606/0b85c558-c7e7-4e44-94cd-fe7b6fa1f909) <br><br>
trap.c의 trap 함수에서 timer interrupt가 발생할 때마다 global tick인 ticks 변수를 1씩 증가시킨다.

### isMoQ
현재 MoQ 스케줄링이 일어나고 있는지 여부를 나타내는 flag 변수이다.
### monolock
isMoQ 변수에 대한 lock이다.
### isMLFQ
현재 MLFQ 스케줄링이 일어나고 있는지 여부를 나타내는 flag 변수이다.
### mlfqlock
isMLFQ 변수에 대한 lock이다.
<br><br>
![image](https://github.com/LeeHyo-Jeong/OperatingSystem-Project02/assets/110414606/26ea8119-bda5-4bef-89b3-16c1dc4ef24d) <br><br>
isMoQ, monolock, isMLFQ, mlfqlock 변수들을 trap.c에 전역변수로 선언하고 defs.h에서 extern 해주어서 다른 파일에서도 접근할 수 있게 하였다.
## System Calls
### yield
yield는 현재 실행중인 프로세스가 다른 프로세스에게 cpu를 양보하게 한다. <br>
Round Robin에서 프로세스가 주어진 time quantum을 모두 사용하면 호출되어 RUNNABLE 상태인 프로세스에게 cpu를 양보하게 된다. <br><br>
![image](https://github.com/LeeHyo-Jeong/OperatingSystem-Project02/assets/110414606/6f2b9cc5-92ad-4157-84d0-58a8853c465b)


### getlev
프로세스가 속한 큐의 레벨을 반환한다. <br>
MoQ에 속한 프로세스인 경우 99를 반환한다.<br><br>
![image](https://github.com/LeeHyo-Jeong/OperatingSystem-Project02/assets/110414606/a979ebcd-4885-48cf-8e35-c1b0b9a04b57) <br><br>
proc 구조체에 추가한 queuelevel 필드를 반환한다.

### setpriority
특정 pid를 가지는 프로세스의 priority를 설정한다.
priority 설정에 성공한 경우 0, 주어진 pid를 가진 프로세스가 없는 경우 -1, priority가 0과 10 사이의 정수가 아닌 경우 -2를 반환한다. <br><br>
![image](https://github.com/LeeHyo-Jeong/OperatingSystem-Project02/assets/110414606/5c3eec69-bd49-45d7-a4c3-199f79802f66) <br><br>
특정 pid를 갖는 프로세스를 찾기 위해 ptable을 조회한다. <br>
ptable은 시스템의 모든 프로세스에 대한 정보를 저장하는 구조체이다. ptable 구조체의 선언은 다음과 같다. <br><br>
![image](https://github.com/LeeHyo-Jeong/OperatingSystem-Project02/assets/110414606/b72877c6-9798-40e8-b3aa-120f1c7b15d8) <br><br>
ptable은 모든 프로세스에 의해 공유되므로 여러 프로세스가 동시에 이 테이블을 읽거나 수정할 경우 데이터의 일관성과 무결성이 손상될 수 있다. 따라서 ptable에 접근하기 전에 lock을 획득한다. lock을 얻은 후 ptable을 순회하며 특정 pid를 갖는 프로세스를 찾으면 priority를 설정해주고 0을 리턴한다. <br>
ptable을 모두 조회했는데 해당 pid를 갖는 프로세스가 없다면 -1을 리턴한다.


### setmonopoly
특정 pid를 가진 프로세스를 MoQ로 이동한다. 인자로 독점 자격을 증명할 암호를 받는다. <br>암호가 일치할 경우(2022077510), MoQ의 크기 즉, MoQ 내에 존재하는 RUNNABLE한 프로세스의 개수를 반환한다. pid가 존재하지 않는 프로세스인 경우 -1을 반환한다. 암호가 일치하지 않는 경우 -2를 반환한다. <br><br>
![image](https://github.com/LeeHyo-Jeong/OperatingSystem-Project02/assets/110414606/4f34867b-ecb6-4e65-9b5c-daa86bc79d93)
<br><br>
password가 일치하지 않는 경우 프로세스를 강제로 종료시키고 -2를 반환한다. <br>암호가 일치하는 경우 ptable을 순회하며 해당 pid를 가진 프로세스를 찾은 후 찾는다면 프로세스가 MoQ에 존재한다는 것을 나타내기 위해 isMoQ 필드를 1로 변경하고 MoQ의 크기를 반환한다. 
### monopolize
MoQ의 프로세스가 CPU를 독점하여 사용하도록 한다. <br><br>
![image](https://github.com/LeeHyo-Jeong/OperatingSystem-Project02/assets/110414606/d0540218-24f5-4c89-a259-1221daea8cfe)<br><br>
monopolize가 호출되었음을 알리기 위해 전역변수 isMoQ를 1로 바꾸고 isMLFQ를 0으로 바꾼다. 두 변수는 모든 프로세스가 공유하는 변수이므로 변경하는 코드 앞뒤로 lock을 걸어준다. 
### unmonopolize
독점적 MoQ 스케줄링을 중지하고 기존의 MLFQ 스케줄링으로 돌아간다. <br><br>
![image](https://github.com/LeeHyo-Jeong/OperatingSystem-Project02/assets/110414606/85cce3c4-c3ab-488a-9bb2-d025d781e769) <br><br>
MoQ 스케줄링을 중지해야 하므로 전역변수 isMoQ를 0으로 변경한다. 이후 moq에서 실행이 모두 종료된 ZOMBIE 상태의 프로세스들을 제거하기 위해 moq를 순회하며 dequeue한다. 여기서도 마찬가지로 순회하기 전에 moq에 lock을 얻고 순회 후 lock을 해제한다. MLFQ 스케줄링으로 돌아가기 전에 isMLFQ를 1로 변경해 스케줄러에게 알리고 global tick을 0으로 변경한다.

## Functions
### priority_boosting
### enqueue
### dequeue
### move
### moq_dequeue
### moq_move

## Scheduler
### Entire Scheduler
### MLFQ Scheduler
### MoQ Scheduler