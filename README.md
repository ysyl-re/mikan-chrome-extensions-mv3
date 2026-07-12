#  <img src=https://mikanani.me/images/mikan-pic.png height=100> 蜜柑计划 - Mikan Project的[chrome插件](https://chrome.google.com/webstore/detail/mikan/igpgcpdedfdmfnmhociacnmaefbeeekj) 适配MV3版本-非官方
## 来源
所有源码提取自chrome插件最后一版 `0.3.1`
## 安装方法
1. 在本项目的 [Release](https://github.com/ysyl-re/mikan-chrome-extensions-mv3/releases/tag/v0.3.2) 页面下载压缩包
2. 解压到本地文件夹并记住此路径
3. 打开chrome浏览器，进入扩展页面(chrome://extensions)
4. 开启右上角的"开发者模式"
5. 点击"加载已解压的扩展程序"
6. 选择刚才解压的文件夹
# 声明与致谢
本项目是的非官方 Manifest V3 移植版本。 由于 Chrome 浏览器即将全面停用 Manifest V2，而原插件已久未更新，故在此基础上进行了核心代码的 MV3 适配重构（移除了废弃的持久化后台，替换为 `chrome.alarms` 与 `chrome.storage.local` 等符合标准的API）。

- **核心 UI 与原生业务逻辑版权归原作者所有。**
- 本项目的 UI 设计、核心交互逻辑及原汁原味的业务代码**版权均归属于蜜柑计划官方及原插件作者所有**。本人不拥有原代码的任何版权，且本项目仅供学习、交流与自用，严禁用于任何商业盈利行为。
- **如果原作者希望整合这些修改，或要求下架本移植版，请提交 Issue，我将完全遵从原作者意愿。**
