Welcome to the Syncnet wiki!

# 서버 사이드 정리

* tcp_session_manager<peer_type>타입으로 서버쪽 세션을 생성, run호출로 listening시작 및 프로토콜 핸들링 시작. 
* 생성자 파라미터는.
** IP : 바인딩할 IP, 없으면 0.0.0.0
** port : 리스닝할 포트번호 
** Concurrent_size : peer_type의 생성 갯수(메모리풀)
** expandable  : peer_type의 갯수가 모자를 경우 자동 증가 여부 
* 쓰레드 구성 
** peer_type안에 메세지 핸들러는 tcp_session_manager<peer_type>::run을 호출한 쓰레드와 다른 쓰레드. 
** network io를 담당하는 코드는 tcp_session_manager<peer_type>::run을 호출한 쓰레드와 같은 쓰레드. 

