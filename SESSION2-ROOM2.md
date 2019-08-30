Telemetry on K8S
발표자 : 송지현, 임성국

	• 기대하는 내용
		○ KOCOON 사용 방안 및 모니터링 방법
		○ KEMI 는 쓰면 안되는 것인지..

	1. 현재까지의 상황은
		a. KEMI 는?
			i. 실시간 알람 처리
			ii. 모니터링 처리
			iii. 로그는 ?
				1) Kibana / HUE 등으로 확인
	2. 개발자 개별적 요구사항은 커버가 안됨
		a. 커스텀 하고 싶은 부분들이 잘 안됨
		b. 리소스를 가지고 싶다
		c. 실시간으로 처리
		d. 무거운 쿼리 처리
	3. New Caas (DKOSv3)
		a. K8s based 오케스트레이션
	4. 셀프 모니터링은?
		a. 코쿤 프로메테우스 > 큐피드 조합
		b. 모니터링 툴 제공 
		c. Drill Down 뷰 제공
		d. 쿠버네티스 pod 모니터링 알람 제공
	5. 로그 라우팅
		a. 코쿤 헤르메스가 받음
		b. 실시간으로 ES 나 하둡으로 보냄
		c. 헤르메스에서 나온 로그를 기반으로 DIKE 가 사용
		d. DIKE 가 판단하여 프로메테우스 -> 큐피드 쪽으로 보낼 수 있음

	Ø 코쿤 헤르메스
		○ 헤르메스 란?
			§ 커스터마이징 프로바이딩을 목표로 나옴
			§ 개발자들이 원하는 플로우를 만들 수 있음
			§ 메인 컴포넌트는 fluentd.(루비 기반)
			§ Fluentd-bit 가 C 언어 base 로 만들어져서 나옴 
			§ 아직은 기능이 별로 없어서 Fluentd 를 사용함
		○ 헤르메스 목표는?
			§ Dokcer file
			§ Easy to setup (Using helm)
			§ 로그 커스터마이징
			§ 자체 kafka 나 ES 로 쉽게 라우팅 
		○ 도커로 동작
			§ Fluentd 를 도커로 이미지를 뜸
			§ Fleutnd-kubernetes-daemonset

	- 현재는 KEMI 와 같이 활용 중
	- 향후는 KOCOON 으로 다 모니터링 가능하도록 바꿔야 함.
