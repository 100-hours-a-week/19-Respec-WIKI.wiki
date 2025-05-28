[05/28  13:17 서버 다운](https://rustic-knight-aee.notion.site/2015aacb965580879666ffa25b418a8d?pvs=4) 
사유 불명 => 인스턴스 쉘 접속부터 불가능
=> 보안그룹부터 살펴보았으나 ssh(22번) 포트는 열려있음

![image](https://github.com/user-attachments/assets/e8289b65-307e-4ac1-9781-ff786cda88f8)
05/28 11:15부터 disk_used _percent, mem_used percent가 기록되지 않음

![image](https://github.com/user-attachments/assets/3f2fdc8e-ba6d-4eb1-bb7b-85ec68a15dd1)
EBS 지표를 보면 문제없음

<img width="1619" alt="스크린샷 2025-05-28 오후 1 35 52" src="https://github.com/user-attachments/assets/f27a6773-4884-42a1-9b4c-55625989349f" />
상태 검사도 문제 없음

=> 인스턴스 중지 후, EBS를 분리한 후 분석