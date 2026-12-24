# 吕师大作战 · 最后一班轮渡

**LV 1.0.0**　[直接在浏览器玩](https://fuyouxiang.github.io/LV-releases/)　·　[下载 macOS / Windows 免安装包](https://github.com/fuyouxiang/LV-releases/raw/refs/heads/download/LV.zip)　·　[校验文件](SHA256SUMS.txt)

《最后一班轮渡》：在鹭湾的夕照与阵雨中追查被复印的债务。三幕九案、四种账本怪物、加急模式和循环特别委托。投函、横扫、保全、闪身和预重整可组合使用。找回九件失物、收集市民回信，解锁鎏金公文包。结案后可升级事务所，支持三个本机案柜、导入导出、离线游玩和签名更新。

本版无音乐和音效。连续命中有送达回执，受击显示专注损失，设置中可关闭镜头动效。

## 如何开始

完整解压 LV.zip。Mac 双击 LV.app，Windows 10/11 x64 双击 LV.exe，保留同目录的 game 文件夹。启动器在默认浏览器打开本机游戏，需要 WebGL 2，无需额外运行时。Mac 包含 Apple Silicon 与 Intel 架构。Mac 为临时签名、未经公证，Windows 未商业签名；若系统阻止运行，请先核验来源和校验值，或直接玩网页版，不要关闭系统保护。

iPhone、iPad 用 Safari 打开网页，可通过分享菜单添加到主屏幕。首次联网等到“可离线玩”。进度只存本机；Safari、主屏幕、不同浏览器或系统账户可能使用不同案柜。换设备或清理数据前在「存档」中导出。

按住 W 导航或 WASD 自由移动，拖动镜头；J 连投，Q 保全后 K 横扫，E 预重整，空格闪身，Esc 暂停。手机左摇杆移动、右手拖动和施法。跟随金色箭头取证，留在金圈完成表决，首领案先击退董事长。点小地图或按 M 寻找失物。玩法与法律效果均属虚构。

## 版本与验证

[此版本存档](https://github.com/fuyouxiang/LV-releases/tree/v1.0.0) · [更新清单](latest.json)。游戏内「设置」可检查更新。对清单中 payload 的原始 UTF-8 字符串验证 Ed25519 签名，然后比对 ZIP 长度及 SHA-256。发行公钥（原始字节，Base64）：`yMeZ8RVIBPsj6cUKUoSiFs6J3k1Abfa3C908dz8hdRM=`。发行签名不等于操作系统签名。

这里只提供发行物。浏览器和桌面运行所需的客户端代码经打包压缩，仍可被分析。
