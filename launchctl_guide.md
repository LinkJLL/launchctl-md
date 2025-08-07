# launchctl 完整使用指南

> macOS 系统服务管理工具 - launchd 的命令行接口

## 📋 目录

- [概述](#概述)
- [核心概念](#核心概念)
- [基本命令](#基本命令)
- [配置文件 (Plist)](#配置文件-plist)
- [实用示例](#实用示例)
- [调试技巧](#调试技巧)
- [最佳实践](#最佳实践)
- [常见问题](#常见问题)
- [参考资料](#参考资料)

## 概述

`launchctl` 是 macOS 系统中用于管理 `launchd` 守护进程和代理的命令行工具。launchd 是 macOS 的系统初始化进程，负责管理系统启动、定时任务、服务监控等功能。

### 主要功能

- 🚀 **服务管理**：启动、停止、重启系统服务
- ⏰ **定时任务**：类似 cron 的定时执行功能
- 📊 **状态监控**：查看服务运行状态和资源使用
- 🔧 **调试支持**：提供丰富的调试和诊断功能

## 核心概念

### 域 (Domains)

launchd 使用域来组织和管理不同类型的服务：

| 域类型 | 格式 | 描述 | 权限要求 |
|--------|------|------|----------|
| **系统域** | `system/[service-name]` | 系统级守护进程 | root |
| **用户域** | `user/<uid>/[service-name]` | 用户级服务 | 对应用户 |
| **GUI域** | `gui/<uid>/[service-name]` | 图形界面相关服务 | 对应用户 |
| **登录域** | `login/<asid>/[service-name]` | 登录会话服务 | 对应用户 |
| **进程域** | `pid/<pid>/[service-name]` | 特定进程相关 | 进程所有者 |

### 配置文件位置

```bash
# 用户代理 (LaunchAgents)
~/Library/LaunchAgents/          # 用户自定义
/Library/LaunchAgents/           # 管理员提供
/System/Library/LaunchAgents/    # 系统提供

# 系统守护进程 (LaunchDaemons)
/Library/LaunchDaemons/          # 管理员提供
/System/Library/LaunchDaemons/   # 系统提供
```

## 基本命令

### 服务管理

#### 现代命令 (推荐)

```bash
# 加载服务
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/service.plist

# 卸载服务
launchctl bootout gui/$(id -u) ~/Library/LaunchAgents/service.plist

# 启用服务 (持久化)
launchctl enable gui/$(id -u)/com.example.service

# 禁用服务 (持久化)
launchctl disable gui/$(id -u)/com.example.service

# 立即启动服务
launchctl kickstart gui/$(id -u)/com.example.service

# 重启服务 (先杀死再启动)
launchctl kickstart -k gui/$(id -u)/com.example.service
```

#### 传统命令 (兼容性)

```bash
# 加载配置文件
launchctl load ~/Library/LaunchAgents/service.plist

# 卸载配置文件
launchctl unload ~/Library/LaunchAgents/service.plist

# 启动服务
launchctl start com.example.service

# 停止服务
launchctl stop com.example.service
```

### 状态查询

```bash
# 列出所有加载的服务
launchctl list

# 列出特定服务
launchctl list | grep com.example

# 查看服务详细信息
launchctl print gui/$(id -u)/com.example.service

# 查看域的所有服务
launchctl print gui/$(id -u)

# 查看禁用的服务
launchctl print-disabled gui/$(id -u)
```

### 调试命令

```bash
# 发送信号给服务
launchctl kill SIGTERM gui/$(id -u)/com.example.service
launchctl kill SIGKILL gui/$(id -u)/com.example.service

# 查看服务启动原因
launchctl blame gui/$(id -u)/com.example.service

# 调试模式启动
launchctl debug gui/$(id -u)/com.example.service --stdout --stderr
```

## 配置文件 (Plist)

### 基本结构

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <!-- 基本信息 -->
    <key>Label</key>
    <string>com.example.service</string>
    
    <!-- 程序路径和参数 -->
    <key>Program</key>
    <string>/usr/bin/python3</string>
    
    <key>ProgramArguments</key>
    <array>
        <string>/usr/bin/python3</string>
        <string>/path/to/script.py</string>
        <string>--argument</string>
    </array>
    
    <!-- 其他配置... -->
</dict>
</plist>
```

### 核心配置项

#### 1. 基本标识

```xml
<!-- 必需：服务唯一标识 -->
<key>Label</key>
<string>com.example.myservice</string>

<!-- 可选：是否默认加载 -->
<key>Disabled</key>
<false/>
```

#### 2. 程序执行

```xml
<!-- 方式1：指定程序路径 -->
<key>Program</key>
<string>/usr/bin/python3</string>

<!-- 方式2：程序 + 参数数组 -->
<key>ProgramArguments</key>
<array>
    <string>/usr/bin/python3</string>
    <string>/path/to/script.py</string>
    <string>--config</string>
    <string>/path/to/config.json</string>
</array>
```

#### 3. 运行条件

```xml
<!-- 定时执行：每天上午9点 -->
<key>StartCalendarInterval</key>
<dict>
    <key>Hour</key><integer>9</integer>
    <key>Minute</key><integer>0</integer>
</dict>

<!-- 间隔执行：每小时 -->
<key>StartInterval</key>
<integer>3600</integer>

<!-- 保持运行 -->
<key>KeepAlive</key>
<true/>

<!-- 加载时运行 -->
<key>RunAtLoad</key>
<true/>

<!-- 文件监控 -->
<key>WatchPaths</key>
<array>
    <string>/path/to/watch</string>
</array>
```

#### 4. 环境设置

```xml
<!-- 工作目录 -->
<key>WorkingDirectory</key>
<string>/path/to/workdir</string>

<!-- 环境变量 -->
<key>EnvironmentVariables</key>
<dict>
    <key>PATH</key>
    <string>/usr/local/bin:/usr/bin:/bin</string>
    <key>MY_CONFIG</key>
    <string>production</string>
</dict>

<!-- 标准输入输出 -->
<key>StandardOutPath</key>
<string>/var/log/myservice.log</string>

<key>StandardErrorPath</key>
<string>/var/log/myservice.err</string>
```

#### 5. 资源限制

```xml
<!-- 进程类型 -->
<key>ProcessType</key>
<string>Background</string> <!-- Background|Standard|Interactive|Adaptive -->

<!-- 资源限制 -->
<key>SoftResourceLimits</key>
<dict>
    <key>NumberOfFiles</key>
    <integer>1024</integer>
    <key>NumberOfProcesses</key>
    <integer>10</integer>
</dict>

<!-- Nice 值 -->
<key>Nice</key>
<integer>10</integer>
```

## 实用示例

### 示例1：Python 脚本定时任务

创建一个每天定时运行的 Python 脚本服务：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.mycompany.dailybackup</string>
    
    <key>ProgramArguments</key>
    <array>
        <string>/usr/bin/python3</string>
        <string>/Users/username/scripts/backup.py</string>
        <string>--config</string>
        <string>/Users/username/scripts/backup_config.json</string>
    </array>
    
    <key>StartCalendarInterval</key>
    <dict>
        <key>Hour</key><integer>2</integer>
        <key>Minute</key><integer>30</integer>
    </dict>
    
    <key>WorkingDirectory</key>
    <string>/Users/username/scripts</string>
    
    <key>StandardOutPath</key>
    <string>/Users/username/logs/backup.log</string>
    
    <key>StandardErrorPath</key>
    <string>/Users/username/logs/backup.err</string>
    
    <key>RunAtLoad</key>
    <false/>
    
    <key>KeepAlive</key>
    <false/>
</dict>
</plist>
```

### 示例2：Web 服务守护进程

创建一个持续运行的 Web 服务：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.mycompany.webserver</string>
    
    <key>ProgramArguments</key>
    <array>
        <string>/usr/local/bin/node</string>
        <string>/Users/username/webserver/app.js</string>
    </array>
    
    <key>WorkingDirectory</key>
    <string>/Users/username/webserver</string>
    
    <key>EnvironmentVariables</key>
    <dict>
        <key>NODE_ENV</key>
        <string>production</string>
        <key>PORT</key>
        <string>3000</string>
    </dict>
    
    <key>StandardOutPath</key>
    <string>/Users/username/logs/webserver.log</string>
    
    <key>StandardErrorPath</key>
    <string>/Users/username/logs/webserver.err</string>
    
    <key>KeepAlive</key>
    <true/>
    
    <key>RunAtLoad</key>
    <true/>
    
    <key>ProcessType</key>
    <string>Interactive</string>
</dict>
</plist>
```

### 示例3：文件监控服务

监控文件变化并执行操作：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.mycompany.filewatcher</string>
    
    <key>ProgramArguments</key>
    <array>
        <string>/usr/bin/python3</string>
        <string>/Users/username/scripts/file_watcher.py</string>
    </array>
    
    <key>WatchPaths</key>
    <array>
        <string>/Users/username/watched_folder</string>
    </array>
    
    <key>WorkingDirectory</key>
    <string>/Users/username/scripts</string>
    
    <key>StandardOutPath</key>
    <string>/Users/username/logs/filewatcher.log</string>
    
    <key>StandardErrorPath</key>
    <string>/Users/username/logs/filewatcher.err</string>
    
    <key>ProcessType</key>
    <string>Background</string>
</dict>
</plist>
```

## 调试技巧

### 1. 验证配置文件

```bash
# 检查 plist 语法
plutil -lint ~/Library/LaunchAgents/service.plist

# 格式化查看内容
plutil -p ~/Library/LaunchAgents/service.plist
```

### 2. 查看服务状态

```bash
# 查看服务是否加载
launchctl list | grep com.example.service

# 查看详细状态
launchctl print gui/$(id -u)/com.example.service

# 查看最后退出状态
launchctl list com.example.service
```

### 3. 日志查看

```bash
# 查看 launchd 相关日志
log show --predicate 'subsystem == "com.apple.launchd"' --last 1h

# 查看特定进程日志
log show --predicate 'process == "your_process_name"' --last 1h

# 实时监控日志
log stream --predicate 'subsystem == "com.apple.launchd"'
```

### 4. 调试模式

```bash
# 以调试模式启动
launchctl debug gui/$(id -u)/com.example.service --stdout --stderr

# 查看启动原因
launchctl blame gui/$(id -u)/com.example.service

# 手动测试程序
/usr/bin/python3 /path/to/script.py --test-args
```

### 5. 常见问题诊断

```bash
# 检查文件权限
ls -la ~/Library/LaunchAgents/service.plist

# 检查路径是否存在
ls -la /path/to/your/program

# 验证程序可执行性
which python3
python3 --version
```

## 最佳实践

### 1. 文件命名和组织

- **命名规则**：使用反向域名格式 `com.company.service.plist`
- **文件权限**：确保 plist 文件只有所有者可写
- **路径使用**：总是使用绝对路径

```bash
# 设置正确权限
chmod 644 ~/Library/LaunchAgents/com.example.service.plist
```

### 2. 日志管理

- 总是配置 `StandardOutPath` 和 `StandardErrorPath`
- 使用日志轮转避免文件过大
- 定期清理旧日志

```xml
<key>StandardOutPath</key>
<string>/Users/username/logs/service.log</string>
<key>StandardErrorPath</key>
<string>/Users/username/logs/service.err</string>
```

### 3. 错误处理

- 在脚本中实现优雅的信号处理
- 使用适当的退出码
- 实现重试机制

```python
import signal
import sys

def signal_handler(signum, frame):
    print(f'Received signal {signum}, exiting gracefully...')
    sys.exit(0)

signal.signal(signal.SIGTERM, signal_handler)
signal.signal(signal.SIGINT, signal_handler)
```

### 4. 资源管理

- 设置合适的 `ProcessType`
- 配置资源限制防止资源泄露
- 对于后台任务使用 `Background` 类型

```xml
<key>ProcessType</key>
<string>Background</string>

<key>SoftResourceLimits</key>
<dict>
    <key>NumberOfFiles</key>
    <integer>256</integer>
</dict>
```

### 5. 安全考虑

- 避免在 plist 中硬编码敏感信息
- 使用环境变量传递配置
- 限制文件和网络访问权限

## 常见问题

### Q: 服务无法启动怎么办？

**A: 按以下步骤排查：**

1. 验证 plist 语法：`plutil -lint service.plist`
2. 检查程序路径：确保程序存在且可执行
3. 查看权限：`ls -la service.plist`
4. 检查日志：`log show --predicate 'subsystem == "com.apple.launchd"' --last 10m`

### Q: 定时任务不执行？

**A: 检查以下项：**

1. 确认 `StartCalendarInterval` 配置正确
2. 检查系统时间和时区设置
3. 验证服务已正确加载：`launchctl list | grep service-name`
4. Mac 睡眠时定时任务会延迟执行

### Q: 如何让服务开机自启？

**A: 有几种方式：**

1. 设置 `RunAtLoad` 为 true
2. 使用 `KeepAlive` 保持运行
3. 确保 plist 文件在正确位置

### Q: 服务频繁重启怎么办？

**A: 可能的原因：**

1. 程序快速退出触发了节流机制
2. 检查程序逻辑，确保不会立即退出
3. 查看退出状态码：`launchctl print gui/$(id -u)/service`
4. 考虑使用 `ThrottleInterval` 设置重启间隔

### Q: 如何更新服务配置？

**A: 标准流程：**

```bash
# 1. 停止并卸载服务
launchctl bootout gui/$(id -u) ~/Library/LaunchAgents/service.plist

# 2. 修改 plist 文件
vim ~/Library/LaunchAgents/service.plist

# 3. 重新加载服务
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/service.plist
```

## 参考资料

### 官方文档

- [launchctl(1) manual page](x-man-page://1/launchctl)
- [launchd.plist(5) manual page](x-man-page://5/launchd.plist)
- [launchd(8) manual page](x-man-page://8/launchd)

### 有用的命令

```bash
# 查看帮助
man launchctl
man 5 launchd.plist

# 获取当前用户 UID
id -u

# 查看系统版本
sw_vers
```

### 在线资源

- [Apple Developer Documentation](https://developer.apple.com/library/archive/documentation/MacOSX/Conceptual/BPSystemStartup/)
- [launchd.info](https://www.launchd.info/) - 社区维护的 launchd 资源

---

*创建时间：2025-08-07*  
*版本：1.0*  
*适用系统：macOS 10.10+*
