# 游戏逆向阅读入口

目前已恢复并验证多条核心数据链，但尚未完成全部函数语义、剧情虚拟机、AI、完整战斗及游戏流程。以下是当前成果入口，不是完成声明。

## 先看这些

- [真实存档场景](analysis/saved-unit-scenes/Sv00s-units.png)：由地图资源、存档、角色动画和原生绘制函数重建，含城门、火焰、单位和状态图标；不是运行中游戏窗口截图。
- [真实游戏读档窗口](analysis/live-startup-20261016-221453/window-20-0.png)：正常启动并打开原生读档菜单的截图；尚未证明已从该窗口加载进入战斗。
- [真实读档后的战斗窗口](analysis/live-startup-20261016-224021/window-35-1.png)：已从原生读档菜单加载第一个存档，进入颍川之战；[调用与资源验证](analysis/live-startup-20261016-224021/load-verification.json)通过，未替换游戏逻辑函数。
- 第9个存档也已实机加载到地图31（20×32），[快照验证](analysis/live-startup-20261016-225516/snapshot-validation.json)比较1495840字节全部一致。
- [效果动画](analysis/mcall-previews/Mcall00.gif)：原生像素混合生成，使用恢复的名义帧间隔；背景为静态存档场景。
- [可读剧情索引](analysis/story-readable/index.md)：117个脚本、9420个真实字符串字段，保留分支和条件；可先读 [开场剧情](analysis/story-readable/R_00.md)。
- [技能与美术、音效的对应](analysis/effect-resource-links.csv)：68条启动加载的技能。
- [关卡脚本与地图资源对应](analysis/scenario-resource-links.csv)：58个战斗场景指令及其地形、美术和调色板编号，全部经原生状态写入检查。
- [角色动画对应](analysis/unit-animation-links.csv)：角色、兵种、阵营字节、动画资源条目。
- [详细技术报告](reverse-analysis.md)：保留函数地址、验证方法和历史修正。旧段落中被明确撤回的推测不应继续使用。
- [验证清单](analysis/verification-manifest.json)：14组关键证据、指标和明确的开放范围。

## 文件格式

| 文件 | 已确认布局 | 限制 |
| --- | --- | --- |
| Ls12 `.e5` | 字典位于0x10，索引位于0x110，每项12字节，三个大端uint32；自定义位流/LZ解码 | 不能按扩展名假定所有E5都是Ls12 |
| `Hm00..57.e5` | 原始48×48索引图块，按地图格顺序排列 | 动态覆盖层另行加载 |
| `Hexzmap.e5` | 解码条目头两个字节分别除3得到宽高，其后为地形字节 | 58张地图 |
| `Pmap.e5` | 16字节头，三个uint16尺寸，其后为三维uint16数组 | 与战斗地形格式不同 |
| `Mark.e5` | 原始图块、掩码、状态图标及火焰/船只资源 | 尚未逐一命名全部偏移 |
| `Mcall??.e5` | 20字节头、20字节时间线、图像、掩码、可选调色板 | 九个原始文件，不是Ls12 |
| `Meff.e5` | Ls12条目内使用与Mcall共用的片段结构 | 58个片段、1114条时间线 |
| `.eex` | 独立头、扩展区、段偏移表、候选分支、带类型参数的脚本 | 2320个条件区和主体均已结构解码；仍有大量指令语义待验证 |

解码器已与原程序捕获的三个资源逐字节对照；地图访问器在132个真实资源上完成784646项原生检查。测试只证明其覆盖的路径，不能推导为整个游戏均已验证。

## 存档分区

| 分区 | 当前恢复情况 |
| --- | --- |
| `Sv??d.e5s` | 512条单位记录，从0x14DC开始，每条32字节，恰好到0x54DC文件末尾 |
| `Sv??s.e5s` | 35字节头、1266字节战斗状态、115条26字节战斗对象、1600字节占用图 |
| `Sv??e.e5s` | 通用状态及脚本相关数据，精细字段仍待补全 |

十个d分区的5120条单位记录全部通过原生序列化往返。十份战斗状态及1150条战斗对象也通过原生往返。此前“单位记录35字节”的结论已修正为32字节。

可读数据：[单位存档表](analysis/save-objects.csv)、[战斗对象表](analysis/battle-save-actors.csv)、[动态对象表](analysis/saved-battlefields/overlays.csv)。

## 数据、美术和音频如何连接

战斗地图编号同时选择 `Hexzmap` 条目、`Hm%02d.e5` 原始图块和 `Spalet.e5` 调色板。58套资源的尺寸全部对应，见[资源清单](analysis/battle-maps/resource-links.json)。

角色先经过专属映射或兵种映射，再按战斗对象的阵营字节选择动画条目；`Unit_mov/atk/spc` 共用151条资源索引。移动资源含11块48×48图块，特殊动作含5块，攻击资源为三组64×256图像。图集见[动画目录](analysis/animation-sheets)。

技能通过主程序的68字节分发表选择Meff条目、Mcall文件或无片段。片段时间线选择图像、掩码、调色板及触发声音；头部声音字段低字节加100选择 `SE_M` 音效。

音效入口的编号规则是0–42对应 `SE00..42.WAV`，100–136对应 `SE_M_00..36.WAV`，200–208对应 `SE_E_00..08.WAV`，其余区间被拒绝。

背景音乐通过 `Koeicda.dll` 发消息给 `mp3serv.dat`。播放器使用曲目号减1索引播放列表；首行空白参与索引，曲目2–22对应SoundTrk中的21首MP3。

## 玩法数据

- [角色表](analysis/characters.csv)：512条源记录。
- [Imsg消息表](analysis/imsg.csv)：921条固定200字节的物品/界面说明。
- [物品表](analysis/items.csv)：104条记录。
- [兵种成长](analysis/class-growth.csv)：53条记录；升级模型已与原生函数对照。
- [技能表](analysis/effects.csv)：磁盘73条，启动加载前68条。
- [技能学习关系](analysis/effect-learning.csv)：3869个兵种/效果组合，其中364个学习门槛非零。
- [兵种与地形](analysis/class-terrain.csv)：53兵种×30地形，含移动消耗、适应值和名称；255表示不可通行。

战斗中的当前生命/资源、最大值、技能消耗、部分命中率、随机扰动、能力阶段及异常状态恢复已通过隔离原生函数检查。部分字段仍使用“生命类/资源类”等保守名称，完整界面标签及全流程仍需继续交叉验证。

## 原生代码与DLL

[主程序函数表](analysis/native-main/functions.tsv)含2743个Ghidra发现函数，[调用表](analysis/native-main/calls.tsv)含9733条关系，另有对应伪代码。函数已导出不代表语义全部恢复，更不等于原始源码。早期REA的2993计数差异尚未完全解释。

六个DLL已有PE、资源、函数及直接调用清单。四个资源DLL的代码段相同；AutoDLL是补丁模块，Koeicda是播放器通信适配层。DLL内部运行库函数和所有数据差异尚未全部分类。

## 复现

当前环境为Windows x86游戏，使用Python 3.12、Frida、pefile、Pillow及已安装的Ghidra/Rizin。原生函数工具在 `analysis/runtime-game` 的隔离副本中运行并结束进程，不修改原始存档。

```powershell
python tools/verify_runtime_decode.py analysis/runtime-20261016-143645.jsonl
python tools/verify_map_readers_native.py
python tools/verify_battle_save_native.py
python tools/verify_combat_magnitude_native.py
python tools/verify_skill_accuracy_native.py
python tools/verify_status_recovery_native.py
python tools/export_effect_resource_links.py
```

地图与场景重建有依赖顺序：

```powershell
python tools/export_map_layouts.py
python tools/render_battle_maps.py --all
python tools/export_saved_battlefields.py
python tools/render_saved_units_native.py
python tools/render_mcall_previews_native.py
```

## 还没有完成

EEX结构解析已进一步完成：117个文件、469段、2320个候选分支，全部主体可重新编码为原始字节，共1599202字节，无未知停止点。详见 [结构验证摘要](analysis/eex-bodies/summary.json)。这是结构与编码验证，不等于全部剧情逻辑已实现。9420个字符串经Windows CP936解码零错误，其中15个字段含私用字符U+E4C6，保留显式转义而不猜测字形。

完整EEX指令语义和剧情控制流、所有Data条目的用途、AI及完整寻路、物理攻击与反击、死亡/撤退、完整经验与经济系统、未经替换的读档到战斗UI流程、全部DLL函数语义、字体与全部文本资源，以及可直接重建整个游戏的规格仍不完整。接下来的工作应继续补这些缺口，而不是把当前测试通过数当作整体完成率。玉玺 100% 会心判定的静态证据见 [analysis/critical-hit-yuxi-confirmed.md](analysis/critical-hit-yuxi-confirmed.md)，命中率与会心率的区别见 [analysis/hit-vs-critical.md](analysis/hit-vs-critical.md)。整体覆盖矩阵见 [analysis/coverage-matrix.md](analysis/coverage-matrix.md)；已确认的寻路传播与影响力评分逻辑见 [analysis/pathfinding-confirmed.md](analysis/pathfinding-confirmed.md)，战斗幅度公式见 [analysis/combat-magnitude-confirmed.md](analysis/combat-magnitude-confirmed.md)，存档字段速查见 [analysis/save-format-readable.md](analysis/save-format-readable.md)，EEX 指令覆盖边界见 [analysis/eex-semantic-status.md](analysis/eex-semantic-status.md)，DLL 覆盖审计见 [analysis/dll-coverage-status.md](analysis/dll-coverage-status.md)，DATA 条目 6–9 审计见 [analysis/data-entries-6-9.md](analysis/data-entries-6-9.md)。
