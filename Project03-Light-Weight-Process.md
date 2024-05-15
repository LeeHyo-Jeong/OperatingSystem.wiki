# [Design]
# [Implement]
# [Result]
## thread_test
### test 1
![image](https://github.com/LeeHyo-Jeong/OperatingSystem/assets/110414606/b494f7d1-7788-4ef2-abab-9d0ceb525abc) <br>
스레드 API의 기본적인 기능 (create, exit, join)과 스레드 사이에서 메모리가 잘 공유되는지를 평가한다.  
스레드 0은 바로 종료하고, 스레드 1은 2초 후 종료한다. 두 스레드가 모두 종료된 후 메인 스레드에서 join이 잘 종료되어 test1을 잘 통과한다.
### test 2
![image](https://github.com/LeeHyo-Jeong/OperatingSystem/assets/110414606/9f8fe77f-eb4c-4e01-82f3-ac8982051d24)
<br>
스레드 내에서 fork 했을 때 올바르게 동작하는지 평가한다.  
fork 이후 부모 프로세스는 기존 프로세스의 주소 공간에서 계속 동작해야 하고, 자식 프로세스는 분리된 주소 공간에서 동작해야 한다.  
부모 프로세스와 자식 프로세스가 독립적인 공간을 가져 스레드 내에서 fork 했을 때 올바르게 동작하여 test2도 잘 통과한다.
### test 3
![image](https://github.com/LeeHyo-Jeong/OperatingSystem/assets/110414606/f3cb4529-a060-47bd-9f8c-4570ec8cd54e)
<br>
스레드 내에서 sbrk가 올바르게 동작하는지 평가한다. malloc을 사용하면 내부적으로 sbrk가 할당된다.  
한 스레드에서 메모리를 할당받은 뒤 다른 스레드들이 접근하는 데에 문제가 없는지 확인한다.  
여러 스레드들이 각자 메모리를 할당 받아도 겹치는 주소에 중복 할당 되지 않고, 동시에 할당 받고 해제해도 문제가 발생하지 않아 test3을 잘 통과한다.  
따라서 모든 test들이 정상적으로 통과된 것을 알 수 있다.

## thread_exec
![image](https://github.com/LeeHyo-Jeong/OperatingSystem/assets/110414606/653525b6-39a3-4659-ae7f-7898eaae39c2)<br>
스레드에서 exec이 올바르게 동작하는지 평가한다.  
만들어지는 스레드 중 하나가 exec으로 hello_thread.c 프로그램을 실행하여 "Hello, thread!"가 출력된다.  
exec이 실행되는 순간 다른 스레드들은 모두 종료된다.

## thread_exit
![image](https://github.com/LeeHyo-Jeong/OperatingSystem/assets/110414606/f872418e-150d-49ad-8ddf-5719c24e275a)<br>
스레드에서 exit이 올바르게 동작하는지 평가한다.  
하나의 스레드에서 exit이 호출되면 그 프로세스 내의 모든 스레드가 종료되어야 한다.  
"Exiting..." 출력 이후 바로 쉘로 잘 빠져나간다.

## thraed_kill
![image](https://github.com/LeeHyo-Jeong/OperatingSystem/assets/110414606/7aa8a43f-2850-432b-baaa-75d1462d6049)<br>
프로세스가 kill 되었을 때 그 프로세스 내의 모든 스레드가 올바르게 종료되는지 확인한다.  
프로그램이 fork를 통해 두 개의 프로세스로 나누어진 뒤, 각각 5개의 스레드를 생성한다.  
그 중 부모 프로세스쪽의 스레드 하나가 자식 프로세스를 kill 한다.  
부모 프로세스의 스레드는 kill에 영향을 받지 않고, 자식 프로세스의 스레드들은 모두 즉시 종료된다. zombie 프로세스 또한 발생하지 않는다.
# [Trouble Shooting]