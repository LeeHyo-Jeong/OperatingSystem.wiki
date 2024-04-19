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
결과는 다음과 같다.
### Test1

![image](https://github.com/LeeHyo-Jeong/OperatingSystem-Project02/assets/110414606/b0ecb7c7-a9d2-4b1e-8086-363987354aa5) <br>
![image](https://github.com/LeeHyo-Jeong/OperatingSystem-Project02/assets/110414606/42c68f5f-e7e0-4699-a9d1-b3daca1411b5)

### Test2
![image](https://github.com/LeeHyo-Jeong/OperatingSystem-Project02/assets/110414606/dc34839a-f11e-4b9b-9521-6fdb75187868)
<br>
![image](https://github.com/LeeHyo-Jeong/OperatingSystem-Project02/assets/110414606/cdd1ba01-c324-4c6c-903b-41014d307fba)


### Test3
![image](https://github.com/LeeHyo-Jeong/OperatingSystem-Project02/assets/110414606/78baf08e-9763-4856-a171-85a55aaf5924)
<br>
![image](https://github.com/LeeHyo-Jeong/OperatingSystem-Project02/assets/110414606/0ce56c45-a526-43e6-8c7d-2de3e7544dbd)

### Test4
![image](https://github.com/LeeHyo-Jeong/OperatingSystem-Project02/assets/110414606/7fcad684-680d-4f8b-9d05-c1fbce5f4fdb)
<br>
![image](https://github.com/LeeHyo-Jeong/OperatingSystem-Project02/assets/110414606/346d3acb-2882-4b3b-9714-89c87d887bc8)


<br>