Massively Computing in Cloud and kakao
발표자 : andrew (공용준)

	• 기대하는 내용 : MPC 에 대한 개념과 흐름

병렬처리를 클라우드에서 어떻게 하는지
카카오에서 어떻게 하는지 설명

	• 카카오 클라우드가 발전해온 과정 설명
	• KEMI 와 KOCOON 을 함께 사용 중 
	• Legecy -> KRANE -> KEMI +KRANE -> DKOS -> 9RUM (관리) 


	• 개발은 젠킨스와 Docker file 이용 CI
	• CD 는 각각의 Zone 에 Deploy
	• Sandbox 존 , 알파존 , product zone 에서 활용

MPC 에 대한 설명

	1. MPC 
		a. 대규모 병렬 처리 
	2. 클라우드에서 얘기하는 이유
		a. 텐서 플로우가 이제 MPI-enabled 
		b. 각각의 머신들 사이에서 계산이 됨
		c. 텐서 플로우 병렬화가 가능
	3. 병렬처리의 세대
		a. 1세대
			i. Shared memory model 
			ii. Thread model
				1) POSIX thread
				2) PoenMP
				3) SHMEM
		b. 2세대
			i. Distributed Memory Model
				1) MPI (Message Passing Interface)
				2) 1994 MPI 1.0 Released
				3) Ssh (or remote shell) based initialization
			ii. 추가 설명
				1) MPI 는 각 Node 별로 붙어 있게 됨
				2) 각 data 를 서로 주고 받게 됨
		c. 3세대
			i. Message Distribution Model
	4. MPC 의 주요 문제점
		a. 커뮤니케이션 부하
			i. Latency 와 bandwidth
			ii. Visibility of communications
			iii. 동기 와 비동기
		b. 데이터 의존성
		c. 데이터 공유
			i. 공유 파일 시스템
	5. MPC 2세대
		a. GFS , MapReduce Framework 
		b. 공유는 없고 , Zero Down Time Computation Framework
		c. But… 실제로는 Mapper 는 빨리 끝나나.Reduce 가 너무 오래걸림
	6. MPC 3세대
		a. Pregel
			i. 계산을 보내는 방법은 미리, graph connection 을 만듬
			ii. 메모리에서 계산하고 메모리에서 처리하는 모델을 만듬
			iii. PageRank 계산을 Pregel 로 바꾼다. 맵 리듀스는 쓰지 않는다.

* Cloud Native 환경에서는 어떻게?
	1. 쿠버네티스 오퍼레이터를 활용 함.
		a. 커스텀 플러그인을 만들어서 클러스터를 아주 쉽게 만들 수 있음
		b. MPI Operator 가 있고 MPI 에 필요한 기능들을 자동으로 만들어줌
		c. 장애 허용 프로세스
			i. CRIU 를 적극적으로 사용하면 MPI 레벨에서도 장애허용 프로세스가 가능
	2. 쿠버네티스 명령어로 사용할 수 있음
	3. Kubectl create 명령어 이용하면 클라우드에 적용되고 속도를 확인할 수 있음

* 지금 하는 작업은…
	- 사용자들에게 시뮬레이션을 제공하기로 함
	- KARROZZERIA 
		○ 모델링 하고 테스트하고 파일이 나오면 
		○ 카로제리아에서 받아서 돌려줌
