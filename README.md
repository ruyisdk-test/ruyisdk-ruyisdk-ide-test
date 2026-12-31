# 针对 RuyiSDK IDE 的测试

## 测试说明

验证 RuyiSDK IDE 的 Ruyi 版本管理、中文界面及工作区开发板管理功能。

## 安装方法

- 从 [RuyiSDK IDE 发行页面](https://github.com/ruyisdk/ruyisdk-ide/releases/tag/1.0.0-beta.1) 下载 Linux x64 安装包，解压后运行 `ruyisdk-ide`。

## 环境配置

- RuyiSDK IDE 版本：[1.0.0-beta.1](https://github.com/ruyisdk/ruyisdk-ide/releases/tag/1.0.0-beta.1)
- RuyiSDK 扩展版本：1.0.0
- OS：Ubuntu 24.04.3 x86_64
- VSCodium 版本：1.143.17232
- Ruyi 版本：1.0.0（IDE 内置）、0.56.0-beta.20261217（用户安装）
- 界面语言：简体中文

## 测试结果

共 3 个测试用例，成功 0 个，失败 3 个。

| 测试模块 | 用例数 | 成功 | 失败 |
| :--- | :---: | :---: | :---: |
| [RuyiSDK管理](<RuyiSDK管理/README.md>) | 2 | 0 | 2 |
| [包管理](<包管理/README.md>) | 0 | 0 | 0 |
| [提取源码包与编译](<提取源码包与编译/README.md>) | 0 | 0 | 0 |
| [新闻](<新闻/README.md>) | 0 | 0 | 0 |
| [虚拟环境管理](<虚拟环境管理/README.md>) | 0 | 0 | 0 |
| [工作区开发板管理](<工作区开发板管理/README.md>) | 1 | 0 | 1 |
| 合计 | 3 | 0 | 3 |

### 失败用例

| 测试用例 | 结果 | 备注 |
| :--- | :---: | :--- |
| [Ruyi 版本检测与选择](<RuyiSDK管理/Ruyi 版本检测与选择.md>) | 失败 | [#2](https://github.com/ruyisdk/ruyisdk-ide/issues/2) |
| [i18n](<RuyiSDK管理/i18n.md>) | 失败 | [#3](https://github.com/ruyisdk/ruyisdk-ide/issues/3) |
| [切换与清除工作区开发板](<工作区开发板管理/切换与清除工作区开发板.md>) | 失败 | [#4](https://github.com/ruyisdk/ruyisdk-ide/issues/4) |
