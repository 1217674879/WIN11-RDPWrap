# 🖥️ WIN11‑RDPWrap
## Windows 11 远程桌面多用户并发解锁工具
> 解除 Win11 系统远程桌面单用户限制，支持多账号同时远程登录，稳定适配 Win11 全版本

---

### 📦 文件说明
- **RDPWrap.zip**：完整工具包，包含安装脚本、配置程序、补丁文件

### 🚀 详细使用教程
1. 右键以**管理员身份**运行 `install.bat` 完成安装
2. 将最新 `rdpwrap.ini` 覆盖至以下目录：
   C:\Program Files\RDP Wrapper
3. 打开 `RDPConf.exe`，**全部状态显示绿色**即部署成功
<img width="606" height="513" alt="image" src="https://github.com/user-attachments/assets/c510d1e8-0ad4-412e-91e6-cc6f37d2a151" />

   
4. 重启电脑 or
   重启远程服务powershell管理员模式依次输入：
   net stop TermService和
   net start TermService
   即可实现多用户同时远程桌面连接

   
### 🔄 配置文件更新地址
rdpwrap.ini 最新适配文件（随系统版本更新）
https://raw.githubusercontent.com/sebaxakerhtc/rdpwrap.ini/master/rdpwrap.ini


### ⚠️ 重要注意事项
- 所有操作必须使用**管理员权限**执行
- Windows系统更新后，需重新替换最新版 rdpwrap.ini
- 兼容 Windows 11 家庭版 / 专业版 / 企业版

### 📝 项目简介
本项目基于开源 RDP Wrapper 工具深度适配，解决 Win11 默认仅支持单用户远程登录限制，适用于办公主机、多用户共享主机、远程服务器等场景。
