### console.c: In function 'cgaputc': error: implicit declaration of function 'inb'
건들지도 않은 파일에서 다음과 같은 에러가 났다. <br><br>
![image](https://github.com/LeeHyo-Jeong/OperatingSystem-Project02/assets/110414606/a895e6be-ef23-4f2d-bd80-c7666a5e2496)
<br><br>
찾아보니 세미콜론이나 괄호를 똑바로 닫지 않은 것과 관련된 문제라고 했다. 그래서 내가 수정했던 모든 파일들을 찾아보니 struct를 선언할 때 마지막에 세미콜론을 빼먹은 것을 발견했다.

### shell을 실행했을 때 무한로딩
![image](https://github.com/LeeHyo-Jeong/OperatingSystem-Project02/assets/110414606/6d32e738-5aaf-4441-aac6-a5d8aeaa8755) <br>
cpu0: starting을 출력하고선 아무 입력도 받지 않았다. 그래서 cscope로 이 출력을 어디서 하는지 찾아보았다.
<br>
![image](https://github.com/LeeHyo-Jeong/OperatingSystem-Project02/assets/110414606/d5d2e592-673a-4340-8ed9-1f352fbc8f65)
<br>
출력은 main.c의 mpmain 함수에서 하고있었다. main 함수에서 mpmain 함수를 호출해서 출력되는 것이었다. main 함수에서는 mpmain 함수 뿐만 아니라 userinit 함수도 호출한다. userinit 함수에서는 allocproc을 호출해 프로세스가 실행될 때 필요한 것들을 할당해준다. 그런데 여기서 만들어준 프로세스를 enqueue해주지 않아서 스케줄링의 대상이 되지 않았던 것이다. 그래서 allocproc에서 프로세스를 enqueue해주었다.

### panic: no pagedir
시스템에서 프로세스는 실행되려면 페이지 디렉토리가 필요하다. 시스템이나 함수가 프로세스의 context switching을 할 때 초기화 된 pgdir을 찾지 못하면 이런 오류가 발생한다.
userinnit에서 프로세스를 RUNNABLE하게 바꾸어주는 코드를 제외한 다른 곳에서 프로세스를 RUNNABLE하게 해주는 코드를 모두 지웠더니 해결되었다. <br>정확한 이유는 알 수 없지만 동기화 이슈로 인해 dequeue된 프로세스의 상태가 RUNNABLE해져서 이미 page directory가 해제된 프로세스로의 context switch가 일어나 이런 문제가 발생했다고 예상된다.

### panic: release
이미 release된 lock을 또 release하거나, 잘못된 lock을 release하면 발생하는 문제라고 한다.<br>
하지만 나는 그 어느 곳에서도 lock을 두 번 release한 적이 없었다.<br>
MLFQ에서는 발생하지 않던 문제가 MoQ만 실행하면 발생해서 MoQ의 코드를 관찰해보았다. 알고보니 context switch가 일어나기 전에 ptable에 대한 lock을 걸지 않아서 발생하는 문제였다. CPU가 현재 프로세스에서 다른 프로세스로 switch하기 전에 PCB(ptable)에 현재 state를 저장하고 새로운 프로세스의 PCB로부터 context를 가져와 restore해야하므로 PCB에 접근해야하는데, lock을 걸지 않아 이런 문제가 발생한 것 같다.