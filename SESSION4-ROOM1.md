카카오톡 적용 사례를 통해 살펴보는 카카오 클라우드의 Kubernetes as a Service
발표자 : greg.47 / 김수범 , dennis.Hong / 홍석용

	• 기대하는 내용 : 
		○ 쿠버네티스의 활용 방안
		○ 트러블 슈팅 사례

 카카오톡 백앤드 개발자인 그랙이랑 공동 발표를 진행함

	1. 쿠버네티스를 도입하면 무엇이 좋아지는가?
		a. 쿠버네티스의 장점
			i. 컨테이너화 된 App 을 많은 서비스에 중단 없이 배포
				1) 기존의 모노 환경에서는 App 하나가 모든 기능을 다 수행
				2) 기존 모노에서도 무중단 배포는 진행
				3) Red/Blue 방식으로 진행
				4) 모노리틱은 복잡도가 늘어나고 배포가 느려짐
				5) 지속적인 통합/빌드가 어려움
				6) MSA 는 서버에 여러개의 Application 이 뜸
				7) 그러니 서버내에 간섭이 일어남 
				8) MSA 는 연결해야 하는 설정도 복잡해지고 작업이 많아짐
				9) 이런 MSA Issue 를 해결하는 것이 Container 와 Orchestrator
				10) 쿠버네티스에서 ingress/service 개념을 통해 로드밸런서를 자동화
				11) Kube-DNS / Core-DNS 가 DNS 연결을 자동화 함
			ii. 셀프 힐링 기능
				1) 쿠버네티스가 항상 감시 하고 있다가 문제 생기면 다른 건강한 서버로 이동 시킴
	2. 카카오는 쿠버네티스를 어떻게 쓰고 있는가?
		a. DKOSv3 로 사용 
		b. 질문 : 하나의 큰 클러스터 or 작은 여러 클러스터 ?
			i. One Big Cluster : 관리가 편함 , 의존성이 커짐, 결국 전체 관리자가 필요한 구조가 됨, 자원 효율성은 좋으나 클러스터 유연성은 떨어짐
			ii. Multi Cluster : 관리는 어려움, 조직에게 자유를 줄 수 있음. (this way to DevOps), 자원 효율성은 안좋으나, 클러스터 유연성은 좋음, 단 Isolation 과 보안은 좋음.
		c. 멀티 클러스터 관리
			i. $kubectl login
			ii. $kubectl cluster
	3. Pirvate Cloud 에서의 쿠버네티스 운영 방법
		a. 네트워크 플러그인 : cilium 을 사용
		b. Ingress : ingress-nginx-Controller (custom : kakao-auth)
		c. LB : 물리장비, OpenStack Lbaas / Octavia(미래에..)
		d. DNS : inhouse-dns-manager
		e. 명령어 :
			i. $ kubectl get InhouseDomain
		f. 노드 복구, 패치, 업데이트 시 운영은 어떻게?
			i. Drain & Rebuid 
	4. 서비스 중단 없는 쿠버네티스 기반 카카오톡 백앤드 배포 및 운영
		a. 사례 공유
			i. 카카오톡 메시지 백엔드 서버 배포
				1) 배포시 트레픽 제어
					a) 동접 Device 3100만 접속 , 45만 TPS, 80만 TPS
					b) DB 트래픽 폭증을 막기 위해 반드시 필요
					c) 쿠버네티스 통해서는 어떻게?
						i) 쿠베는 배포시 트래픽을 제어하지 않음 (일일이 제어 해야 함)
							One. SIGTERM 을 보냄
							Two. 시스템은 마무리 작업을 함
							Three. 프로세스가 안전하게 종료된걸 확인 됨
							Four. SIGKILL
							Five. Deploy
						ii) 서버 디스커버리 관리
							One. 주키버를 통해서 관리
								First. Set Watcher
								Second. Create node EPHEMERAL mode
								Third. Receive callback events
								Fourth. Connet to Server
							Two. 배포나 비정상 동작은?
								First. Server0 down
								Second. Delete node in zookeeper
			ii. 카카오톡 메시징 redis 운영
				1) Redis 구성
					a) 마스터 슬레이브, 센티널 가져가는 방식이 보통
					b) Redis 를 관리하기 위해서는 Setinel 을 쓰고 있음
					c) Sentinel 을 하게 되면 failback 모니터링을 application 에서는 안해서 됨
					d) K8s 를 이용하면 관리를 좀 더 용이 하게 가능함.
