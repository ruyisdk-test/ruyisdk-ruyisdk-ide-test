# Ruyi 版本检测与选择

## 操作步骤

1. 在 `~/.local/bin/ruyi` 安装有旧版 Ruyi 0.56.0-beta.20261217 的环境中启动 RuyiSDK IDE。
2. 打开 RuyiSDK 首页，查看底部状态栏中的 Ruyi 版本及右下角 Ruyi detected 通知中的路径。
3. 隔离 HOME 和 PATH，移除用户旧版 Ruyi 的影响后重新启动 IDE，查看版本及路径。

## 预期结果

IDE 默认使用内置 Ruyi 1.0.0；如需使用用户安装的其他版本，应明确显示所用版本及路径，并允许用户确认或切换。

## 测试结果

失败。存在用户安装的旧版 Ruyi 时，IDE 检测并使用 `~/.local/bin/ruyi` 中的 0.56.0-beta.20261217，未使用内置 Ruyi 1.0.0。隔离 HOME 和 PATH 后重新启动，IDE 才检测到内置的 Ruyi 1.0.0（`resources/ruyi/ruyi`）。

相关 Issue：[#2](https://github.com/ruyisdk/ruyisdk-ide/issues/2)。

![Ruyi版本检测](img/Ruyi版本检测.png)
