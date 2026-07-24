# AppleDeviceConnectionIssue
中国苹果设备通过USB连接Windows不识别的问题排查记录

# Windows 11 能看到 iPad，但 iTunes 无法识别：一次完整排障与修复记录

> 适用场景：iPad 通过 USB 连接 Windows 11 后，系统有连接提示音，iPad 也弹出“信任此电脑”，设备管理器能看到 Apple 设备，但 iTunes 始终不显示设备图标。  
> 本文来自一次真实排障，已删除用户名、设备标识、具体时间、安装路径中的个人信息及其他敏感内容。

## 先说结论

这次故障不是 iPad 硬件、数据线或 USB 接口损坏，而是 Windows 中存在一套不完整且不匹配的 Apple 设备驱动链：

1. Windows 能通过残留的 `appleusb.inf` 驱动枚举到 iPad，所以设备管理器显示正常；
2. 传统 iTunes 所需的 **Apple Mobile Device Service（AMDS）** 最初并未安装；
3. 补装 AMDS 后，设备仍绑定在原来的 `appleusb.inf` 上，iTunes 无法完成配对；
4. 从与 iTunes 配套的 `AppleMobileDeviceSupport64.msi` 中提取并安装 `usbaapl64.inf`，同时移除确认无误的旧驱动包后，iTunes 立即识别到 iPad。

一句话概括：

> **设备管理器显示“正常”只代表某个驱动已加载，不代表加载的是当前 iTunes 能正常使用的那套驱动。**

---

## 一、故障表现

本案例最初出现了以下现象：

- iPad 接入电脑后会充电；
- Windows 有 USB 连接提示音；
- iPad 会弹出“要信任此电脑吗”，输入密码并点“信任”；
- 设备管理器能看到：
  - `Apple Mobile Device USB Composite Device`
  - `Apple Mobile Device USB Device`
- 设备状态为 `OK`，没有黄色感叹号；
- iTunes 左上角始终没有 iPad 图标；
- Apple Devices 也曾无法识别设备；
- “此电脑”中有时能出现 `Apple iPad`，但点开后资源管理器卡住或未响应；
- 每次重新连接都会再次弹出“信任此电脑”，说明配对没有被稳定保存。

需要先澄清：iPad 不会像 U 盘一样显示一个独立盘符。资源管理器里的 `Apple iPad → Internal Storage → DCIM` 主要是照片/视频访问路径，与 iTunes 的设备管理链路不是一回事。

---

## 二、诊断思路：逐层确认，而不是反复重装

可以把整个连接链路理解为：

```text
iPad 硬件与数据线
        ↓
Windows USB 枚举
        ↓
Apple USB 驱动
        ↓
Apple Mobile Device Service（AMDS）
        ↓
电脑与 iPad 的配对记录
        ↓
iTunes 设备通信进程
        ↓
iTunes 显示设备
```

只要按层检查，就能知道问题到底卡在哪里。

### 1. 先确认 USB 硬件是否真的被识别

保持 iPad 已解锁、已连接，在“管理员 PowerShell”中运行：

```powershell
Get-PnpDevice -PresentOnly |
Where-Object {
    $_.FriendlyName -match "Apple|iPad" -or
    $_.InstanceId -match "VID_05AC"
} |
Format-Table Status, Class, FriendlyName, InstanceId -Auto
```

判断方法：

- 完全没有输出：优先检查数据线、USB 口、扩展坞、iPad 解锁状态和信任提示；
- 有输出但状态为 `Error` 或 `Unknown`：优先检查驱动绑定；
- Apple 相关设备均为 `OK`：说明 USB 枚举已成功，但不能据此认定 iTunes 的驱动链也正确。

本案例中三项 Apple 设备均为 `OK`，因此 iPad 接口、数据线和基础 USB 通信大概率没有硬件故障。

### 2. 检查 Apple Mobile Device Service

在管理员 PowerShell 或管理员 CMD 中运行：

```powershell
sc.exe query "Apple Mobile Device Service"
```

如果看到：

```text
OpenService FAILED 1060
指定的服务未安装
```

说明设备管理器虽然有 Apple USB 设备，但 iTunes 依赖的 AMDS 服务并不存在。

再确认服务程序是否存在：

```powershell
Test-Path "$env:ProgramFiles\Common Files\Apple\Mobile Device Support\AppleMobileDeviceService.exe"
```

- 返回 `True`：程序文件存在，可能只是服务未注册或未启动；
- 返回 `False`：`Apple Mobile Device Support` 组件没有完整安装。

本案例最初返回 `False`，服务查询同时报 1060，这是第一个明确异常。

### 3. 检查是否混装 Apple Devices 与传统 iTunes

Apple 目前推荐在 Windows 上使用 **Apple Devices** 管理、备份、更新和同步 iPhone/iPad。若只想继续使用传统 iTunes，应先明确选择一套设备管理方案，避免两套环境的组件或驱动残留干扰判断。

检查 Apple Devices 商店包：

```powershell
Get-AppxPackage AppleInc.AppleDevices |
Select-Object Name, Version, Status, InstallLocation
```

本案例的处理目标是“只使用 iTunes”，因此先卸载了 Apple Devices，并保留 iTunes。  
如果你打算使用 Apple Devices，就不应照搬本文后面的旧驱动删除步骤，而应优先修复或重装 Apple Devices。

### 4. 补装缺失的 Apple Mobile Device Support

普通的“修复 iTunes”没有补回 AMDS，于是从与当前 iTunes 配套的离线安装包中找到：

```text
AppleMobileDeviceSupport64.msi
```

直接安装该组件。安装完成后再次检查：

```powershell
Test-Path "$env:ProgramFiles\Common Files\Apple\Mobile Device Support\AppleMobileDeviceService.exe"
sc.exe query "Apple Mobile Device Service"
```

预期结果：

```text
True
STATE : 4  RUNNING
```

如服务存在但未运行，可执行：

```powershell
Set-Service -DisplayName "Apple Mobile Device Service" -StartupType Automatic
Start-Service -DisplayName "Apple Mobile Device Service"
```

至此，AMDS 缺失的问题解决了，但本案例中的 iTunes 仍然没有识别到设备，说明还有下一层问题。

### 5. 检查信任配对是否真正完成

Windows 端的 Apple 配对记录通常位于：

```text
%ProgramData%\Apple\Lockdown
```

检查文件：

```powershell
Get-ChildItem "$env:ProgramData\Apple\Lockdown" -Force |
Select-Object Name, Length, LastWriteTime
```

本案例中点击“信任”后，最初该目录一直为空；修复权限后只能生成 `SystemConfiguration.plist`，但没有生成新的设备配对文件。这个现象说明：

- AMDS 已经能够写入目录；
- iPad 端也确实发起了信任操作；
- 但完整配对握手仍未完成。

如果你的 `Lockdown` 目录正常有配对文件，不要随意修改它。只有在“每次连接都重复询问信任、目录持续为空”时，才考虑重建。

可逆的重建方式如下：

```powershell
Stop-Service -DisplayName "Apple Mobile Device Service" -Force

$Lockdown = "$env:ProgramData\Apple\Lockdown"

if (Test-Path $Lockdown) {
    Rename-Item $Lockdown (
        "Lockdown.backup-" + (Get-Date -Format "yyyyMMdd-HHmmss")
    )
}

New-Item -ItemType Directory -Path $Lockdown -Force | Out-Null
Start-Service -DisplayName "Apple Mobile Device Service"
```

如果目录由管理员手动创建，而 AMDS 仍不能写入，可检查权限：

```powershell
icacls.exe "$env:ProgramData\Apple\Lockdown"
```

本案例使用以下命令恢复继承，并给本地服务、SYSTEM 和管理员组所需权限：

```powershell
Stop-Service -DisplayName "Apple Mobile Device Service" -Force

icacls.exe "$env:ProgramData\Apple\Lockdown" /inheritance:e

icacls.exe "$env:ProgramData\Apple\Lockdown" /grant:r `
  '*S-1-5-19:(OI)(CI)(M)' `
  '*S-1-5-18:(OI)(CI)(F)' `
  '*S-1-5-32-544:(OI)(CI)(F)'

Start-Service -DisplayName "Apple Mobile Device Service"
```

这些 SID 分别代表：

- `S-1-5-19`：Local Service；
- `S-1-5-18`：SYSTEM；
- `S-1-5-32-544`：本机管理员组。

这一步只解决了目录写入问题，并不是本案例的最终修复。

### 6. 检查 iTunes 辅助进程

打开 iTunes、连接 iPad 后运行：

```powershell
Get-Process -ErrorAction SilentlyContinue |
Where-Object {
    $_.ProcessName -match "AppleMobileDevice|iTunesHelper|iPodService|distnoted"
} |
Select-Object ProcessName, Id, Path
```

本案例确认了 AMDS、`AppleMobileDeviceHelper`、`distnoted` 等进程已经运行，`iTunesHelper.exe` 也能手动启动，但配对仍不成功。因此问题继续向下收敛到“设备当前绑定了哪个驱动”。

---

## 三、找到根因：设备绑定的是 `appleusb.inf`

保持 iPad 已连接，在管理员 PowerShell 中运行：

```powershell
$Device = Get-PnpDevice -PresentOnly |
Where-Object {
    $_.FriendlyName -eq "Apple Mobile Device USB Device"
} |
Select-Object -First 1

$Device | Format-List FriendlyName, InstanceId, Status

pnputil.exe /enum-devices /instanceid "$($Device.InstanceId)" /drivers
```

输出中需要重点看：

- `Published Name` / 发布名称；
- `Original Name` / 原始名称；
- 当前使用的驱动及匹配驱动。

本案例看到：

```text
Published Name：oemXX.inf
Original Name：appleusb.inf
```

其中 `oemXX.inf` 是 Windows 将第三方驱动导入驱动仓库后分配的本机名称，每台电脑的数字都不同，不能照抄别人的编号。

这时已经可以解释全部现象：

- `appleusb.inf` 让 Windows 能枚举设备，所以设备管理器显示 `OK`；
- AMDS 后来虽然已经补装，但当前 iPad 仍未绑定到与这套传统 iTunes/AMDS 配套的 `usbaapl64.inf`；
- 因此信任配对无法完成，iTunes 也不会显示设备图标。

---

## 四、最终解决方法

> 以下操作会修改 Windows 驱动仓库，必须使用管理员权限。  
> 先创建系统还原点，并且只删除已经确认属于 Apple、原始名称为 `appleusb.inf` 的那个 `oemXX.inf`。不要照抄示例编号，也不要删除 AMD、Intel、ASMedia、USB Root Hub 等其他驱动。

### 第 1 步：准备与当前 iTunes 配套的传统驱动

使用与已安装 iTunes 同版本、来源可信的 `iTunes64Setup.exe`。不要从第三方驱动网站单独下载 INF、SYS 或 DLL。

可使用 7-Zip 打开安装包，再打开其中的：

```text
AppleMobileDeviceSupport64.msi
```

从 MSI 中提取与 `usbaapl64.inf` 同一驱动包的文件，至少包括：

```text
usbaapl64.inf
usbaapl64.cat
usbaapl64.sys
usbaaplrc.dll
```

将它们保存在同一文件夹，并尽量保持安装包内的目录结构。例如：

```text
D:\AMDS_Driver
```

先确认 INF 存在：

```powershell
$DriverDir = "D:\AMDS_Driver"
Test-Path "$DriverDir\usbaapl64.inf"
```

必须返回 `True`，再进行下一步。

### 第 2 步：记录并移除已确认的残留驱动包

先从前面的 `pnputil /enum-devices ... /drivers` 输出中记下实际发布名称，例如 `oemXX.inf`。

然后：

1. 关闭 iTunes；
2. 拔掉 iPad；
3. 停止 AMDS；
4. 删除已经确认的驱动包。

```powershell
Stop-Service -DisplayName "Apple Mobile Device Service" -Force

pnputil.exe /delete-driver oemXX.inf /uninstall
```

如果明确提示驱动仍在使用，并且已经确认替代驱动文件完整，才考虑：

```powershell
pnputil.exe /delete-driver oemXX.inf /uninstall /force
```

注意：

- 命令中必须填写本机查到的 `oemXX.inf`；
- 不能直接写 `appleusb.inf`；
- 删除前必须确认 `Original Name` 确实是 `appleusb.inf`；
- 如果还要继续使用 Apple Devices，不要执行这一分支。

### 第 3 步：安装 `usbaapl64.inf`

在管理员 PowerShell 中运行：

```powershell
$DriverDir = "D:\AMDS_Driver"

pnputil.exe /add-driver "$DriverDir\usbaapl64.inf" /install
```

预期看到类似：

```text
已成功添加驱动程序包
发布名称：oemYY.inf
驱动程序包已成功安装
```

随后启动服务并扫描设备：

```powershell
Start-Service -DisplayName "Apple Mobile Device Service"
pnputil.exe /scan-devices
```

如果 iPad 在安装驱动时没有连接，首次命令可能只会把驱动加入仓库。此时连接并解锁 iPad，再执行一次：

```powershell
pnputil.exe /add-driver "$DriverDir\usbaapl64.inf" /install
```

### 第 4 步：重新连接并确认

按以下顺序测试：

1. 先打开 iTunes；
2. 解锁 iPad，并停留在主屏幕；
3. 用支持数据传输的线直连电脑，暂时不经过 Hub、扩展坞或显示器；
4. iTunes 如弹出“继续”，先点击“继续”；
5. iPad 上点击“信任”并输入密码；
6. 等待约 30 秒，不要同时打开资源管理器里的 `Apple iPad`。

本案例完成到这里后，iTunes 左上角终于出现了 iPad 图标，问题解决。

可再次验证当前驱动：

```powershell
$Device = Get-PnpDevice -PresentOnly |
Where-Object {
    $_.FriendlyName -match "Apple Mobile Device USB"
} |
Select-Object -First 1

pnputil.exe /enum-devices /instanceid "$($Device.InstanceId)" /drivers
```

输出中应能看到与当前 iTunes/AMDS 配套的：

```text
Original Name：usbaapl64.inf
```

---

## 五、哪些现象曾经容易误导

### “设备管理器是 OK，所以驱动肯定没问题”

不一定。`OK` 只说明 Windows 成功加载了一个匹配驱动。本案例加载的是 `appleusb.inf`，它能完成 USB 枚举，却没有让当前的传统 iTunes 完成配对。

### “iPad 每次都弹信任，说明信任流程正常”

恰恰相反。如果同一台电脑反复要求信任，同时 `Lockdown` 中没有新的设备配对记录，通常说明配对没有被完整保存。

### “Apple Mobile Device Service 在运行，iTunes 就一定能识别”

AMDS 只是链路中的一层。服务正常并不代表 USB 驱动绑定、配对记录和 iTunes 辅助进程都正常。

### “此电脑里能看到 Apple iPad，就等于 iTunes 能连接”

不是。资源管理器走的是便携设备/照片访问路径，iTunes 使用 Apple 的设备通信与配对链路。两者可能一边正常、一边异常。

### “反复卸载重装 iTunes 总能解决”

本案例中普通重装和“修复”都没有补齐正确的服务及驱动绑定。只有逐层检查后，才发现真正问题是：

```text
AMDS 最初缺失
    +
设备仍绑定 appleusb.inf
    +
usbaapl64.inf 未正确释放和应用
```

---

## 六、操作前后的安全提醒

- 优先使用 Apple 官方或 Microsoft Store 提供的软件，不从第三方驱动站下载 Apple 驱动；
- 在操作 `pnputil /delete-driver` 前创建系统还原点；
- 先准备好替代驱动，再删除旧驱动；
- `oemXX.inf` 的编号每台电脑不同，必须现场查询；
- 只删除已经确认原始名称为 `appleusb.inf` 的目标包；
- 不要删除主板 USB 控制器、USB Root Hub 或其他厂商驱动；
- `Lockdown` 中保存的是本机与 Apple 设备的配对信息，重建后需要重新点击“信任”；
- 重置“位置与隐私”不会删除 iPad 中的照片和 App，但会重置相关隐私授权；
- 如果你准备使用 Apple Devices，而不是传统 iTunes，应优先走 Apple Devices 的官方修复路线，不要套用本文的 iTunes-only 驱动切换方案；
- `pnputil /add-driver ... /install` 不会无条件强制低优先级驱动覆盖高优先级驱动，应在安装后重新枚举确认实际绑定结果。

---

## 七、最短版排障清单

如果遇到相同问题，可以按以下顺序检查：

1. 换确认支持数据传输的线和主板直连 USB 口；
2. 解锁 iPad，完成电脑端“继续”和 iPad 端“信任”；
3. 用 `Get-PnpDevice` 确认 Apple 设备是否存在且状态为 `OK`；
4. 用 `sc.exe query "Apple Mobile Device Service"` 检查 AMDS；
5. 如果服务报 1060，补装 `AppleMobileDeviceSupport64.msi`；
6. 检查 `%ProgramData%\Apple\Lockdown` 是否能生成配对记录；
7. 用 `pnputil /enum-devices /instanceid ... /drivers` 查看实际绑定驱动；
8. 若明确处于纯 iTunes 环境，却仍绑定残留的 `appleusb.inf`，准备好 `usbaapl64.inf` 后再移除对应的 `oemXX.inf`；
9. 用 `pnputil /add-driver "<路径>\usbaapl64.inf" /install` 安装正确驱动；
10. 重启 AMDS、重新插入 iPad，再打开 iTunes。

---

## 八、官方资料

- [Apple：在 iPhone 或 iPad 上出现“信任此电脑”提示时的处理方法](https://support.apple.com/109054)
- [Apple：在 Windows 上重新启动 Apple Mobile Device Service](https://support.apple.com/102347)
- [Apple：Windows 版 Apple Music、Apple TV、Apple Devices 与 iTunes 的用途](https://support.apple.com/118290)
- [Apple：使用 iTunes 同步 iPhone、iPad 或 iPod](https://support.apple.com/108347)
- [Microsoft Learn：PnPUtil 命令语法](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/pnputil-command-syntax)
- [Microsoft Learn：卸载设备与驱动程序包](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/using-device-manager-to-uninstall-devices-and-driver-packages)

---

## 可直接放在论坛开头的摘要

Windows 11 能在设备管理器里看到 iPad、设备状态也是 `OK`，并不代表 iTunes 所需的驱动链完整。本次故障先后发现 AMDS 服务缺失，以及卸载 Apple Devices 后残留的 `appleusb.inf` 仍在接管设备。补装 `AppleMobileDeviceSupport64.msi`、从该 MSI 提取 `usbaapl64.inf`、删除现场确认的旧 `oemXX.inf` 并用 `pnputil` 安装正确驱动后，iTunes 立即恢复识别。排查重点不是反复重装，而是分别确认 USB 枚举、AMDS、配对记录和实际驱动绑定。
