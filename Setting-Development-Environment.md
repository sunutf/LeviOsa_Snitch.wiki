**# Eclipse 설치**

https://www.eclipse.org/downloads/eclipse-packages/ 에서 Eclipse IDE for C/C+ Developers+ 를 zip 형태 로 다운로드.
(현재는 Oxygen 버전으로 진행했음)

압축 해제 후 실행하고 workspace는 적당히..



**# GNU ARM 플러그인 다운로드 (Eclipse 환경에서 cross-platform 개발을 위한 GNU arm embedded toolchain 기반의 plugin)**

"Help" -> "Eclipse Marketplace..." 클릭 후 검색란에 "GNU ARM" 입력 후 검색.
GNU ARM Eclipse 3.2.1 (버전은 다를 수 있음..)을 Install.
- 만약 install 안되면 sourceforge 사이트(https://sourceforge.net/projects/gnuarmeclipse/?source=directory )에 직접 접속하여 다운로드하고 설치하여야 함*.
- zip 파일 위치를 확인 후, Eclispe 에서 Help/Install New Software를 선택, Add...를 클릭, Location의 Archive...를 클릭하여, zip 파일을 선택한다. Name 은 GNU ARM으로 세팅 후 OK*



**# GNU ARM 컴파일러 다운로드 및 설치**

https://launchpad.net/gcc-arm-embedded/5.0/5-2016-q2-update
상기 링크에서 exe 파일을 다운로드 하여 설치.



**# 디버깅을 위해 GDB와 JTAG 연결해 주는 OpenOCD 설치**

https://github.com/gnuarmeclipse/openocd/releases/tag/gae-0.10.0-20170124
상기 링크에서 gnuarmeclipse-openocd-win64-0.10.0-201701241841-setup.exe 를 다운로드 하여 설치.
- 설치중에 에러 뜨면 "Ignor/무시" 클릭



**# 프로젝트를 Eclipse에 도입**

- "File" > "Import..." > General > "Existing Projects into Workspace"
- Click [Next]
- "Select root directory" > "Browse..." > "(플젝이름)" 폴더를 선택
- Click [Finish]



**# Debug 환경 세팅**

- 프로젝트 파일을 우클릭 후, "Debug as" > "Debug Configurations..."을 클릭
- GDB OpenOCD Debugging 의 (플젝이름) Debug 카테고리를 선택한 후, "Debugger"를 클릭
- OpencOCD Setup의 Config options 칸에 "-f interface/stlink-v2.cfg -f target/stm32f4x.cfg"를 입력
- GDB Client Setup의 Commands 칸에 "set mem inaccessible-by-default off"를 입력
- Apply를 클릭
- 에러 발생시 : Window 카테고리, Preferences를 클릭, Run/Debug 카테고리에서 OpenOCD를 클릭, Folder의 경로가 OpenOCD bin 파일의 위치인지 확인한다. 보통 64bit 컴퓨터이면 Program Files에 32bit이면 Program Files (x86)으로 설정해야된다. ex) C:/Program Files (x86)/GNU ARM Eclipse/OpenOCD/0.10.0-201701241841/bin



**# "Tera Term"터미널 프로그램 설치**

- https://osdn.net/projects/ttssh2/downloads/67179/teraterm-4.94.exe 에서 설치