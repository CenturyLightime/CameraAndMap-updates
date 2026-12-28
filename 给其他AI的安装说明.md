# CameraAndMap 安装与升级说明 · R13

## R13 · 游戏版本42.23.0

两个性能开关默认开启，保留手动关闭的设置，可在「游戏选项 → 模组 → 视野与地图」中分别设置。

- 调度优化需要在应用后完全退出游戏并重新启动，开关两个方向都需要。正常启动和Steam备用启动的主命令使用G1、8毫秒暂停目标和4个Java编译线程。支持的Windows混合架构CPU上，游戏主线程绑定到一个性能核并适当提高优先级。未识别到合适的核心时保留系统调度。备用启动的故障重试命令保留原有JVM调度。关闭此项后重启恢复原有ZGC配置。
- 实验性帧数优化在应用后立即生效，无需重启。只简化精灵绘制需要的深度起点计算。若出现遮挡、屋顶或光照异常，可随时关闭。R12已有的引擎优化沿用原有行为。
- 调度参数作用于同一游戏安装。禁用整个模组前请先关闭调度优化并应用。请勿手动删除游戏目录下的CameraAndMap/schedule.vmoptions，启动器需要读取它。卸载使用本包Install-Mod.ps1的Uninstall操作。文件丢失时退出游戏后重新安装本包。
- 未改变画质。城区静止测试数据无法代表驾驶或多人帧率。

本版安装器同时适配Steam正常启动和备用启动。退出游戏后运行完整安装，检查ProjectZomboid64.bat中的主启动与重试命令各含一次CameraAndMap的Java参数。使用旧版备用启动且更新按钮不可用时，需要手动运行本版安装器一次。如果安装器提示无法识别自定义BAT，请保留原文件并检查启动命令。

每槽可直接显示4个容器，超过4个时增加折叠入口。Ctrl拖拽堆叠物品到另一个槽后，在左侧输入数量或拖动滑块，默认选中一半并向上取整。Shift拖拽仍然转移整组。全部转移同时遵守分类和名称搜索。驾驶时四项状态跟随仪表上沿。夜间共享视野分别处理亮度变化与轮廓变化。

本包适用于 Windows Steam版《僵尸毁灭工程》42.23.0，对应游戏版本标记 `bda9fe80f6`，Steam Build ID为 `27379912`。包名为 `Project-Zomboid-42.23.0-Camera-and-Map-R13.zip`，模组ID是 `CameraAndMap`。R13仅在同层共享视野，跨层保留队友模型。每位玩家均需更新客户端引擎组件并重启游戏。

## 确认安装目标

1. 用 Steam 的「管理 → 浏览本地文件」找到含 `ProjectZomboid64.exe`、`projectzomboid.jar` 和 `jre64` 的正式游戏目录。使用目标机器的实际路径。
2. 正常退出游戏及同一安装目录运行的测试客户端。若同时托管联机房间，先确认房主已正常关闭本次房间。
3. 将压缩包解压到独立目录，从里面的 `Camera-and-Map` 目录运行脚本。正式客户端的默认用户数据目录是 `%USERPROFILE%\Zomboid`。仅在目标客户端确实使用其他数据目录时传入 `-UserData`。测试客户端的 `-cachedir` 与正式客户端的数据目录独立。

```powershell
$GameDir = 'D:\SteamLibrary\steamapps\common\ProjectZomboid'
$UserData = Join-Path $env:USERPROFILE 'Zomboid'

.\Install-Mod.ps1 Check -GameDir $GameDir -UserData $UserData
.\Install-Mod.ps1 Install -GameDir $GameDir -UserData $UserData
.\Install-Mod.ps1 Check -GameDir $GameDir -UserData $UserData
```

如果首次 `Check` 失败，先查明错误，再继续。脚本校验对应的引擎类及游戏自带的Java运行库。启动器应只有一条 `-javaagent:CameraAndMap/agent.jar`。用 Steam 的普通「开始游戏」入口启动正式客户端。

## 处理旧版

- **可识别的旧版**。如果 `Check` 显示 `Compatible older installation`，先备份用户数据目录下的 `mods\CameraAndMap`，以及游戏目录中的 `CameraAndMap` 和 `ProjectZomboid64.json`，再运行本包的 `Install` 覆盖升级。旧版和新版共用模组ID，原有的存档启用记录与模组选项可以继续使用，`Install` 会复用现有的启动器参数。
- **手工安装、第三方改版或本机修改过文件**。如果出现 `Existing file conflicts`，记录报错路径，并先在游戏模组搜索目录之外备份冲突文件和相关设置。如果找到该旧版的原安装包，优先使用它对应的卸载脚本清理它拥有的文件。卸载后重新运行新版的 `Check`。若旧卸载脚本保留了修改过的文件，核实归属后，将确认属于旧 CameraAndMap 的冲突文件移出游戏读取目录，再检查一次。等 `Check` 通过后安装。保留所有存档、联机配置、其他模组和创意工坊目录。
- 如果发现重名副本，检查本地模组和工坊条目中哪些目录的 `mod.info` 声明了 `id=CameraAndMap`。停用不准备使用的副本。对手工改过的启动器，先备份，再用对应旧版卸载器处理旧参数。第三方启动参数和共用Java运行库应按各自归属保留。
- 如果出现 `Unsupported game build` 或 Java DLL与自带运行库不匹配，先核对游戏版本和冲突文件归属。通过兼容性检查后再安装。

## 验证安装

1. 安装后的 `Check` 应显示 `Compatible engine and installed files verified.`。Steam启动后确认主菜单能进入，再查看正式存档的模组清单是否启用 Camera and Map。已有存档若使用独立清单，在「载入游戏 → 更多 → 选择模组」核对。
2. 确认「游戏选项 → 模组 → 视野与地图 → 使用自制界面布局」开启。进入存档后，检查左下角显示「疲劳」，并确认自制HUD已去掉「清醒」。用当前绑定键打开物品栏，默认是 Tab。检查堆叠展开和「转移选中」后退出多选；已穿戴、手持或挂载的物品在折叠状态下为橙色。进入暂停菜单的「游戏选项」后连按两次 Esc，确认第一次回到游戏，第二次打开暂停菜单首页。若先前关闭了「每次打开暂停菜单时回到首页」，先启用该选项再测试。
3. 多人地图位置由服务器设置控制。让所有在线玩家出现在地图上需启用世界地图，并把该房间的 `MapRemotePlayerVisibility` 设为4。共享视野需要房主启用对应的沙盒选项。升级客户端后，请队友在路口转身，再走到观察者背后并留在镜头内，核对原版视野过渡和角色模型。关闭共享选项后，画面恢复原版可见性。本地安装脚本不修改房间配置。

如需卸载当前版，先在游戏内禁用模组，再正常退出游戏。用**当前安装版本**包里的 `Install-Mod.ps1 Uninstall -GameDir $GameDir -UserData $UserData` 卸载。脚本按当前包的文件校验和识别可卸载的内容，修改过的文件会保留并报告。


## R13 更新源和旧版处理

退出游戏后先以 R13 的 `Install-Mod.ps1 -Action Check` 检查，再以 `-Action Install` 升级。安装器能识别原样的 R5 至 R12 文件，保留 CameraAndMap 模组 ID 和存档设置。发现被手动改过的同名文件时，先备份并审查差异再处理。

首次安装已预填 `https://centurylightime.github.io/CameraAndMap-updates/CameraAndMap-release.properties`。已配置的地址会保留，可用 `-UpdateFeed` 切换。发布清单和 ZIP 后，客户端才能通过该地址检测和下载。

把发布清单和清单指定的 ZIP 放在同一可信目录。首次安装也可显式指定清单，例如

```powershell
.\Install-Mod.ps1 -Action Install -GameDir $GameDir -UpdateFeed 'D:\ModReleases\CameraAndMap-release.properties'
```

给其他机器安装时使用它能直接访问的共享路径或 HTTPS 清单地址。清单哈希用于验证发布包完整性，更新源必须由部署方信任。使用原版启动器进入主菜单，点「检测更新」后查看状态。点「更新模组」后正常退出，等待游戏目录下 `CameraAndMap/update.log` 记录安装成功后再启动。模组启用状态和服务器沙盒开关分别由游戏管理。

下载失败或校验不通过后可再次点击「更新模组」。只有显示「退出后自动安装」才表示已下载、验证并安排安装。下次启动提示上次安装未完成时，在游戏目录下查看 `CameraAndMap/update.log`。

单机进入游戏后，在 ESC → 选项 → 模组 → Camera and Map 中把「单机死亡后技能继承」设为「开启」。默认跟随存档的沙盒设置，选项适用于同一客户端的单机存档，对联机无效。

## R13物品栏变更

- 步行时，地面固定在附近容器列表首位。靠近柜子、箱子等容器时优先显示容器，手动切到地面后刷新会保留选择。
- 智能槽位调整默认关闭。开启后首次扫描只记录现状，此后新装备有容量的包时依次安排附近物品、最大包、人物自身、第二大包。缺少第二个包时第四槽留空。钥匙扣不参与排序，卸包或手动切换不会触发重排。
- 人物自身物品栏将未装备物品排在上方，已装备物品排在下方。两组都有物品时画分割线。

## R13中文输入兼容实验

Windows客户端需要加载新版CameraAndMap-agent.jar。游戏窗口只在可编辑文本框获得焦点时恢复输入法，纯数字框保持直接输入。切出文本框会取消未提交的拼音。使用系统拼音候选词上屏后按中文文本搜索。物品栏搜索上限128个UTF-16代码单元，制作搜索上限256个，保留原有更低限制。若发生输入法兼容问题，可给游戏JVM添加参数`-Dcameraandmap.disableIME=true`停用窗口输入法切换和粘贴预处理。此项仍需实际中文输入法候选窗与联机验证。
