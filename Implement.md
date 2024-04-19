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
starvation을 막기 위해 global tick이 100 ticks가 될 때마다 모든 프로세스들을 L0 큐로 재조정한다. priority boosting이 일어날 때 모든 프로세스들의 time quantum은 초기화된다.<br><br>
![image](https://github.com/LeeHyo-Jeong/OperatingSystem-Project02/assets/110414606/271b6496-1d6a-41e0-81d5-76303cb96fb8) <br><br>
trap.c의 trap 함수에서 timer interrupt가 올 때마다 global tick을 1씩 증가시키다가 global tick이 100이 되면 priority_boosting을 호출한다. MoQ를 스케줄링 하는 동안은 priority boosting이 발생하지 않으므로 `if(isMoQ == 0 && ticks >= 100)`을 만족할 때만 호출한다. priority_boosting 함수는 다음과 같다. <br><br>
![image](https://github.com/LeeHyo-Jeong/OperatingSystem-Project02/assets/110414606/40702344-7c19-41c2-aceb-5c0f0990cdbc)
<br><br>
ptable을 순회하며 L1, L2, L3 레벨에 있는 모든 프로세스들을 해당 큐에서 L0 큐로 이동시킨다. 이 때 모든 프로세스들의 time quantum을 초기화한다. 그리고 L1, L2, L3 큐를 비워준다.

### enqueue
allocproc <br><br>
프로세스를 MLFQ에 넣어주기 위한 함수이다. parameter로 프로세스와 들어갈 MLFQ의 레벨을 받는다.<br>
![image](https://github.com/LeeHyo-Jeong/OperatingSystem-Project02/assets/110414606/4d03dbeb-32aa-4567-b2d5-08350e9b6bf9) <br><br>
priority boosting이 일어날 때 프로세스의 동기화에 문제가 생기는 것을 방지하기 위해 프로세스의 queuelevel이 -1인지 검사한다. queuelevel이 -1인 프로세스는 다음과 같다. <br>
* 큐에서 dequeue된 프로세스
* allocproc 함수에 의해 새롭게 할당된 프로세스 <br>

프로세스가 이 둘 중 하나의 상태가 아니라면 enqueue가 잘못 호출된 것이므로 함수의 실행을 종료시킨다. <br>
또한 프로세스가 들어갈 수 있는 레벨은 L0에서 L3까지이므로, 레벨의 범위가 맞지 않는다면 실행을 종료시킨다. <br>
정상적으로 호출되었다면 프로세스를 해당하는 레벨의 MLFQ에 넣어주고 queuelevel을 level로, proctick(process time quantum)을 0으로 초기화한다.

### dequeue
프로세스를 MLFQ에서 빼내기 위한 함수이다. parameter로 프로세스와 프로세스가 속해있는 queue를 받는다. <br><br>
![image](https://github.com/LeeHyo-Jeong/OperatingSystem-Project02/assets/110414606/c89ad0ca-e0c9-4bba-a96a-fd22312d15ec) <br><br>
프로세스가 인자로 받은 큐에 존재하지 않거나 비어있는 큐라면 함수의 실행을 종료시킨다. <br>
아니라면 큐의 rear에 프로세스를 넣어준다. <br>
동기화를 위해 MLFQ에 접근할 때는 lock을 얻고, 접근이 끝나면 lock을 해제한다. dequeue가 성공적으로 일어났다면 queuelevel을 -1로 바꾸어 이후 enqueue되어 스케줄링 될 수 있도록 한다.

### move
프로세스를 한 MLFQ에서 빼내서(dequeue) 다른 레벨의 MLFQ로 이동(enqueue)시킨다.
### moq_dequeue
MoQ에서 프로세스를 빼내기 위한 함수이다.<br><br>
![image](https://github.com/LeeHyo-Jeong/OperatingSystem-Project02/assets/110414606/c738b87e-fca6-41b6-adb2-27a9b4e01ce7) <br>
프로세스가 MoQ에 있지 않다면 함수를 강제로 종료시킨다. <br>
아니라면 MoQ에서 빼내고 프로세스의 isMoQ를 0으로 변경한다. 마찬가지로 MoQ에 접근할 때는 lock을 얻고 접근이 끝나면 lock을 해제한다.

### moq_move
setmonopoly를 호출해서 프로세스를 MoQ로 이동시킬 때 사용된다. <br><br>
![image](https://github.com/LeeHyo-Jeong/OperatingSystem-Project02/assets/110414606/44976c6c-a95f-41c0-9274-0392527f1b24) <br><br>
프로세스를 MoQ로 이동하기 전에 기존에 프로세스가 존재하던 MLFQ에서 dequeue한다. 이 때 dequeue가 성공적으로 이루어졌다면 프로세스의 queuelevel이 -1이어야한다. 따라서 dequeue 이후 프로세스의 queuelevel이 -1이 아니라면 함수를 강제로 종료한다.    
이후 프로세스를 MoQ에 집어넣고 MoQ의 크기를 1만큼 증가시킨다. 프로세스의 isMoQ를 1로 바꾸어 MoQ 스케줄링의 대상이 된다는 것을 나타내고 queuelevel을 99로 변경시켜준다.


## Scheduler
![image](https://github.com/LeeHyo-Jeong/OperatingSystem-Project02/assets/110414606/7fea9e9a-48cf-4b8f-bef4-0a4c503f9a13) <br><br>
main.c의 mpmain 함수에서 프로세스들이 공통으로 사용하는 CPU를 초기화하고 proc.c의 scheduler 함수를 호출해 프로세스 스케줄링을 시작한다. <br><br>
### Entire Scheduler
전체 scheduler 코드는 다음과 같다.
<details>
<summary>scheduler 코드 보기</summary>

```c
void scheduler(void){
	struct proc* p = 0;
	struct cpu* c = mycpu();
	// there is no process which is using this cpu
	c->proc = 0;

	// set up time quantum and level for each queue
	for(int i = 0 ; i < 4 ; i++){
		mlfq[i].tq = 2 * i + 2;
		mlfq[i].level = i;
	}

	for(;;){
		// check if monopolize called
		// if monopolize called, execute MoQ scheduler
		if(isMoQ == 1 && isMLFQ == 0) {
       			for(p = moq.front ; p != 0 ; p = p->next){
                		if(p->state != RUNNABLE) continue;
        			
                		// run the process in MoQ
				// to switch context, acquire ptable lock
				acquire(&ptable.lock);
                		c->proc = p;
                		switchuvm(p);
                		p->state = RUNNING;
                		swtch(&(c->scheduler), p->context);
                		switchkvm();
				release(&ptable.lock);

                		c->proc = 0;

				if(p->state == ZOMBIE){
					moq_dequeue(p);
				}
				
				// if MoQ is empty, call unmonopolize
				if(moq.front == 0){
					unmonopolize();
				}
        		}
		}

		// if monopolize not called
		// execute MLFQ scheduler
		else if(isMLFQ == 1 && isMoQ == 0){
			sti();
			
			acquire(&ptable.lock);
			for(int level = 0 ; level < 3 ; level++){
                        	for(p = mlfq[level].front ; p != 0 ; p = p->next){
                                	if(p->state != RUNNABLE) continue;
			
					// run the process
					c->proc = p;
					switchuvm(p);
					p->state = RUNNING;
					p->proctick++;
                               		swtch(&(c->scheduler), p->context);
					switchkvm();

                                	// process done running
                                	c->proc = 0;
							
                        	        // if the process end up its job during time quantum
                        	        if(p->state == ZOMBIE){
                        	                dequeue(p, &mlfq[level]);
                        	        }

					// to avoid moving SLEEPING process, check if the process if RUNNABLE
					else if(p->state == RUNNABLE){
                        	        	// L0 process used up its time quantum
                        	        	// and it has even pid
						if(p->queuelevel == 0 && p->proctick >= mlfq[0].tq){ 
							if(p->pid % 2 == 0){
								move(p, 2);
							}
                                			// it has odd pid
                                			else if(p->pid % 2 != 0){
							 	move(p, 1);
							}
						}	
						else if(p->queuelevel == 1 && p->proctick >= mlfq[1].tq){
							move(p, 3);
						}
						else if(p->queuelevel == 2 && p->proctick >= mlfq[2].tq){
							move(p, 3);
						}
                        		}
				}
			}

			// L3
			if(mlfq[3].front != 0 && mlfq[1].front == 0 && mlfq[2].front == 0){
				struct proc* max = mlfq[3].front;
				struct proc* find = 0;
				
				int max_priority = max->priority;

				// find a process that has maximum priority in L3
				for(find = mlfq[3].front ; find != 0 ; find = find->next){
					if(find->state != RUNNABLE) continue;
					if(find->priority > max_priority){
						max_priority = find->priority;
						max = find;
					}
				}		
			
				if(max == 0){
					release(&ptable.lock);
					continue;			
				}

				// run the process
                        	c->proc = max;
                        	switchuvm(max);
                        	max->state = RUNNING;
                        	max->proctick++;
                        	swtch(&(c->scheduler), max->context);
                        	switchkvm();
                        	      
				// process done running
                        	c->proc = 0;
                	
		        	// if the process end up its job during time quantum
                	        if(max->state == ZOMBIE){
                        	    	dequeue(max, &mlfq[3]);
                        	}
			
				// if the process has used up its time quantum
				if(max->state == RUNNABLE && max->proctick >= mlfq[3].tq){
					max->proctick = 0;
					setpriority(max->pid, (max->priority)-1);
				}
			}
                	release(&ptable.lock);
		}
	}
}
```
</details>

### MoQ Scheduler
scheduler 함수 내에서 MoQ 스케줄러 파트는 다음과 같다. <br>
```c
        // check if monopolize called
        // if monopolize called, execute MoQ scheduler
	if(isMoQ == 1 && isMLFQ == 0) {
                for(p = moq.front ; p != 0 ; p = p->next){
              	if(p->state != RUNNABLE) continue;
        			
                // run the process in MoQ
		// to switch context, acquire ptable lock
		acquire(&ptable.lock);
                c->proc = p;
                switchuvm(p);
                p->state = RUNNING;
                swtch(&(c->scheduler), p->context);
                switchkvm();
		release(&ptable.lock);

                c->proc = 0;

		if(p->state == ZOMBIE){
			moq_dequeue(p);
		}
				
		// if MoQ is empty, call unmonopolize
		if(moq.front == 0){
			unmonopolize();
		}
        }
}

```
scheduler에서 무한루프를 돌며 monopolize가 호출되면 MoQ 스케줄러를 실행한다. monopolize가 호출되어 isMoQ가 1이 되고 isMLFQ가 1이 되면 위의 코드를 실행한다.   
MoQ를 순회하며 RUNNABLE한 프로세스를 찾고 FCFS 방식으로 스케줄링한다. MoQ 내의 프로세스가 모두 실행되어 MoQ가 비게 되면 unmonopolize를 호출해 다시 MLFQ 스케줄링으로 돌아간다. <br>

### MLFQ Scheduler
scheduler 함수 내에서 MLFQ 스케줄러 파트는 다음과 같다. <br>
```c
        // if monopolize not called
        // execute MLFQ scheduler
        else if(isMLFQ == 1 && isMoQ == 0){
		sti();
			
		acquire(&ptable.lock);
		for(int level = 0 ; level < 3 ; level++){
                        for(p = mlfq[level].front ; p != 0 ; p = p->next){
                                if(p->state != RUNNABLE) continue;
			
				// run the process
				c->proc = p;
				switchuvm(p);
				p->state = RUNNING;
				p->proctick++;
                               	swtch(&(c->scheduler), p->context);
				switchkvm();

                                // process done running
                                c->proc = 0;
							
                        	// if the process end up its job during time quantum
                        	if(p->state == ZOMBIE){
                        	        dequeue(p, &mlfq[level]);
                        	}

				// to avoid moving SLEEPING process, check if the process if RUNNABLE
				else if(p->state == RUNNABLE){
                                	// L0 process used up its time quantum
                       	        	// and it has even pid
					if(p->queuelevel == 0 && p->proctick >= mlfq[0].tq){ 
						if(p->pid % 2 == 0){
							move(p, 2);
						}
                               			// it has odd pid
                               			else if(p->pid % 2 != 0){
						 	move(p, 1);
						}
					}	
					else if(p->queuelevel == 1 && p->proctick >= mlfq[1].tq){
						move(p, 3);
					}
					else if(p->queuelevel == 2 && p->proctick >= mlfq[2].tq){
						move(p, 3);
					}
                       		}
			}
		}

		// L3
		if(mlfq[3].front != 0 && mlfq[1].front == 0 && mlfq[2].front == 0){
			struct proc* max = mlfq[3].front;
			struct proc* find = 0;
				
			int max_priority = max->priority;

			// find a process that has maximum priority in L3
			for(find = mlfq[3].front ; find != 0 ; find = find->next){
				if(find->state != RUNNABLE) continue;
				if(find->priority > max_priority){
					max_priority = find->priority;
					max = find;
				}
			}		
			
			if(max == 0){
				release(&ptable.lock);
				continue;			
			}

			// run the process
                       	c->proc = max;
                       	switchuvm(max);
                       	max->state = RUNNING;
                       	max->proctick++;
                       	swtch(&(c->scheduler), max->context);
                      	switchkvm();
                        	      
			// process done running
                       	c->proc = 0;
                	
		       	// if the process end up its job during time quantum
                        if(max->state == ZOMBIE){
                       	    	dequeue(max, &mlfq[3]);
                       	}
		
			// if the process has used up its time quantum
			if(max->state == RUNNABLE && max->proctick >= mlfq[3].tq){
				max->proctick = 0;
				setpriority(max->pid, (max->priority)-1);
			}
		}
               	release(&ptable.lock);
	}
}
```
monopolize가 호출되었는지 확인하고, 호출되지 않았다면 MLFQ 스케줄링을 시작한다. <br>
L0에 RUNNABLE한 프로세스가 없으면 L1, L1에 RUNNABLE한 프로세스가 없으면 L2, L1 및 L2에 RUNNABLE한 프로세스가 없으면 L3를 스케줄링한다.<br>
L0->L1->L2 순으로 큐에서 RUNNABLE한 프로세스를 찾고 프로세스에게 CPU를 주어서 실행시키고 프로세스의 tick을 1만큼 증가시킨다. 프로세스가 run을 끝냈을 때 ZOMBIE상태라면 자신의 job을 끝낸 것이므로 큐에서 빼낸다. <br><br>
프로세스가 실행되는 중에 sleep system call이 와서 프로세스가 SLEEPING 상태가 될 수 있다. 프로세스가 SLEEPING 상태라면  이동시켜서는 안되므로 프로세스의 state가 RUNNABLE인지 다시 한 번 확인한다. <br>
만약 L0에 존재하는 프로세스가 주어진 time quantum을 모두 사용하고도 job을 끝내지 못했다면 홀수 pid를 가진 프로세스는 L1으로, 짝수 pid를 가진 프로세스는 L2로 이동시킨다. <br>
L1 또는 L2에 존재하는 프로세스가 time quantum을 모두 사용하고도 job을 끝내지 못했다면 L3로 이동시킨다.
<br><br>
L1과 L2에 RUNNABLE한 프로세스가 존재하지 않는다면 L3 스케줄링을 시작한다. <br>
L3는 priority가 높은 프로세스부터 스케줄링하므로, 큐를 순회하며 priority가 높은 프로세스를 찾고 CPU를 주어서 실행시킨다. <br>
L3도 마찬가지로 프로세스의 수행이 끝나 ZOMBIE 상태가 되면 큐에서 빼내준다. <br><br>
만약 L3에 존재하는 프로세스가 time quantum을 사용하고도 job을 끝내지 못했다면 priority를 1만큼 낮추어준다. <br>
global tick이 100이 될 때마다 priority boosting을 호출하므로 priority가 낮은 프로세스가 다른 프로세스에 의해 실행되지 못하는 starvation 문제는 없어진다.
