# 计算机网络｜课程目录与考核要求

这套笔记按课程 PPT 的 8 章组织，整合 2026 年 9 月 14 日至 12 月 28 日的 15 次课堂。每章以考核复习所需的机制、计算和协议过程为主。插图来自课程 PPT，文中页码从对应 PDF 的封面起数。前十次课堂的引文沿用既有笔记，后五次来自本次清洗稿。引文附回放日期与时间，`01:20` 表示视频第 1 小时 20 分钟。

[智云课堂课程页](https://classroom.zju.edu.cn/coursedetail?course_id=86165&tenant_code=112)

## 按章阅读

| 章节 | 复习内容 |
| --- | --- |
| [第 1 章 引言](ch1.md) | 网络组成与接入、三种交换方式、分层参考模型、时延与吞吐量 |
| [第 2 章 物理层](ch2.md) | 信道容量、编码与调制、传输介质、复用与 CDMA 解码 |
| [第 3 章 数据链路层](ch3.md) | 成帧、差错检测与纠正、滑动窗口、PPP |
| [第 4 章 MAC 子层](ch4.md) | 介质访问、以太网和 WLAN、网桥与交换机、生成树、VLAN |
| [第 5 章 网络层](ch5.md) | IP 寻址与转发、子网和分片、路由算法与 RIP／OSPF／BGP、QoS、VPN、IPv6、SDN |
| [第 6 章 传输层](ch6.md) | 端口与复用、UDP、TCP 序号与确认、流量与拥塞控制、连接管理 |
| [第 7 章 应用层](ch7.md) | 应用进程、DNS、电子邮件、HTTP、CDN 与 P2P |
| [第 8 章 网络安全](ch8.md) | 安全目标、密码学、认证与证书、邮件／Web／通信安全 |

## 考核安排

| 项目 | 课堂记录 | 出处 |
| --- | --- | --- |
| 形式与语言 | 闭卷。开课时说明试卷和作业使用英文，建议用英文术语读题。 | [9 月 14 日，00:28–00:30](https://classroom.zju.edu.cn/livingroom?course_id=86165&sub_id=1966464&tenant_code=112) · [12 月 28 日，02:27](https://classroom.zju.edu.cn/livingroom?course_id=86165&sub_id=2015596&tenant_code=112) |
| 成绩结构 | 开课时说明平时成绩和期末各占 50%，平时成绩主要来自实验和作业。 | [9 月 14 日，00:30](https://classroom.zju.edu.cn/livingroom?course_id=86165&sub_id=1966464&tenant_code=112) |
| 时间与计算器 | 开课时口述 1 月 11 日 10:30–12:30，11 月 23 日又说日期要核查。该节还提到计算器许可待确认。具体安排以教务或课程通知为准。 | [9 月 14 日，00:30](https://classroom.zju.edu.cn/livingroom?course_id=86165&sub_id=1966464&tenant_code=112) · [11 月 23 日，00:03、00:13](https://classroom.zju.edu.cn/livingroom?course_id=86165&sub_id=1999342&tenant_code=112) |
| 纸质 Quiz | 12 月 28 日发放，要求课后自行完成，用于了解题型、知识点和深度。本地材料缺少这份题单。 | [12 月 28 日，02:23–02:24、02:27、02:29](https://classroom.zju.edu.cn/livingroom?course_id=86165&sub_id=2015596&tenant_code=112) |

## 有明确出处的复习提示

- **引言**。课堂说三种交换方式经常考，并提示参考模型、分层净荷与时延带宽积。见[第 1 章](ch1.md) · [9 月 21 日，02:06](https://classroom.zju.edu.cn/livingroom?course_id=86165&sub_id=1970651&tenant_code=112) · [9 月 28 日，00:31、00:45、01:29、01:55](https://classroom.zju.edu.cn/livingroom?course_id=86165&sub_id=1973950&tenant_code=112)。
- **物理层**。老师明确强调信道容量公式应用，CDMA 归一化内积也要求会算。复习时先判断信道条件，再统一 Hz、bit/s 和 dB 等量的口径。见[第 2 章](ch2.md) · [10 月 12 日，01:20](https://classroom.zju.edu.cn/livingroom?course_id=86165&sub_id=1978286&tenant_code=112) · [10 月 19 日，02:10](https://classroom.zju.edu.cn/livingroom?course_id=86165&sub_id=1982327&tenant_code=112)。
- **数据链路层**。老师提示掌握校验和、协议状态迁移，随后说明 PPP 的工程展开可能考不到那么深。见[第 3 章](ch3.md) · [10 月 26 日，01:30](https://classroom.zju.edu.cn/livingroom?course_id=86165&sub_id=1985423&tenant_code=112) · [11 月 2 日，01:52](https://classroom.zju.edu.cn/livingroom?course_id=86165&sub_id=1989004&tenant_code=112) · [11 月 9 日，00:04–00:05](https://classroom.zju.edu.cn/livingroom?course_id=86165&sub_id=1992528&tenant_code=112)。
- **MAC 子层**。老师明确要求掌握网桥如何学习、过滤和转发。见[第 4 章](ch4.md) · [11 月 9 日，02:22–02:24](https://classroom.zju.edu.cn/livingroom?course_id=86165&sub_id=1992528&tenant_code=112)。
- **网络层**。要会按掩码辨认网段、计算可用主机数，并逐轮更新路由表。RIP 更新是课堂重点，OSPF 详细信令流程被明确排除。老师用“给定路径，写逐台交换机的匹配和输出动作”举例说明 SDN 可能的考法。见[第 5 章](ch5.md) · [11 月 23 日，00:17、00:21、02:01](https://classroom.zju.edu.cn/livingroom?course_id=86165&sub_id=1999342&tenant_code=112) · [11 月 30 日，00:21、00:43–00:54](https://classroom.zju.edu.cn/livingroom?course_id=86165&sub_id=2002604&tenant_code=112) · [12 月 7 日，01:50–01:52](https://classroom.zju.edu.cn/livingroom?course_id=86165&sub_id=2005840&tenant_code=112)。
- **传输层**。老师点到复用与分用、可靠传输、流量控制和拥塞控制。课堂逐轮读了 TCP 拥塞窗口曲线，还提到四个经典拥塞算法常见、连接状态图有可能考。见[第 6 章](ch6.md) · [12 月 7 日，01:59](https://classroom.zju.edu.cn/livingroom?course_id=86165&sub_id=2005840&tenant_code=112) · [12 月 14 日，02:10–02:17](https://classroom.zju.edu.cn/livingroom?course_id=86165&sub_id=2009092&tenant_code=112) · [12 月 21 日，00:35–00:36、00:43–00:44](https://classroom.zju.edu.cn/livingroom?course_id=86165&sub_id=2012343&tenant_code=112)。
- **应用层与网络安全**。老师把 DNS 列为重点，要求理解邮件体系和 HTTP 按序／流水线获取，RSA 复习到过程。12 月 28 日录播讲至证书、PKI 与认证授权，老师拟另安排时间补述邮件安全、Web 安全和通信安全。第 8 章相应内容来自 PPT，补课录播和最终考核范围待课程通知确认。见[第 7 章](ch7.md)、[第 8 章](ch8.md) · [12 月 28 日，00:05、00:44、01:05、01:58–02:00、02:22–02:29](https://classroom.zju.edu.cn/livingroom?course_id=86165&sub_id=2015596&tenant_code=112)。
