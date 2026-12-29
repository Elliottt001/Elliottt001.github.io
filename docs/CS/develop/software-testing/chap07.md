# 第7章｜测试执行与缺陷管理

测试执行从用例得到实际结果，缺陷管理跟踪异常从登记到验证关闭的全过程。

## 执行用例，比较实际与预期

**AI讲解**

测试设计之后、测试提交之前是 **Test Execution**。准备环境与构建，先冒烟验证关键功能是否能运行，再由人、脚本或智能体按 **Test Step** 执行用例，将 **Actual Result** 与 **Expected Result** 比较。结果不符时，先核查版本、环境、测试数据与预期，再记录异常供评审；执行结果随后用于测试报告。课件第 2、4 页。

**老师上课讲解（11-26 01:25）**

> 一个测试用例有 Test Step，人就按照它的步骤去做，机器、Agent 也是按照那个步骤去做。按照步骤做，系统没有给出 Expected Result，我们认为遇到了一个 Bug，发现了一个 Defect。

## 缺陷单字段与复现证据

**AI讲解**

**Summary** 一句话概括问题，**Description** 写复现步骤、实际结果和预期结果，附用例编号或证据链接。标明组件、平台和环境、Release/Build（或 Git Tag）、严重度及优先级。跟踪字段有报告人和日期、负责人、状态、类型、发现阶段、修复时间和备注。Bugzilla 示例里，**Depends on** 填须先修的缺陷 ID，**Blocks** 填被当前缺陷阻挡的 ID。课件第 3–4 页。

**老师上课讲解（11-26 01:30）**

> Description 要填一个 Reproduce，就是复现，怎么能够重复出现这个 Bug 的步骤。把 Test Step 复制过去，就是一个 Test Case 和一个 Defect 之间的配合。

## Severity 与 Priority

**AI讲解**

**Severity（严重度）**衡量影响，**Priority（优先级）**决定多快处理。课件表单示例中，P1 到 P5 从高到低；严重度菜单从 Blocker、Critical、Major 到 Normal、Minor、Trivial，另列 Enhancement。课堂例子是交易系统一个几乎无人使用的按钮会令界面崩溃，可以把严重度定高，按实际用户影响把修复优先级定低。课件第 3–4 页。

**老师上课讲解（11-26 01:28）**

> Priority 就是我有多快需要解决这个问题，是否紧迫。Severity 的意思是这个问题有多么严重。

## 缺陷评审、去重和延期

**AI讲解**

新单 **New** 进入评审。确认真缺陷后置 **Open** 并排优先级；暂不修用 **Deferred**。重复单关联原单；判定非缺陷或按给定信息无法复现时，分别记录 **Not a Bug** 或 **Cannot Duplicate**，必要时请报告人补充证据。课件第 5 页。老师强调要理解生命周期，复习时说明各状态由谁推动、为什么转移；期末是否单考缺陷跟踪，老师在 12 月 2 日仍未确定。

**老师上课讲解（11-26 01:32；12-02 00:06）**

> 最重要的是一个 Defect 的生命周期，大家要重视。
>
> ……
>
> 测试执行可能考一个 defect tracking，也可能不考。

## 修复、QA 验证、重开与关闭

**AI讲解**

课堂主线是 **New → Assigned → Resolved → Verified → Closed**。开发或智能体处理后置 Resolved，QA 用原用例核验。通过标 Verified，失败标 **Reopen** 并返回处理；课堂还要求发布后的回归确认通过再关单。Bugzilla 图另有 **Unconfirmed**，确认后可进入 New。系统的 **Resolved** 表示已有处理结果，结果可为 Fixed、Duplicate、Wontfix、Worksforme 或 Invalid。课件第 5–6 页。

![Bugzilla 缺陷状态图，含未确认、指派、解决、验证、关闭及重开路径](res/chap07/bug-life-cycle.jpg)

*课件 PDF 第 6 页。沿中间主线看开发转入 Resolved，再看 QA 通过走 Verified 和未通过走 Reopen 的两条路径；图中已验证或已关闭的问题也可以重开。*

**老师上课讲解（11-26 01:33）**

> 如果确实解决了，就标成 Verified；如果没有解决，就变成 Reopen。在这个情况下，QA 和开发人员以 QA 的判断为准。在一个 Release 以后的 Regression 过程中，我们会把这些 Defect 重新 Verify 一下，如果确实验证过了，就关掉，变成 Closed。

## TDD 作业中的 Issue Tracking

**AI讲解**

作业把当前系统与目标的功能差距登记成 Issue。**Summary** 填未实现的功能点，**Description** 填验收用例，由开发或智能体实现，再交 QA 验证。12 月 16 日的作业说明以 Product Backlog 定义验收用例，并要求发现缺陷后报告，鼓励修复。

**老师上课讲解（11-26 01:37；12-16 00:22）**

> 我的 Summary 应该填的是那个 Functional Point，而我的 Description 应该填的是那些 Test Case。
>
> ……
>
> 如果你测出来 bug，你不仅要报一个 bug，你最好把它修了，当然你不修也行。

---

课堂回放：[11 月 26 日](https://classroom.zju.edu.cn/livingroom?course_id=88563&sub_id=2001553&tenant_code=112) · [12 月 2 日](https://classroom.zju.edu.cn/livingroom?course_id=88563&sub_id=2003916&tenant_code=112) · [12 月 16 日](https://classroom.zju.edu.cn/livingroom?course_id=88563&sub_id=2010411&tenant_code=112)
