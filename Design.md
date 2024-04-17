# Design
## Synchronizatioin
## Lock
## Scheduling
## Round-Robin
## MLFQ
## MoQ
## Feedback Queue

# Implement
## 구조체
### proc
### Queue

## 전역변수
### MLFQ
### MoQ
### ticks
### isMoQ
### monolock
### isMLFQ
### mlfqlock

## System calls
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
MoQ의 프로세스가 CPU를 독점하여 사용하도록 한다.
![image](https://github.com/LeeHyo-Jeong/OperatingSystem-Project02/assets/110414606/d0540218-24f5-4c89-a259-1221daea8cfe)

### unmonopolize
## Functions
### priority_boosting

## Scheduler

# Trouble Shooting

# Result