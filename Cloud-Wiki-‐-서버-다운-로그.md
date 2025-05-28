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

```
[2J[01;01H[=3h[2J[01;01H[2J[01;01H[=3h[2J[01;01H[2J[01;01H[=3h[2J[01;01H[0m[35m[40m[2J[01;01H[=3h[2J[01;01H[0m[37m[40m  Booting `Amazon Linux (6.1.134-150.224.amzn2023.x86_64) 2023'


[    0.067178] RETBleed: WARNING: Spectre v2 mitigation leaves CPU vulnerable to RETBleed attacks, data leaks possible!
[    3.323269] systemd[1]: Finished kmod-static-nodes.service - Create List of Static Device Nodes.
[    3.324480] systemd[1]: Started systemd-journald.service - Journal Service.
[    3.892084] systemd-journald[864]: Received client request to flush runtime journal.
[    4.270153] i8042: PNP: PS/2 Controller [PNP0303:KBD,PNP0f13:MOU] at 0x60,0x64 irq 1,12
[    4.271295] i8042: Warning: Keylock active
[    4.278060] input: Power Button as /devices/LNXSYSTM:00/LNXPWRBN:00/input/input0
[    4.280506] serio: i8042 KBD port at 0x60,0x64 irq 1
[    4.281073] serio: i8042 AUX port at 0x60,0x64 irq 12
[    4.322192] ACPI: button: Power Button [PWRF]
[    4.322858] input: Sleep Button as /devices/LNXSYSTM:00/LNXSLPBN:00/input/input1
[    4.326524] ACPI: button: Sleep Button [SLPF]
[    4.420016] ena 0000:00:05.0: Elastic Network Adapter (ENA) v2.13.2g
[    4.422273] RPC: Registered named UNIX socket transport module.
[    4.422984] RPC: Registered udp transport module.
[    4.423461] RPC: Registered tcp transport module.
[    4.424085] RPC: Registered tcp NFSv4.1 backchannel transport module.
[    4.431403] ena 0000:00:05.0: ENA device version: 0.10
[    4.432024] ena 0000:00:05.0: ENA controller version: 0.0.1 implementation version 1
[    4.512916] ena 0000:00:05.0: LLQ is not supported Fallback to host mode policy.
[    4.527116] ena 0000:00:05.0: Elastic Network Adapter (ENA) found at mem c0400000, mac addr 02:b9:9f:99:13:03
[    4.643198] ena 0000:00:05.0 ens5: renamed from eth0
[    4.848147] zram_generator::config[1449]: zram0: system has too much memory (3827MB), limit is 800MB, ignoring.
[    5.247925] rm[1459]: removed '/var/lib/cloud/instance/boot-finished'
[    5.249799] rm[1459]: removed '/var/lib/cloud/instance'
[    5.562391] ena 0000:00:05.0 ens5: Local page cache is disabled for less than 16 channels
[    6.734791] cloud-init[1712]: Cloud-init v. 22.2.2 running 'init' at Tue, 13 May 2025 00:31:40 +0000. Up 6.63 seconds.
[    6.781269] cloud-init[1712]: ci-info: ++++++++++++++++++++++++++++++++++++++Net device info++++++++++++++++++++++++++++++++++++++
[    6.783149] cloud-init[1712]: ci-info: +--------+------+----------------------------+---------------+--------+-------------------+
[    6.784882] cloud-init[1712]: ci-info: | Device |  Up  |          Address           |      Mask     | Scope  |     Hw-Address    |
[    6.786585] cloud-init[1712]: ci-info: +--------+------+----------------------------+---------------+--------+-------------------+
[    6.788251] cloud-init[1712]: ci-info: |  ens5  | True |       172.31.10.125        | 255.255.240.0 | global | 02:b9:9f:99:13:03 |
[    6.789910] cloud-init[1712]: ci-info: |  ens5  | True | fe80::b9:9fff:fe99:1303/64 |       .       |  link  | 02:b9:9f:99:13:03 |
[    6.791587] cloud-init[1712]: ci-info: |   lo   | True |         127.0.0.1          |   255.0.0.0   |  host  |         .         |
[    6.793272] cloud-init[1712]: ci-info: |   lo   | True |          ::1/128           |       .       |  host  |         .         |
[    6.794945] cloud-init[1712]: ci-info: +--------+------+----------------------------+---------------+--------+-------------------+
[    6.796577] cloud-init[1712]: ci-info: +++++++++++++++++++++++++++++Route IPv4 info++++++++++++++++++++++++++++++
[    6.798015] cloud-init[1712]: ci-info: +-------+-------------+------------+-----------------+-----------+-------+
[    6.799560] cloud-init[1712]: ci-info: | Route | Destination |  Gateway   |     Genmask     | Interface | Flags |
[    6.801029] cloud-init[1712]: ci-info: +-------+-------------+------------+-----------------+-----------+-------+
[    6.802504] cloud-init[1712]: ci-info: |   0   |   0.0.0.0   | 172.31.0.1 |     0.0.0.0     |    ens5   |   UG  |
[    6.803986] cloud-init[1712]: ci-info: |   1   |  172.31.0.0 |  0.0.0.0   |  255.255.240.0  |    ens5   |   U   |
[    6.805433] cloud-init[1712]: ci-info: |   2   |  172.31.0.1 |  0.0.0.0   | 255.255.255.255 |    ens5   |   UH  |
[    6.806889] cloud-init[1712]: ci-info: |   3   |  172.31.0.2 |  0.0.0.0   | 255.255.255.255 |    ens5   |   UH  |
[    6.808334] cloud-init[1712]: ci-info: +-------+-------------+------------+-----------------+-----------+-------+
[    6.809814] cloud-init[1712]: ci-info: +++++++++++++++++++Route IPv6 info+++++++++++++++++++
[    6.811064] cloud-init[1712]: ci-info: +-------+-------------+---------+-----------+-------+
[    6.812320] cloud-init[1712]: ci-info: | Route | Destination | Gateway | Interface | Flags |
[    6.813564] cloud-init[1712]: ci-info: +-------+-------------+---------+-----------+-------+
[    6.814899] cloud-init[1712]: ci-info: |   0   |  fe80::/64  |    ::   |    ens5   |   U   |
[    6.816163] cloud-init[1712]: ci-info: |   2   |    local    |    ::   |    ens5   |   U   |
[    6.817427] cloud-init[1712]: ci-info: |   3   |  multicast  |    ::   |    ens5   |   U   |
[    6.818709] cloud-init[1712]: ci-info: +-------+-------------+---------+-----------+-------+
[    8.820694] cloud-init[1801]: Cloud-init v. 22.2.2 running 'modules:config' at Tue, 13 May 2025 00:31:42 +0000. Up 8.66 seconds.
[    9.760357] cloud-init[1808]: Cloud-init v. 22.2.2 running 'modules:final' at Tue, 13 May 2025 00:31:43 +0000. Up 9.60 seconds.
[    9.889338] cloud-init[1808]: Cloud-init v. 22.2.2 finished at Tue, 13 May 2025 00:31:44 +0000. Datasource DataSourceEc2.  Up 9.88 seconds


Amazon Linux 2023.7.20250428
Kernel 6.1.134-150.224.amzn2023.x86_64 on an x86_64 (-)

```
시스템 로그


수동 배포였기 때문에 github action을 통한 문제 발생 x