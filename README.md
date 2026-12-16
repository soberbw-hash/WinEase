<p align="center"><img src="public/brand-icon.png" width="76" alt="WinEase"></p>

# WinEase · Windows 检查与维护工具

**C 盘快满了，先查是哪一类文件占着空间。** WinEase 把缓存、个人大文件、开机项、系统状态和网络问题分开检查。看到建议以后，由你决定哪些执行、哪些先不动。

**[下载 Windows x64 安装版](https://github.com/soberbw-hash/WinEase/releases/latest)** · [清理规则](docs/cleanup-and-storage.md) · [网络诊断](docs/network-workspace.md) · [软件许可](LICENSE)

## 第一次打开

Windows 10 / 11 x64 在发行页下载 `x64-setup.exe` 结尾的文件，可用同一页的 `SHA256SUMS.txt` 核对。`.sig` 是签名，`latest.json` 是更新信息，都不是安装程序。

1. 首页点「一键检查」。**检查本身不修改系统。** 展开分类看文件路径、容量、开机项和具体建议。
2. 核对勾选项。个人大文件默认不选；不认识的应用、服务和系统建议可以先跳过。
3. 再确认「一键优化」。对照执行结果看哪些已完成、失败或跳过，不要把扫描估算当成实际释放的空间。

![一键检查页：左侧分类导航与首页检查入口](docs/readme/one-click-check.jpg)

<sub>两张界面图来自项目的浏览器预览，展示入口，不是某台 Windows 电脑的真实检查结果。</sub>

## C 盘满了：先分清「清理」和「空间管理」

![处理方式示意：确认清理缓存后直接删除，个人文件必须经过回收站，回收失败不永久删除](docs/readme/storage-safety.svg)

### 只想清缓存

在「清理」里扫描，展开系统和应用清理项，核对临时文件、日志、崩溃报告、网页与构建缓存等，**确认后直接删除**。关闭正在写入文件的应用再查，别把下载缓存与自己的下载成品混为一谈。

清理只扫描固定范围。网页、应用和图形缓存保留近 24 小时的文件，其他类别保留近 7 天的文件。链接、被占用的文件会跳过；执行前再次核对路径、大小和修改时间。

### 想知道是谁占了几十 GB

在「空间管理」选磁盘，点占用图里最大的方块逐层下钻。按大小排序找大文件，或看按 SHA-256 认定的重复文件组。**保留哪份还要看路径**，内容相同不代表两个工程都能少一份文件。

- 系统和程序文件只统计。可处理的个人文件先移入回收站；不支持回收就报告失败，不改成永久删除。
- 重复组必须留一份，移动前还会复核。回收站未清空前，磁盘可用空间可能没有明显变化。
- 占用图按逻辑大小统计，受保护目录和未读取内容可能造成差异。扫描上限为 20 万项或 180 秒，文件列表最多显示最大的 2,000 项。看到「部分结果」时不要当作全盘结论。

## 开机慢、弹窗多，先看应用管理

| 问题 | 使用入口 | 操作边界 |
| --- | --- | --- |
| 一开机就有不需要的程序 | 开机管理 | 可停用并恢复支持的当前用户 Run 项，不会结束已运行的进程。其他来源去 Windows 设置核对 |
| 想知道某个窗口是谁打开的 | 进程管理 | 看当前会话的进程和应用窗口，结束前先保存工作 |
| 相同弹窗反复出现 | 弹窗管理 | 按程序路径和完整窗口标题添加规则，只在工具运行时请求正常关闭。动态标题需分别设置 |
| 想深度卸载 | 安装深度卸载组件 | 由 [BCUninstaller](https://www.bcuninstaller.com/) 展示残留并确认，先检查是否包含共享数据 |

## 能连上 Wi-Fi，为什么还是打不开网页？

在「网络」先看连接、DNS、联网验证与代理。按诊断结果选择修复计划，执行前核对备份，结束后再复检。需要协助时可导出脱敏报告，分享前仍要自行检查。

![网络页：逐项检查连接、DNS、联网和代理状态](docs/readme/network-check.jpg)

- **工作网络或自定义网络**：先核对实际使用的代理、静态地址、路由和组织策略。网卡或网络栈重置可能中断连接，不能保证凭快照恢复所有设置。
- **测速**：主动点击后使用 Cloudflare 服务，显示上传、下载、延迟和抖动。请求会消耗流量，可停止；测到的是当前路径，不是套餐承诺带宽。[网络页说明](docs/network-workspace.md)

## 还有哪些入口？

- **电脑体检**：查看内存、磁盘、待重启、更新、防护状态、异常设备与近期错误。体检结果用于定位问题，不代表要逐项改动。
- **系统工具**：默认应用交给 Windows 设置确认。修复任务栏或还原部分显示设置会重启资源管理器，先保存工作。统一系统修复需管理员授权，不自动重启电脑。
- **组件**：按需安装、启动、修复、更新或卸载 Everything、Snipaste、LocalSend 等工具。第三方程序有自己的许可和设置。
- **设置**：设备信息、日志、组件列表、关于和许可。应用内 `Ctrl + Alt + B` 是模拟更新画面，`Esc` 退出，不执行真正的 Windows 更新。

[一键检查规则](docs/one-click-optimization.md) · [配置组和恢复](docs/optimization-presets.md) · [更新机制](docs/updating.md) · [v1.0.0 发布核验](docs/release-1.0.0.md)

<details>
<summary>开发与测试</summary>

需要 Windows 10 / 11、Node.js 22+、Rust MSVC 工具链、Visual Studio C++ Build Tools 和 WebView2。技术栈：Tauri、Rust、React、Vite。

```powershell
npm ci
npm run tauri dev
```

停止开发进程后，按需运行：

```powershell
npm run build
cargo test --manifest-path src-tauri/Cargo.toml --lib
powershell -NoProfile -File scripts/test-network-safety.ps1
powershell -NoProfile -File scripts/test-network-speed.ps1
npm run tauri build -- --bundles nsis
```

浏览器预览只能检查页面；原生清理、回收和修复请用隔离测试环境验收。[优化审查](docs/optimization-review.md) · [网络整合](docs/network-integration.md) · [体验与组件](docs/experience-and-components.md) · [产品方向](docs/product-direction.md) · [品牌资源](docs/branding/README.md)

</details>

## 许可

这是[源码可见的专有软件](LICENSE)，公开查看源码不代表可以任意修改、再分发或商用。第三方组件各自适用其许可。
