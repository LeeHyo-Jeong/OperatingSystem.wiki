# [Design]

## Virtual memory
기존의 메모리 관리 기법은 프로세스가 실행되려면 프로세스의 전체 address space를 메모리에 로드해야 했다.  
그러나 프로세스의 address space에는 프로그램을 실행하는 동안 실행되지 않을 부분이 존재하며,   
배열이나 테이블과 같은 자료구조들은 실제로 필요한 양보다 더 많은 양의 메모리를 할당 받는다.   
이러한 상황들을 보았을 때 CPU가 참조하는 영역은 매우 제한적이며, 프로세스의 모든 부분이 항상 동시에 필요하지는 않다는 것을 알 수 있다.
따라서 **Virtual memory**가 도입되었다.  
   
**Virtual memory**란, 메모리가 실제 메모리보다 많아 보이게 하는 기술로, 어떤 프로세스가 실행될 때 메모리에 해당 프로세스 전체가 올라가지 않더라도 실행이 가능하다는 점에 착안하여 고안된 메모리 기법이다.  
실제 메모리에는 프로세스의 address space 중 CPU가 접근하는 부분만 올리고, 현재 접근 되지 않는 부분은 올리지 않는다.  
프로세스와 CPU는 logical address space만 알고 있고, OS가 virtual memory 기법을 통해 프로그램의 logical address space에서 필요한 부분만 physical addres space에 적재하고 직접적으로 필요하지 않은 부분은 디스크에 저장하게 된다.  
따라서 프로세스의 logical address space와 physical address space가 분리된다.

## Copy on Write
Virtual memory의 장점 중 하나는 프로세스 생성이 매우 효율적으로 일어난다는 점이다.  
기존의 fork는 자식 프로세스가 부모 프로세스의 address space를 생성해야 했다. 이러면 메모리에 두 프로세스의 내용이 같은 address space가 중복으로 올라가게 되어 공간을 낭비하게 되고, memory copy가 일어나므로 매우 느리다.  
그러나 virtual memory를 사용하면 이 문제를 해결할 수 있게 된다.  
fork 호출 시 부모 프로세스의 address space를 복사하는 것이 아니라 page table을 복사한다. 그러면 두 프로세스의 page table이 같은 physical address를 가리키게 된다. 따라서 부모와 자식 프로세스의 각 logical address space에서는 서로 자신만의 독립적인 address space가 있는 것처럼 보이지만, 실제로는 메모리에 올라가있는 부모 프로세스의 read only로 설정한 후 그 address space를 자식 프로세스가 공유하게 된다.  
  
이후 부모 또는 자식 프로세스에서 memory에 write할 때 바로 page table이 가리키는 physical address에 write하게 되면 한 프로세스에서 바꾼 값이 다른 프로세스에서도 반영이 되므로 문제가 생긴다. 따라서 **Copy on Write**이 도입되었다. 
  
**Copy on Write**란 부모 또는 자식 프로세스가 공유된 페이지에 write를 시도할 때 그 페이지의 복사본을 만들어 그 곳에다 값을 쓰게 하도록 하는 메커니즘이다. CoW의 자세한 과정은 다음과 같다.
* 공유 페이지에 write를 시도하면 page fault가 발생한다.
* page fault handler는 공유 페이지의 복사본을 만들어 메모리에 할당한다.
* 새롭게 복사한 페이지에 write한다.
* write를 시도한 프로세스의 page table entry를 업데이트 하여 새로운 페이지를 가리키도록 한다.

<img src="https://github.com/LeeHyo-Jeong/OperatingSystem/assets/110414606/41ed1b14-1a73-44df-b8e4-9238d5a5a87e" width=60% height=60%/> <br>

*프로세스들이 페이지를 공유하는 상황*
<br>
<img src="https://github.com/LeeHyo-Jeong/OperatingSystem/assets/110414606/4c0e89e0-2529-473d-8e1b-d76e31cd36c5" width=60% height=60%/> <br>

*copy를 생성한 후 copy된 페이지에 write*


# [Implement]
## Macro
### PGSHIFT
mmu.h에 다음과 같이 정의했다.
```c
#define PGSHIFT 12
```
xv6에서 한 페이지의 크기는 4KB = 2^12 byte 이므로 PGSHIFT 값을 12로 정의했다.  

## Variables
### pageref
kalloc.c에 페이지 참조 횟수를 나타내는 pageref 배열을 선언하였다.
```c
int pageref[PHYSTOP >> PGSHIFT];
```
PHYSTOP은 최대로 사용 가능한 물리 메모리의 끝 주소를 나타낸다.  
이전에 언급했듯, xv6에서 한 페이지의 크기는 4KB이므로  
PHYSTOP >> PGSHIFT, 즉 `PHYSTOP / PGSHIFT = 전체 사용 가능한 페이지 개수`를 나타낸다.  
  
pageref의 각 요소는 해당 페이지를 가상 주소 공간에 매핑한 프로세스의 수 (페이지 참조 횟수)를 나타낸다.  
페이지 참조 횟수는 free page가 어떤 프로세스에 의해 할당될 때 1로 설정되고, 추가 프로세스가 이미 존재하는 페이지를 가리킬 때 참조 횟수가 증가한다.  
프로세스가 더 이상 페이지를 가리키지 않아 pageref가 0이 되었을 때만 페이지를 free할 수 있다.
### fp
kalloc.c에 free page의 개수를 나타내는 fp 변수를 선언하였다.  
fp의 초깃값은 0이다.
```c
int fp = 0;
```

## Functions
### freerange
### kfree
### kalloc
### copyuvm
### incr_refc
### decr_refc
### get_refc
### CoW_handler
### countfp
### countvp
### countpp
### countptp

# [Trouble Shooting]
## vm.c에서 시스템 콜 호출
## vm.c에서 #include "proc.h"
## 매우 큰 countpp의 값

# [Result]
![image](https://github.com/LeeHyo-Jeong/OperatingSystem/assets/110414606/2d2539b8-5877-4378-8ede-b44fbfc8a40a)
