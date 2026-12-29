# 操作系统

笔记按教师PPT章节组织，学习模式为 **考试型（exam）**。同章跨多个节次的讲解合并，重复定义只解释一次；保留机制、条件、计算步骤、代码含义、课堂考核证据和必要的原课件图。

**更新核对：2026-12-29。** 智云课程列表共有32节，本次取得30节原字幕。此前笔记截至11月26日，这次补入12月1日至24日的8个可用节次，并结合新增本地课件整理后续原理章及Linux专题。12月29日的接口暂未返回字幕，2027年1月4日也无字幕，不能据列表标题补写老师讲解。

目前共21篇正文：课程导读＋原理第1—13章，以及7篇Linux专题课件笔记。原理第1—7章沿用先前融合的柳晴课件；第8—9章依据季江民PDF，Windows/Linux调度补充仍归入第五章。第10—13章及Linux文件系统以智云原始投影截图补齐，不按课程节次另开笔记。

## 原理章节目录

| 章节 | 主要课件与新增课堂来源 |
| --- | --- |
| [课程导读](ch0.md) | 课程目标、成绩与实验；新增12月22日、24日考试安排及复习范围证据 |
| [第一章 操作系统概述](ch1.md) | 柳晴第1章PPT；基本概念、硬件与模式、资源管理 |
| [第二章 操作系统结构](ch2.md) | 柳晴第2章PPT；接口、系统调用、内核结构与虚拟化 |
| [第三章 进程](ch3.md) | 柳晴第3章PPT及fork示例包；进程、创建与通信 |
| [第四章 线程](ch4.md) | 柳晴第4章PPT；线程模型及调研任务 |
| [第五章 CPU调度](ch5.md) | 原第5章PPT＋Windows & Linux scheduling PDF；调度计算与系统实例 |
| [第六章 进程同步](ch6.md) | 柳晴第6章PPT；临界区、互斥、信号量与经典问题 |
| [第七章 死锁](ch7.md) | 柳晴第7章PPT；必要条件、银行家算法、检测与恢复 |
| [第八章 主存管理](ch8.md) | Main Memory PDF全部101页；11月19日、24日、26日及12月复习 |
| [第九章 虚拟内存](ch9.md) | Virtual Memory PDF全部102页；11月26日、12月1日、3日及复习 |
| [第十章 文件系统接口](ch10.md) | 12月8日原投影课件，结合12月17日、22日共享与链接复习 |
| [第十一章 文件系统实现](ch11.md) | 12月10日、15日原投影课件，结合17日、22日完整题目 |
| [第十二章 大容量存储](ch12.md) | 12月22日、24日原投影课件；磁盘调度、格式化、交换空间及RAID |
| [第十三章 I/O系统](ch13.md) | 12月24日原投影课件；设备、控制方式、软件层次、缓冲与SPOOLing |

## Linux专题课件目录

| 对应课件 | 笔记与课堂来源 |
| --- | --- |
| L1 Linux概述（72页） | [Linux概述](linux1.md)，11月12日 |
| L2 Linux内核（38页） | [Linux内核](linux2.md)，11月12日，结构、构建与启动 |
| L3 Linux内核模块（14页） | [Linux内核模块](linux3.md)，11月12日引入、17日演示 |
| L4 Linux系统调用（38页） | [Linux系统调用](linux4.md)，11月17日 |
| L5 Linux进程管理（89页） | [Linux进程管理](linux5.md)，11月17日、19日 |
| L6 Linux内存管理（85页） | [Linux内存管理](linux6.md)，12月3日及相关复习 |
| Linux文件系统投影课件 | [Linux文件系统](linux-filesystem.md)，12月15日、22日 |

原理章说明通用模型、算法与解题方法；Linux专题展开对应实现、数据结构和历史版本条件。两者通过链接衔接，避免把同一定义和例题重复写成长段。

## 最新节次与笔记对应

回放链接使用平台真实sub_id。同日两节是不同来源；同一章在多次课堂出现时仍合并到一篇正文。

| 日期 | 节次ID与回放 | 主要笔记归属／来源状态 |
| --- | --- | --- |
| 2026-09-15 | [1967476](https://classroom.zju.edu.cn/livingroom?course_id=87105&sub_id=1967476&tenant_code=112) | 导读、第一章 |
| 2026-09-17 | [2037813](https://classroom.zju.edu.cn/livingroom?course_id=87105&sub_id=2037813&tenant_code=112) | 第一章；可用OS字幕 |
| 2026-09-17 | [2037812](https://classroom.zju.edu.cn/livingroom?course_id=87105&sub_id=2037812&tenant_code=112) | 平台字幕全节疑似异课，排除该字幕 |
| 2026-09-20 | [2037822](https://classroom.zju.edu.cn/livingroom?course_id=87105&sub_id=2037822&tenant_code=112) | 第一章 |
| 2026-09-22 | [2037831](https://classroom.zju.edu.cn/livingroom?course_id=87105&sub_id=2037831&tenant_code=112) | 第二章 |
| 2026-09-29 | [2037843](https://classroom.zju.edu.cn/livingroom?course_id=87105&sub_id=2037843&tenant_code=112) | 第二章、第三章 |
| 2026-10-08 | [2037852](https://classroom.zju.edu.cn/livingroom?course_id=87105&sub_id=2037852&tenant_code=112) | 第三章；仅OS片段 |
| 2026-10-08 | [2037851](https://classroom.zju.edu.cn/livingroom?course_id=87105&sub_id=2037851&tenant_code=112) | 第三章；部分混课并有缺段 |
| 2026-10-13 | [2037863](https://classroom.zju.edu.cn/livingroom?course_id=87105&sub_id=2037863&tenant_code=112) | 第四章、第三章 |
| 2026-10-15 | [2037871](https://classroom.zju.edu.cn/livingroom?course_id=87105&sub_id=2037871&tenant_code=112) | 第五章；前半异课排除 |
| 2026-10-20 | [2037882](https://classroom.zju.edu.cn/livingroom?course_id=87105&sub_id=2037882&tenant_code=112) | 第五章 |
| 2026-10-22 | [2037889](https://classroom.zju.edu.cn/livingroom?course_id=87105&sub_id=2037889&tenant_code=112) | 第五章、第六章 |
| 2026-10-27 | [2037896](https://classroom.zju.edu.cn/livingroom?course_id=87105&sub_id=2037896&tenant_code=112) | 第六章 |
| 2026-10-29 | [2037903](https://classroom.zju.edu.cn/livingroom?course_id=87105&sub_id=2037903&tenant_code=112) | 第六章 |
| 2026-11-03 | [2037910](https://classroom.zju.edu.cn/livingroom?course_id=87105&sub_id=2037910&tenant_code=112) | 第六章 |
| 2026-11-05 | [2037917](https://classroom.zju.edu.cn/livingroom?course_id=87105&sub_id=2037917&tenant_code=112) | 第六章、第七章 |
| 2026-11-10 | [2040103](https://classroom.zju.edu.cn/livingroom?course_id=87105&sub_id=2040103&tenant_code=112) | 第七章 |
| 2026-11-12 | [2037924](https://classroom.zju.edu.cn/livingroom?course_id=87105&sub_id=2037924&tenant_code=112) | 原理回顾、Linux L1—L3 |
| 2026-11-17 | [2037927](https://classroom.zju.edu.cn/livingroom?course_id=87105&sub_id=2037927&tenant_code=112) | 第三章、Linux L3—L5 |
| 2026-11-19 | [2037931](https://classroom.zju.edu.cn/livingroom?course_id=87105&sub_id=2037931&tenant_code=112) | 第五章、第八章、Linux L5 |
| 2026-11-24 | [2037934](https://classroom.zju.edu.cn/livingroom?course_id=87105&sub_id=2037934&tenant_code=112) | 第八章 |
| 2026-11-26 | [2037938](https://classroom.zju.edu.cn/livingroom?course_id=87105&sub_id=2037938&tenant_code=112) | 第八章、第九章 |
| 2026-12-01 | [2037940](https://classroom.zju.edu.cn/livingroom?course_id=87105&sub_id=2037940&tenant_code=112) | [第九章](ch9.md)：页面置换及完整轨迹 |
| 2026-12-03 | [2037943](https://classroom.zju.edu.cn/livingroom?course_id=87105&sub_id=2037943&tenant_code=112) | [第九章](ch9.md)、[Linux内存管理](linux6.md)：帧分配、工作集、Buddy/slab |
| 2026-12-08 | [2037948](https://classroom.zju.edu.cn/livingroom?course_id=87105&sub_id=2037948&tenant_code=112) | [第十章](ch10.md)：文件、目录、访问、共享和保护 |
| 2026-12-10 | [2037953](https://classroom.zju.edu.cn/livingroom?course_id=87105&sub_id=2037953&tenant_code=112) | [第十一章](ch11.md)：文件系统实现与分配 |
| 2026-12-15 | [2037956](https://classroom.zju.edu.cn/livingroom?course_id=87105&sub_id=2037956&tenant_code=112) | [第十一章](ch11.md)、[Linux文件系统](linux-filesystem.md)、内存复习 |
| 2026-12-17 | [2037959](https://classroom.zju.edu.cn/livingroom?course_id=87105&sub_id=2037959&tenant_code=112) | [第八章](ch8.md)、[第九章](ch9.md)、文件复习 |
| 2026-12-22 | [2037963](https://classroom.zju.edu.cn/livingroom?course_id=87105&sub_id=2037963&tenant_code=112) | [第十一章](ch11.md)、[第十二章](ch12.md)、[最新实验范围](ch0.md) |
| 2026-12-24 | [2037967](https://classroom.zju.edu.cn/livingroom?course_id=87105&sub_id=2037967&tenant_code=112) | [第十二章](ch12.md)、[第十三章](ch13.md)、[考核更新](ch0.md) |
| 2026-12-29 | [2037970](https://classroom.zju.edu.cn/livingroom?course_id=87105&sub_id=2037970&tenant_code=112) | 暂未取得字幕（接口无数据），本次不生成课堂内容 |
| 2027-01-04 | [2037974](https://classroom.zju.edu.cn/livingroom?course_id=87105&sub_id=2037974&tenant_code=112) | 未来节次，无字幕，等待实际课堂来源 |


## 考核证据与阅读方法

**实验考试**与**理论笔试**分别记录。12月22日00:03—00:04说明PTA、C语言编程提交、测试输入输出，不需要编译内核；00:54把此前泛称的“内存管理”明确收窄为“内存地址翻译”，另一个方向为调度。12月24日仍说时长可能调整、正在讨论，不把旧的两小时或一个半小时口述写成最终安排。详细原话、工具限制中的不清处及实验报告提醒见[课程导读](ch0.md)。

11月12日明确说Linux内核分析部分不考，不能扩展为所有操作系统原理和实验机制都不考。后续各章的“考试提示”“老师强调”均保留日期与来源；“复习建议”属于学习推断。12月24日“第一章，跟第七章”的复习口述按原话记录，不自行改写成第一至第七章。2027年1月4日最终复习尚无字幕。

每个知识点的 **AI讲解** 融合课件与课堂材料，说明定义、条件、过程和易错点；**老师上课讲解**是对应清洗稿可核对的连续原话，不连续节选用省略号分隔。日期＋HH:MM表示该节的讲解时间。**无字幕**槽位只表示该知识由课件补充，不冒充老师说过，更不自动代表必考。

原PDF页码采用从封面开始的物理页码，可能与页脚编号不同；平台原图采用“日期＋原始截图编号”，编号从0000开始，不能当成未取得的原PPT物理页。必要图直接取原课件页面或平台投影截图，保留原版式、代码、题表与批注。计算题先核对单位、地址位宽、分配条件和初值，再按步骤推演；篇幅和阅读时间由页面统计给出。

## 来源边界

9月17日2037812全节为异课内容；10月8日部分混入工业安全且35—56分钟缺段；10月15日前半混入生物矿化。这些异常不会因平台显示“字幕下载成功”而变成OS知识。原有章节沿用已核对正文，本次重点清洗与整合13节涉及后续章、Linux资料及新增课堂的讲解，并保存30节重新取得的原字幕供回查。

课件有部分旧系统、IA32/32位地址空间、历史内核结构与自身术语或数值错误，正文按实际来源注明语境。课件与口述冲突、投影参数缺失和课堂纠错分别记录；截图能补齐表格，不一定能恢复缺失口头讲解。课间、测验无内容片段和课后杂音不纳入知识正文。

课程入口：[智云课堂操作系统87105](https://classroom.zju.edu.cn/coursedetail?course_id=87105&tenant_code=112)。
