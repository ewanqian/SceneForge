# SceneForge 场馆库与场景包改造任务书

2026-12-25 · R02 · 给主 Agent 和本地执行端。本文是需求、代码审计和验收计划。条目初始状态均为待实施或待实测。保留 AGENTS.md 的 ESM、TypeScript、R3F、WebGL2、WebXR、运行时校验和验证流程。

## 先解决谁来选、选什么

第一次打开的人从图片认出场地，挑一个版本，直接试自己的视频。做新演出的人能只借一块屏的规格，也能连同屏幕之间的位置、素材路由和相机一起引用。Spaceport、VJ / DJ Driver License 和独立预演共享同一个目录。训练题、评分、社交和演出内容由各自应用维护。

产品默认首页是场馆选择器。ENTROPY 是历史演出实例，保留其屏幕、相对位置、UV 和证据。任何场馆都不能独占品牌、首页、无参数启动、导入模板或错误回退。没有明确选择时返回目录。将这条长期规则纳入后续根 AGENTS.md 变更及路由回归测试。

## 仓库实查与首轮任务

|编号|现状与改动|通过条件|
|---|---|---|
|SF-01 P0|src/App.tsx 已有 home，但用 16:9、环屏、唯一 featured 的 ENTROPY 混排格式与项目。改为数据驱动的场馆选择。|首页无需开 WebGL 即可浏览。首屏看见图、名称、城市、屏型、测量状态。支持搜索、收藏、最近使用、导入包。大预览配相邻地图缩略图，手机横滑，键盘左右与 Enter。新增场馆无需改 JSX。|
|SF-02 P0|当前只用 has("viewer") 区分模式，venueId 从 venues[0] 初始化。修复反向解析、历史记录和失效链接。|直开 ?viewer=ufo-terminal、刷新、前进后退和复制链接均保留场地。错 ID 返回目录并显示原因。旧 /entropy-stage/ 仍可达。|
|SF-03 P0|src/data/venues.ts 的内联目录和 src/domain/scene.ts 的单 screen、box/arena 限制多屏场馆。增加 v2 并保留 v1 读取。|BO、UFO 两个 v1 fixture 自动生成主屏。双屏和竖屏 fixture 可读。错误包报告字段路径，拒绝重复 ID 和悬空引用。|
|SF-04 P0|将 systems/entropy-stage 与 public/entropy-stage 的历史能力拆成数据、通用映射编辑器、媒体桥和旧路由。|移走 ENTROPY 条目后目录、预演、分享均可用。恢复条目能复现主屏与天屏及各自 UV，旧链接可回滚。|
|SF-05 P0|新项目可从场馆详情选择“进入预演”“引用屏幕”“引用整套布局”。|单屏不带建筑或他人媒体。整套布局保留父子节点和米制变换。引用固定版本，可另存副本。更新前列差异，历史演出不漂移。|
|SF-06 P1|建立 CMS 导入、审核、发布、回滚。|先做可离线的索引与不可变 manifest，再接数据库。批量导入有 dry-run、冲突清单、去重、失败回滚。无来源尺寸保留 null。|
|SF-07 P1|Spaceport 和驾驶训练消费同一场馆版本。|同一引用在三个入口解析到相同屏幕与相机。练习结束不修改场地。没有音乐授权时允许无声预演。|
|SF-08 P1|视觉校准、Apple Vision Pro、VRChat 与双端排练采用下列验收。|分别标注桌面、手机、头显、VRChat、网络实测状态，不能以桌面通过代替其他平台。|

## 首页具体交互

先选地图，默认突出用户主动选中的场地。左侧是可切换的日常与演出照片，中间是选中场地的大图，右侧显示版本、示意或实测、屏幕数、分辨率、可用机位及平台测试状态。窄屏按图、行动、参数顺序排。BO Live House、UFO Terminal 继承已有 illustrative 状态。HERO DOME 缺包时展示“待建档”，Zorlu PSM 标“照片估算”。ENTROPY 在历史项目中以普通条目出现。缺包不能假装可进入。预演顶栏提供返回选场、切换机位、换媒体和分享。高级 UV 和设备设置收进检查器。

## 数据关系与迁移

- venue 是物理场地。space 表示厅、区域或舞台。event 是某次演出。无法证明物理场地名称时，保留独立历史布局，待补 venueId。
- screen_spec 按不可变 revision 存屏型、物理宽高、弦长、弧长、原生栅格、输入及输出栅格。每个量含单位、来源、采集时间、状态和误差。来源冲突并列，禁止反推结果覆盖原始值。
- layout_revision 绑定 space。surface_instance 引用 specId@revision，拥有 parentId、位置、四元数、缩放、可选 mesh、局部 UV、遮挡和朝向。mapping 单独记录 source、裁切、旋转、翻转、输出与校准图。
- package 固定 layoutRevision，包含场地壳体、屏幕、相机、光照、平台派生物、缩略图、授权和校验值。show 引用 package 与 cue。session 只存临时成员、角色、时钟、媒体状态和过期时间。
- 存储建议用 Postgres 管关系与发布记录，对象存储放有校验值的大文件。客户端读取静态版本快照。先查现有表及权限，备份后做影子迁移，逐条比对数量、引用、UV 和校准截图。切换索引指针即可回退。未经核对不删旧表、入口或素材。
- 建议读接口为 listVenues(filter)、resolvePackage(id, revision)、listScreenSpecs(filter)、instantiateLayout(ref)、bindSource(surfaceId, source)。旧数据适配器与 CMS 调用同一校验器。包内仅允许数据和已授权资产，限制解压体积、路径、协议和外链，不执行第三方脚本。

### 可复用数据的边界

ENTROPY 主弧屏保留 9600×3456、弦长 12.4 m、弧长 15.2 m、高 5.5 m。天屏 35 m²，1920×1080 输入到 960×1080 映射。6.6×4.4 m 只是原型视觉假设。照原 README 分开保存。严禁拿 960×1080 当实测天屏物理规格。

Zorlu PSM 是场馆，SonarScreen 是活动使用的演出屏幕配置。2027 公告 6×34 m 和 960×3698 分开入库。若按方形像素等比例，6 m 宽对应 23.1125 m 高，只作测试变体。场方需确认有效发光面、实际画布、裁切与像素映射。2026 照片不能证明 2027 布置完全相同。

## 资产生产和校准

以米为单位，明确原点、轴向、相机 FOV 方向、玻璃与碰撞层。保留 Blender 母版、独立发光面、UV0、烘焙 UV、低模碰撞、观众出生点与 LOD。Web 导出 GLB，Unity 用经坐标校验的 FBX 或兼容导入流程。禁止把演出内容烘死进建筑。每台相机记录来源、朝向、焦距或 FOV、日期、裁切与可信度。

最少做开灯正反向、侧向、演出远景对照。用同画幅和成对地标复核。记录屏幕底角、扶梯入口和出口、楼板边、遮挡次序。分开拟合与留出验证，未知镜头不得写成实测。建议首轮门槛为每个机位至少四个独立点，归一化误差中位数 ≤ 画面对角线 3%，最大 ≤ 7%，且无方向或楼层错误。阈值为研发建议。未达标只标示意。先校准，再做材质。

## 跨端与线上排练

1. 桌面先验证单屏、多屏、视频比例、窗口捕获权限、断源黑场和恢复。浏览器通过 src/lib/media-source.ts 接入本地桥。不要把浏览器当 NDI 枚举器。
2. Vision Pro 先走 HTTPS Safari WebGL2 + WebXR immersive-vr。能力检测失败时保留普通 3D。真机验收比例、双眼 UV、凝视捏合换机位、用户手势解锁声音、退出重入及连续 20 分钟帧时间。USDZ 仅供静态检查。
3. VRChat 另交 Unity Worlds SDK 工程，配出生点、碰撞、移动端材质和 Udon 播放同步。AVPro 实测域名、HTTPS、目标平台解码、晚加入、主持人离线。网页 WebRTC 地址不能直接假定可播。禁止把推流密钥打入世界。
4. 先用同一授权文件、内容哈希、服务器起播时间和播放位置，双方独立机位。慢端缓冲后重新对时。下一步用 WebRTC 一主一客加 TURN 兜底，再扩 SFU。房主授予投屏权，访客只读，邀请码可过期与撤销。Web 与 VRChat 若走不同分发链路，测实际声画差再做补偿。演出端本地监听。
5. 首轮验收建议用两台不同网络设备跑 30 分钟，记录首帧、端到端延迟、丢帧、音画偏差、断线重连、撤权及兜底。样本和失败记录随版本归档。不得把分享机位当成联机。

## 执行交接

主 Agent 先落 SF-01 至 SF-03 小 PR。本地执行端可独立梳理历史包及屏幕来源，做只读清单与迁移 fixture。第二轮抽取映射并验证移除历史包。随后做 CMS、排练和跨端。每轮先更新编号、状态、证据和未完成项。运行 npm run verify，保留桌面、移动与 XR 分项结果。当前分支仅交需求文档，无代码发布。

参考 [官方全景](https://www.zorlupsm.com/en/visit/psm-360) · [SonarScreen 2027](https://sonaristanbul.com/en/news/open-call-2027) · [WebKit](https://webkit.org/blog/15865/webkit-features-in-safari-18-0/) · [VRChat](https://creators.vrchat.com/worlds/udon/video-players/) · [Realtime](https://developers.cloudflare.com/realtime/sfu/platform/pricing/) · [Stream](https://developers.cloudflare.com/stream/pricing/)
