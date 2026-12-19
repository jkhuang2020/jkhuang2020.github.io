---
date: 2026-12-19 08:45:42 +0800
layout: post
title: 系统运维工程师为什么一定要会 PowerShell
---

# 系统运维工程师为什么一定要会 PowerShell

做 Windows 运维久了之后，会发现一个很现实的问题：

很多事情点鼠标也能做，但只要服务器数量一多、账号一多、问题一急，纯靠图形界面就会越来越吃力。

比如：

- 领导问你 50 台服务器磁盘还有多少空间。
- 某个用户账号一直被锁，要快速查原因。
- 需要导出所有 AD 用户、部门、手机号、最后登录时间。
- DHCP 地址池快满了，要看哪些地址还在使用。
- 某台服务器服务异常，要批量检查同类服务状态。
- 想每天自动生成一份巡检报告。

这些场景如果每次都靠远程桌面、管理控制台、复制粘贴，效率很快就到天花板。

这也是我认为系统运维工程师一定要会 PowerShell 的原因。


![powershell-automation-inline](/assets/images/studio-ba6312652de593b6082b.png)


## 一、PowerShell 是 Windows 运维的标准工具

在 Windows Server 环境里，PowerShell 不是一个额外的脚本工具，而是微软自家管理体系的重要组成部分。

很多 Windows Server 角色和产品都提供了 PowerShell 命令，例如：

- Active Directory
- DNS Server
- DHCP Server
- Hyper-V
- Windows Failover Cluster
- IIS
- Exchange
- SQL Server
- Windows 服务和事件日志

图形界面能做的事情，很多背后其实也可以通过 PowerShell 完成。甚至有些批量操作，图形界面做起来很麻烦，但 PowerShell 一条命令就能完成。

例如查询服务状态：

```powershell
Get-Service
```

查询某个服务：

```powershell
Get-Service -Name Spooler
```

查询最近的系统错误日志：

```powershell
Get-WinEvent -LogName System -MaxEvents 50 |
    Where-Object { $_.LevelDisplayName -eq "Error" }
```

这些命令看起来简单，但它们背后代表的是一种能力：把原本需要点很多次的操作，变成可以重复执行、可以保存、可以自动化的命令。

## 二、PowerShell 特别适合批量运维

单台服务器出问题，图形界面还能接受。

如果是 20 台、50 台、100 台服务器呢？

比如要检查一批服务器的磁盘空间，可以先准备一个服务器列表：

```text
server01
server02
server03
```

然后用 PowerShell 逐台查询：

```powershell
$servers = Get-Content .\servers.txt

foreach ($server in $servers) {
    Get-CimInstance -ClassName Win32_LogicalDisk -ComputerName $server -Filter "DriveType=3" |
        Select-Object `
            @{Name="Server"; Expression={$server}},
            DeviceID,
            @{Name="SizeGB"; Expression={[math]::Round($_.Size / 1GB, 2)}},
            @{Name="FreeGB"; Expression={[math]::Round($_.FreeSpace / 1GB, 2)}},
            @{Name="FreePercent"; Expression={[math]::Round(($_.FreeSpace / $_.Size) * 100, 2)}}
}
```

这类脚本稍微整理一下，就可以导出 CSV、生成 HTML 报表，甚至接入定时任务每天自动运行。

对运维来说，这就不是“会写脚本”这么简单了，而是把日常工作从手工操作升级成自动化流程。

## 三、PowerShell 能让排障更快

排障时最怕什么？

不是报错，而是信息太分散。

你要看服务状态、日志、网络连通性、磁盘空间、进程、端口、账号、权限，每一项都要打开不同工具。如果靠手工点，很容易漏信息。

PowerShell 的好处是可以把这些信息统一采集出来。

例如检查网络连通性：

```powershell
Test-NetConnection 192.168.1.1 -Port 3389
```

检查 DNS 解析：

```powershell
Resolve-DnsName www.microsoft.com
```

查看某个进程：

```powershell
Get-Process | Sort-Object CPU -Descending | Select-Object -First 10
```

查看最近 20 条系统日志：

```powershell
Get-WinEvent -LogName System -MaxEvents 20
```

如果这些命令组合起来，就可以形成一套服务器基础巡检脚本。以后遇到问题，先跑一遍脚本，基础状态马上就出来。

这对排障效率提升非常明显。

## 四、PowerShell 和 AD、DNS、DHCP 配合非常好

如果你的工作里有 Windows Server，那么大概率绕不开 AD、DNS、DHCP。

PowerShell 在这些场景里很实用。

查询 AD 用户：

```powershell
Get-ADUser -Filter * -Properties Department,LastLogonDate |
    Select-Object Name,SamAccountName,Department,LastLogonDate
```

查询被锁定的账号：

```powershell
Search-ADAccount -LockedOut -UsersOnly
```

查询 DNS 记录：

```powershell
Get-DnsServerResourceRecord -ZoneName "example.local"
```

查询 DHCP 租约：

```powershell
Get-DhcpServerv4Lease -ScopeId 192.168.1.0
```

这些命令的价值不只是“查一下”，而是可以继续加工：

- 导出报表
- 按部门统计
- 过滤异常账号
- 生成巡检结果
- 发送邮件通知
- 接入监控系统

当你能把 AD、DNS、DHCP 这些基础服务的数据用脚本取出来，很多日常运维工作就会变得主动很多。

## 五、PowerShell 可以沉淀成自己的工具箱

运维工作有很多重复场景。

比如：

- 新员工入职创建账号
- 离职账号禁用和权限清理
- 批量修改用户属性
- 批量检查服务器补丁
- 批量检测服务状态
- 批量导出事件日志
- 批量检查磁盘空间
- 定期生成巡检报告

这些事情第一次写脚本可能要花时间，但写好以后就可以反复使用。

慢慢地，你会形成自己的 PowerShell 工具箱。

这个工具箱比临时搜索来的命令更有价值，因为它贴合自己的环境、命名规范、服务器清单、业务习惯和排障流程。


![powershell-efficiency-inline](/assets/images/studio-5dcd3f99971c1d552c43.png)


## 六、学习 PowerShell 应该从哪里开始

刚开始不建议直接追求复杂脚本。

可以先从这几个方向入手：

### 1. 学会查帮助

```powershell
Get-Help Get-Service
Get-Help Get-Process -Examples
```

### 2. 熟悉管道

```powershell
Get-Service | Where-Object {$_.Status -eq "Running"}
```

### 3. 学会筛选和排序

```powershell
Get-Process | Sort-Object CPU -Descending | Select-Object -First 10
```

### 4. 学会导出结果

```powershell
Get-Service | Export-Csv .\services.csv -NoTypeInformation -Encoding UTF8
```

### 5. 从真实工作问题开始写

不要为了学语法而学语法。

可以从这些小需求开始：

- 查询磁盘空间
- 导出 AD 用户
- 检查服务状态
- 查询最近错误日志
- 检查某个端口是否通
- 批量 Ping 服务器

每解决一个真实问题，就把脚本保存下来。时间久了，你的效率会慢慢拉开差距。

## 七、写 PowerShell 脚本要注意什么

生产环境里写脚本，不能只追求“能跑”。

至少要注意这些点：

- 不要把密码明文写进脚本。
- 批量修改前先支持查询模式。
- 涉及删除、禁用、修改权限时，要先导出备份。
- 脚本要有日志，方便追踪执行结果。
- 对失败的服务器要单独记录，不要静默跳过。
- 大批量操作要控制速度，避免对服务器造成压力。
- 重要变更建议加 `-WhatIf` 或二次确认。

例如支持预演：

```powershell
Disable-ADAccount -Identity "testuser" -WhatIf
```

这种习惯非常重要。运维脚本一旦写错，影响往往不是一台机器，而是一批机器。

## 总结

PowerShell 对系统运维工程师来说，不只是一个脚本语言。

它更像是 Windows 运维的自动化入口。

会 PowerShell，意味着你可以把很多重复工作自动化，把很多排障动作标准化，把很多检查结果报表化。

从长远看，它能帮你完成三个转变：

- 从手工操作，转向自动化执行。
- 从临时排障，转向标准化检查。
- 从经验处理，转向脚本和工具沉淀。

如果你平时维护 Windows Server、AD、DNS、DHCP、SQL Server，或者负责企业内部服务器巡检，那么 PowerShell 值得认真学。


