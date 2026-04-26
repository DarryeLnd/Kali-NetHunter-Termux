# 📱 Kali NetHunter Termux 一键安装脚本

> 在Android Termux中快速部署Kali NetHunter渗透测试环境

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Android-brightgreen">
  <img src="https://img.shields.io/badge/Termux-Kali%20NetHunter-blue">
  <img src="https://img.shields.io/badge/License-GPL%203.0-red">
  <img src="https://img.shields.io/badge/Version-1.32-orange">
</p>


## 📋 免责声明：  

**⚠️ 重要提示**  

本脚本仅用于：  

- 网络安全学习与研究
- 渗透测试授权测试
- CTF比赛训练
- 安全工具测试  

**严禁用于**：  

- 未经授权的网络攻击
- 非法入侵他人系统
- 任何违法活动  


法律声明：  

使用者需自行承担所有责任。请严格遵守当地法律法规，仅在合法授权范围内使用。本脚本作者不承担因滥用导致的任何法律后果。  



## ✨ 特性：  

- 🚀 **一键安装**：全自动部署，无需手动配置
- 📱 **多架构支持**：自动检测`arm64/armhf`架构
- 🇨🇳 **国内优化**：使用`aria2`多线程下载，下载速度快
- 🔧 **三版本可选**：  

  - 完整版 (~2.1GB) - 全功能渗透套件
  - 精简版 (~131MB) - 常用工具集合
  - 纳米版 (~185MB) - 基础工具


## 📦 安装：  

### 安装步骤  

1. **安装Termux**
   - 从 [F-Droid](https://f-droid.org/packages/com.termux) 下载  
   - 从 [Github](https://github.com/termux/termux-app) 下载  

2. **换源**
   ```bash
   termux-change-repo
   ```
   获取存储权限
   ```bash
   termux-setup-storage
   ```

3. **更新软件源**
   ```bash
   pkg update
   pkg upgrade -y
   ```
   
4. **安装所需工具及依赖**
   ```bash
   pkg install -y x11-repo
   ```

5. **获取脚本**
   ```bash
   curl -LO https://github.com/DarryeLnd/Kali-NetHunter-Termux/raw/master/Install_Lyz.bin
   ```
   赋予运行权限
   ```bash
   chmod +x ./Install_Lyz.bin
   ```
   运行脚本
   ```bash
   bash ./Install_Lyz.bin
   ```

6. **如果你使用的是 Android 12 或更高版本，请务必阅读！**
   ```bash
   https://github.com/localdesktop/localdesktop.github.io/blob/main/gh-pages/docs/user/1-getting-started.md#disable-phantom-process-killer
   ```


错误日志：  

脚本提供详细的日志输出  

+ 蓝色：信息消息
+ 绿色：成功完成
+ 黄色：警告提示
+ 红色：错误信息  

日志格式：[时间戳] [级别] 消息内容  


🤝 贡献指南：  

欢迎提交问题和改进建议：  

1. Fork 项目
2. 创建功能分支
3. 提交更改
4. 推送到分支
5. 创建 Pull Request


📄 许可证：  

本项目采用 MIT 许可证。详见 LICENSE 文件。  


📞 支持与联系：  

如需技术支持或报告问题：  

+ 作者：Lyz_ydz_
+ 技术支持：Deepseek Grok
+ 项目地址：https://github.com/DarryeLnd/Kali-NetHunter-Termux


---

祝您使用愉快！

最后提醒：技术是一把双刃剑，请用它来保护网络，而不是破坏。遵守法律，尊重他人，做一个有道德的安全研究者。🔒

<p align="center">
  <strong>Happy Hacking! 🐉</strong>
</p>

<p align="center">
  <sub>Made with ❤️ for the security community</sub>
</p>