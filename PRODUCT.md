# 产品规则与本轮验收

定位：让普通用户自行查看 IRCC Tracker 的进度、变化和 Security 原始信息，不要求用户理解接口数据。不是安调结论或审批预测工具。

## 页面职责

- 查询进度：当前申请 → 当前阶段与下一步 → 本次变化 → 申请人结果 → History/Security 详情 → 折叠诊断。
- 管理申请：有选中状态的资料列表 → 分组编辑 → 保存/取消；删除独立放置。切换和离开时保护未保存修改。
- 设置：常规 → 邮箱验证码辅助 → 隐私与本地数据 → 关于。邮箱关闭时不铺开配置；Gmail 开发配置和 163 安装帮助渐进展开。

## 交互规则

- 主操作使用蓝色；导航与次操作中性；错误说明可恢复步骤；危险操作与日常使用分开。
- 用户不必通过点击无效按钮猜测下一步。邮箱配置状态与实际启用状态分别表达；连接、保存、检查、断开各有具体反馈。
- 界面语言切换保留编辑内容。导出资料不做匿名化承诺，Security 无记录不做安调结论。
- 不因打开查询页面或切换申请而自动导航 Tracker。开始/继续操作由用户发起。
- 停止、失败、授权失效及手动输入均有可见恢复路径。正在查询时禁止切换目标。

## 验收

使用虚构数据检查：首次使用、已有申请、编辑/取消/未保存切换、查询等待/读取/完成/失败/停止、两种语言、窄屏、邮箱关闭/待配置/已连接/授权失效/连接异常、清除数据。

真实邮箱授权、163 模板和 Windows 安装卸载联调仍为合入主分支前的独立门槛。UI 本地预览使用隔离的模拟 Chrome API，不访问实际浏览器存储或邮箱。

## 3.6.0 预览验收记录

- 查询、管理申请、设置采用共用 app.css；查询阶段的主要操作由 UIModel 决定。查询完成后收起流程步骤；无结果时不显示导出按钮。
- 管理申请按资料类型分组，列表有选中状态，保留申请顺序；修改/保存/取消及未保存切换保护已检查。
- 设置分为常规、邮箱验证码辅助、隐私与本地数据、关于。连接结果反馈区分验证、启用、检查、关闭与移除。Gmail 开发参数收起，但授权范围说明保持可见。
- 使用隔离的虚构数据预览实际检查中文、英文、邮箱首次配置/关闭、Gmail 授权失效、资料保存/未保存切换、查询结果及 390px 框架布局；不是实际邮箱联调。窄屏设置容器宽度 375px（不含滚动条）且无横向溢出。
- 六套 Node 测试覆盖现有查询、比较、隐私、多语言、新增 UI 状态和邮箱匹配。实际邮箱授权、163 模板和真实 Chrome 可选权限仍需联调。

## 3.6.1 弹窗宽度与本地测试
- 工具栏弹窗根元素明确设置 780px 宽度与最小宽度，避免初次测量时被视口百分比压缩。
- 新增独立本地模拟站与 Chrome 自动化测试；模拟验证码失败与重试、分申请人扫描、History 分页及会话过期。
- 中英文验证码/结果页面从 260px 初始测试容器恢复固有 780px，导航无断行、无水平溢出；20 项浏览器检查通过。
- 6 组离线回归通过；未访问真实 IRCC 或邮箱。真实扩展宿主宽度仍需用户重新加载后确认。测试边界见 scripts/MOCK-TRACKER.md。

## 3.6.2 双布局
- 查询页按实际扩展宿主区分工具栏弹窗和独立标签页，不根据视口宽度猜测。弹窗固定 780px；独立页面共享 1080px 居中容器并保留窄屏自适应。
- 本地浏览器 28 项检查通过，覆盖中英文、验证码/结果、窄初始弹窗、宽屏居中和窄屏无页面横向溢出；查询和翻译回归通过。未访问 IRCC。

## 3.7.0 持续侧栏
- 点击打开/继续 Tracker 时，在当前窗口展开 Chrome 原生侧栏；侧栏复用查询页，切换网页时保留，不覆盖网页。工具栏弹窗及独立标签页入口保留。
- sidePanel.open 在点击调用链的首次 await 之前执行，导航交给后台，避免弹窗关闭中断；仅复用当前窗口的 Tracker，继续登录/表单不重置。侧栏跟随本窗口活动 Tracker，切换目标时清空手动验证码。
- Chrome 116+，新增 sidePanel 权限。侧栏打开失败仍允许原页面操作，并显示回退提示。
- 本地 36 项浏览器检查与 6 组回归通过，包含侧栏 350/450px 中英文、窗口隔离、后台导航、点击时机和失败回退。未访问 IRCC 或真实邮箱；Chrome 原生侧栏展开仍待宿主实测。

## 3.7.1 邮箱设置与加密备份
- 本机程序检查失败同步更新顶部状态和操作区，未检查/不可用时隐藏邮箱验证按钮；检查成功保留尚未保存的邮箱与授权码输入。扩展 ID 不依赖后台加载成功。
- 安装帮助改为 UTF-8 HTML 中英两个页面，包含获取源码、Windows 安装/绑定、IMAP/授权码、Gmail 预览限制与卸载说明；不再直接展示 Markdown。
- 设置→隐私与本地数据提供密码加密备份和解密预览恢复；查询页原导出按钮统一进入加密备份。AES-256-GCM，PBKDF2-SHA256 600000 次，随机 16 字节盐及 12 字节 IV。密码不保存；无明文备份入口。
- 备份白名单包含申请、每份申请的当前查询缓存、对比基准和普通偏好；排除邮箱设置/凭据/验证码和标签页请求。导入验证格式/申请归属，确认后替换，邮箱连接保持；正在查询时拒绝恢复，写入失败尝试回滚。
- 48 项本地浏览器检查及 7 组离线测试通过。界面测试使用模拟解密结果验证预览、取消、密码错误和确认状态，真实 WebCrypto 往返/篡改/错误密码由 backup-tests.mjs 覆盖；不代表真实邮箱或 Chrome 原生侧栏展开已验收。

## 3.7.2 持续面板入口修正
- 工具栏点击默认直接展开 Chrome 原生侧栏，取消临时 default_popup。安装/更新/启动及后台唤醒时设置 openPanelOnActionClick。
- 用户先打开持续面板，再点击打开 Tracker，登录、核对、验证码和查询期间面板保留；原独立查询页仍可用。不是覆盖网页或其它应用的置顶悬浮窗。
- 修复此前依赖临时弹窗切换侧栏的入口设计。新增 manifest/后台行为回归通过；真实 Chrome 侧栏展开仍需加载后验收，未通过 CLI 绕过浏览器扩展页面访问限制。

## 3.7.3 一条命令安装与紧凑面板
- 安装帮助与检查本机程序同组就地展开；检查失败自动展开，不再跳转说明或再打开设置标签页。
- 命令自动包含当前扩展 ID，下载 GitHub 固定提交的单文件脚本并校验 SHA-256，再自动安装/补齐 Python、注册本机程序和核对绑定；不使用 IEX 或执行策略绕过。安装依然需用户在 PowerShell 粘贴运行，163 IMAP/授权码由用户在邮箱完成。
- 从已发布 URL 下载、校验并为原扩展完整安装已通过，既有邮箱凭据保留、未读取邮件；未测试缺少 Python/winget 的机器。
- 侧栏改为紧凑内边距、标题、按钮及步骤间距；浏览器侧栏外框宽度由 Chrome 管理，用户可拖动边界调整。
- 本地 50 项浏览器检查通过，覆盖内嵌帮助、命令 ID/校验及中英文布局。开发分支公开提供固定安装脚本，未合入 main 或发布正式版。

## 3.8.0 单一工作区与邮箱流程
- 默认侧栏改为 workspace.html；查询、管理申请、设置和隐私在同一个工作区切换，视图保留在内存中，未保存输入不因切换丢失。内部导航不创建标签页，Tracker 网页不再额外绘制候选验证码悬浮框；候选确认统一在工作区。
- 设置按常规、邮箱连接、隐私与本地数据、关于分区，保留同页目录。邮箱区明确区分开关、本机程序前置条件、连接信息、授权码、更换及移除。已连接资料默认只读；保存过的 163 授权码使用固定遮罩与已保存标记，实际值为空，不从 DPAPI 读回。更换/取消/语言切换均有相应状态。
- 取码页显示检查中、等待邮件/上次检查时间、未关联请求/具体重新提交入口及错误。连接配置不等于请求绑定；不把未关联状态伪装成等待，也不追溯猜测未知请求时间。
- 修复提交按钮仅认单个组件 ID 以及验证页带 query/hash 时被取消关联的兼容问题。Gmail 和 163 支持将 HTML-only 邮件解析为纯文本，不渲染、不加载远程资源、不读取附件；仍严格匹配发送域、收件人、用途、时间和唯一候选。
- 本机程序 1.1 已为原 ID 安装，凭据保留；脚本固定在 01d5b253197bcd0f02b5ec8faac90f878c2ccc1d，下载校验 SHA-256 后运行。未连接真实邮箱作开发验收。
- 已安装目录原先约 144 MB 开发源码/测试 + 10 MB 宣传素材。完整开发仓库移至 Family/ircc-response-inspector-development/public-upload/；原安装目录 Family/ircc-response-inspector/ 仅放运行文件，非运行文件保存在 development/installed-extras/。原路径、ID及浏览器存储均未改变。测试浏览器目录和构建产物不再计入扩展大小。
- 59 项本地浏览器检查、8 组 Node 回归和 9 项 Windows 离线检查通过；包括单工作区无新页、视图与输入保留、遮罩/更换/取消、等待/未关联、HTML 邮件和原始 Security 保留。真实 Chrome 扩展宿主以及实际邮箱模板/请求仍需一次有针对性的用户验收；不声称已提取到用户的实际验证码。

## 3.8.1 提交关联竞态与操作收敛
- 在实际 worker 逻辑的隔离回归中复现：提交已捕获、页面仍在 search 时，旧侧栏轮询将新请求当作无效并取消。新增 requesting 阶段，写入中和跳转中不取邮件、不删除绑定；到验证码页才查邮箱。旧轮询取消须匹配原请求 ID，配置事件只取消失效绑定。
- 收信时间下界改为 worker 实际观察到提交的时刻，不再受异步排队/存储延迟影响；仍不追溯未知请求、不放宽邮件用途或时间匹配。
- Tracker content script 提供版本握手。完整页面尚在加载时不误报；旧版/缺失脚本会提示重新加载查询表单。验证码页可显式回到表单获取新请求；不再只用未关联掩盖旧脚本问题。修正扩展标签页/iframe 消息应使用目标 Tracker tabId 的路由。
- 移除 autofill 的重复绿色悬浮提示和代理 Submit。填表/异常提示回到侧栏；定位官网 Submit 仅滚动、聚焦与短暂高亮，域名和路由双重校验保持，绝不代点。自动填表、官网提交和现有查询遍历保留。
- 备份为低频管理功能，仅保留在设置→本地数据；查询页不再显示加密备份按钮。按用户先前要求保留密码加密，不导出邮箱凭据或验证码。
- 62 项本地浏览器检查及 9 组 Node 回归通过，覆盖排队中/跳转中轮询、存储延迟、参数 URL、旧脚本、定位不提交、域名保护、单一工作区和备份。未访问真实 IRCC 或读取真实邮件；实际取码仍需更新后一次新查询验收。
- 自动审批拒绝为本地定位测试移除函数自身域名校验；未采用该方案。使用虚构 location/DOM 的隔离测试验证正式域名路径，浏览器本地站验证非正式域名保持拒绝。

## 3.8.2 认证超时恢复与原标签页复用
- 用户报告超时后停留 gc.auth.canada.ca 认证页。旧的查找只覆盖 Tracker 主机，目标丢失时新建标签页；side panel 与独立页入口还有两套导航逻辑。
- 统一 open/resume/relogin 为后台入口，在当前窗口查找显式目标、已关联 Tracker 标签页、活动的已知 Tracker/认证页及官方 Tracker 页面。只记窗口和 tab ID，跨认证跳转或 URL 暂不可读时保留已建立的关联；不存认证 URL/reqId，不增加认证域名权限、不读取登录页内容。没有可识别或已关联的 Tracker 页时才新建；可见的不相关页面及其它窗口不替换。
- GCKey 登录阶段分别提供继续登录（只激活原页）与重新登录（原页回官网入口获取新认证流程）。官网页面明确显示 session expired 时进入单一重新登录流程，取消旧取码/未完成查询，保留申请及已有缓存。认证页本身不凭 URL 推断是否过期，用户可直接选择重登。
- 完成登录后，原标签页跳回 Tracker 即继续原有资料填写/验证码/查询状态；所选 profile 不改变。已有结果不会隐藏需要登录的状态徽章。操作期间防重复点击，内部工作区不因恢复登录切换显示宿主。
- 66 项本地浏览器检查及 9 组 Node 回归通过：原页重登、有效登录不重置、URL 暂不可读、无认证参数持久化、无重复创建、无关页面和窗口隔离、申请保留及明确超时状态。没有访问用户给出的认证链接，也没有在真实 IRCC 发起登录。

## 3.8.3 地址权限缺口与本机程序按需运行
- 3.8.2 的截图仍显示 gc.auth 认证页被当成待开始。检查发现只有 Tracker host 权限；模拟常提供 tab.url，未覆盖缺 URL 且无旧 registry 的实际权限状态。同时补正查询页初始化遗漏的后台 resolve 调用。
- 新增 access/关联阶段。地址不可见时不判断没有 Tracker，也不默认新建；用户可点击识别当前登录页，按 Chrome 原生提示授予 gc.auth.canada.ca 与 clegc-gckey.gc.ca 两个可选站点访问，再定位当前窗口已有登录页。拒绝不导航、不新建。新建是单独明确动作；已关联标签页继续复用。没有增加 tabs 或 all_urls 权限，content_scripts 仍只运行在 Tracker host，认证页不注入脚本、不读取表单，不保存 URL/req 参数。
- 使用 Chrome 官方权限说明确认 host 授权影响 tabs URL 可见性：https://developer.chrome.com/docs/extensions/develop/concepts/declare-permissions 。可选 host 权限由用户在界面点击时授予，未在开发工具中访问实际认证页面。
- 163 程序本身已经每条 Native Messaging 请求完成后退出，无服务/后台循环。扩展侧取消 settings 渲染时隐式 native status 启动，改用上次验证元数据/当前 worker 缓存；主动检查、连接、待取验证码时才启动。候选待确认时暂停轮询，忽略后按原规则恢复；取消/离开验证页后不再启动下一轮，在途请求完成后退出。未改动安装程序/本机二进制，无需重新安装。
- 新增未授予域名权限时 URL 字段缺失且 registry 为空的完整回归；审批通过后原页关联、拒绝后零新建，证明不再靠总有 URL 的模拟。新增 settings 原生调用数为零、候选确认中不轮询、离开页面不取码的计数断言。
- 69 项本地浏览器检查及 9 组 Node 回归通过。真实 Chrome 原生授权弹框和授权后实时标签页读取仍需用户点击验收，不能把模拟成功当作已验证用户的实际认证流程。

## 3.9.0 查询资料自动提交

资料完整填写并核对通过后，在查询视图显示 5 秒倒计时和取消按钮。用户取消后可在官网手动点击 Submit；切换申请、离开查询视图、页面变化或校验失败均停止自动提交。每次准备只尝试一次，结果不明时不重试。提交与本次邮箱请求关联，验证码仍由用户确认。关闭视图后不会在后台延迟提交。

使用模拟页面与离线测试验证倒计时、取消、切换申请、重复提交防护和手动回退；未执行真实 IRCC 提交。

## 3.9.1 邮箱等待诊断与 IMAP 秒精度

163 INTERNALDATE 只有秒精度，传输过滤与匹配均以提交时间所在秒为下界；之前秒的邮件仍排除，Gmail 保持毫秒过滤。边界秒内无法证明邮件先后，候选仍需用户核对确认。本次修复不等于已确认用户现场故障根因。等待卡片提供本次检查数量及拒绝原因的临时汇总，不持久化、不包含邮件或验证码。原测试遗漏了实际协议时间精度，补充传输参数与匹配规则联合回归；真实邮箱连接和邮件版式尚未验证。

## 3.9.2 本地诊断

现场排查确认旧版本没有本机日志，不能回溯此前收信故障。新增本机 diagnostic.log，仅记录固定阶段与数量，64KB 轮转并保留一份；扩展会话内保留最多 80 条固定阶段与数量，不保留邮箱身份、请求参数、正文、授权码或验证码。日志不上传。没有执行实际邮箱查询，仍需用户下次复现后定位。

## 3.9.3 立即提交与本机兼容性

倒计时中可立即提交，保留取消；立即操作跳过时间等待，仍校验视图、申请、表单及单次提交锁。每次本机响应检查协议 1、辅助程序 1.2+（同一主版本），版本过旧时与无法启动分开提示，保持手动输入。status 自检只确认运行及配置存在，不代表 IMAP 收信已通过。更新安装脚本使用固定提交和哈希。

收码窗口从 3 分钟调整为 10 分钟（仅本地观察期限，不推断 IRCC 验证码有效期），到期明确显示已停止检查而非未关联；隐藏查询视图暂停新轮询。Portal 邮件截图只有截断标题，尚不能确认是否兼容，等待完整标题及发件人进行合成回归，不读取真实邮件。

## 3.9.4 共享账号确认邮件模板

用户确认 Tracker 接受 IRCC Portal / New version account / Confirm your account 模板。原规则要求 Tracker 字样，导致这个真实模板被排除。仅为 notification.canada.ca 的指定官方发送地址与精确标题添加兼容，仍要求本次请求、收件人、时间、验证码上下文和唯一六位码；继续排除明确创建账号内容、旧邮件及多码。候选卡片如实说明共享账号确认模板，仍需用户确认。测试覆盖该模板经过模拟本机传输、匹配与卡片显示，不宣称已在真实邮箱完成验证。

## 3.9.5 兼容性现场排查

独立启动已安装本机程序返回 1.2 / 协议 1，注册路径正常，但浏览器显示不兼容。尚未取得浏览器实际响应，不能宣称版本问题已修复。错误卡片与设置状态提供经过格式白名单筛选的实际版本、协议；完整重新安装同一 ID 启动链路，保留授权资料。

## 3.9.6 Chrome 启动失败分类

实际启动器带 Chrome 参数自检成功，注册文件存在，未发现本机通信禁用策略，但浏览器仍未连接。旧错误处理吞掉了 Chrome 启动原因；新增固定类别 not-found / forbidden / exited / protocol / unknown，显示于检查结果和取码卡片，不保存原始异常文本。尚未取得浏览器当前类别，不能把自检成功当成 Chrome 链路成功。

## 3.9.7 修复安装路径重定向

实际文件路径检查发现原 AppData 安装解析到 Codex MSIX LocalCache，先前命令行自检不足以证明 Chrome 能访问。安装位置改为用户目录 .ircc-mail-helper，辅助程序 1.3 以脚本物理目录定位加密授权与日志，迁移旧 DPAPI 文件但不解密。独立无应用身份的 Windows 进程确认注册路径存在，实际程序版本自检通过；浏览器最终连接状态仍由 Chrome 检查确认。

## 3.9.8 本机程序详情入口

本机程序标题栏增加显式方向箭头、连接检查与安装帮助副标题、悬停及键盘焦点反馈；整行仍使用原生 details/summary 展开，右侧保留按需启动等独立状态。修正 flex 隐藏原生标记后缺少可展开提示的问题。

## 3.9.9 IMAP 空搜索结果

现场日志确认多次 login_ok 后 search_ok=0，故候选提取尚未发生。修正 UTC 跨日与 IMAP 按日忽略时区的边界：粗筛从前一 UTC 日开始，本机仍使用精确 INTERNALDATE 排除旧邮件。复合发件人搜索为空时，最多检查 20 封近期邮件头，发件人及时间、大小通过后才读取正文。日志新增 search_fallback 数量；离线测试验证跨日、空复合搜索、旧邮件/无关发件人不读取正文。未通过工具读取真实邮箱。

## 4.0.0 本次查询续接

记录各申请最近一次真实提交的时间、绑定标识及 waiting / paused / candidate / completed 状态；不保存验证码或正文。关闭重开同一浏览器中的同一 Tracker 验证页时可续接，暂停后可检查本次邮件；浏览器会话变化或标签不一致时由用户手动关联，不能猜测旧请求属于新页面。保留原始提交时间和已尝试码的加盐摘要，不因续接创建新验证码请求。观察窗口10分钟；本地续接索引最长24小时是扫描约束，不是验证码有效期。成功进入结果页后不再续接。删除申请或清除数据时清理记录，备份不包含此类运行状态。

时区按设备动态计算，不硬编码地点或 UTC 偏移；统一时间戳做精确比较，不再无条件减一天。撤回宽泛兜底，仅按设备日期查索引、最多10封邮件头，精确时间与发件人通过后才读取正文。现场阶段日志确认候选被账号通用文字误排除：已知共享模板的账号文字不再否决模板，候选明确标注类型且仍需确认。

## 4.0.1 验证页原地续接修复

旧实现把邮件观察器完整版本号不一致视为不可用，隐藏验证码与邮箱入口，并强制返回查询表单，与续接目标冲突。改为检查观察协议兼容性；缺失时仅在已授权 Tracker 原页面补载 mail-content.js，不导航、不提交、不重发验证码。观察器仍不可用时保留手动输入及本机邮件检查，允许重试页面连接。回归覆盖旧版本兼容、补载成功以及模拟验证码页入口可见。

## 4.1.0 验证码自动验证与官方更新时间

邮箱自动获取和自动验证分别控制；自动验证默认关闭。启用后只有本次已关联请求、同一申请、唯一未尝试候选、当前可见查询视图满足时才倒计时5秒。立即验证与暂停并列；暂停写入本次请求元数据，重开保持，恢复重新完整倒计时。后台不持有自动点击定时器，只接受当前视图拥有的短期倒计时提交；关闭、隐藏、切换资料或过期倒计时不会触发。多码仅手动选；提交前去重消费码并暂停后续自动尝试，失败不自动重试。切到手动保留输入，自动候选模式隐藏重复手动主按钮。验证码与正文不持久化。

对比卡片单列 IRCC 最后更新时间，来源为匹配申请编号的官方更新字段或 Tracker 明确更新时间标签。只返回日期则原样保留，不转换成当地前一天；缺失则显示官网未返回。排除 History、dateLoaded、查询时间及政府网站页脚 Date modified，不把单项体检更新时间当整体申请时间。该日期不改变原有对比判定。

离线回归覆盖默认关闭、完整倒计时、暂停持久化、恢复、立即验证、防重复、唯一候选、视图隔离、官方字段来源与申请隔离；本地浏览器覆盖中英窄侧栏、候选/手动模式、暂停重开、实际计时与卡片显示。没有执行真实 IRCC 自动验证。

## 4.1.1 登录文案与失效状态

正常登录页：标题请在官网完成登录，主按钮前往登录页仅激活现有页面，次要链接重新开始登录重新打开现有标签页的 Tracker 入口；避免继续登录让用户误以为扩展会执行官网登录。明确会话失效时只显示重新开始登录，保留资料与历史。已有授权的 gc.auth / GCKey 页面仅检查 h1 失效标题并返回布尔状态，不读取登录表单或页面正文，不新增权限、不自动导航。未知/无权限时不假定登录已超时，说明中保留手动重新开始入口。中英翻译同步。

## 4.2.0 自动验证状态就地设置与 History 更新时间

候选卡片增加与设置页同步的自动验证开关，默认关闭时明确当前手动状态，不再让用户误以为倒计时故障。就地开启后记住全局偏好，仅唯一匹配候选倒计时；关闭立刻撤销计时。开启偏好不会解除本次主动暂停，多候选仍提示手动选择。

按用户明确修改的口径，顶部最后更新从所有申请人 History 的最新日期取最大值，并标明 History 来源；每位申请人行在姓名下方显示自己的最后更新时间。使用 dateCreated / date 等事件日期，不使用 dateLoaded / 查询时间，不依赖数组顺序，不改动原始 History 或比较判定。日期缺失显示未获取；日期精度和时区处理保持来源信息。原显式 application 更新时间元数据不再替代此展示。

- Switching the selected profile stops the old query and mailbox request and restarts the existing current-window Tracker tab, using its visible official sign-out action when available. A persisted per-tab transition blocks old results/OTP submissions until a fresh login/query form is reached. Profile caches remain isolated and retained.

- Data transfer (2026-11-16): two independent settings cards. Profile files are always password-encrypted and contain only saved profiles. Import previews a merge by ID, preserving other profiles, general settings and mailbox connections; changed profiles invalidate their caches/baselines. Legacy encrypted backups supply profiles only. Raw exports use the latest captured query for one selected profile, include partial-query status, support optional encryption and local decrypt-to-JSON without import. Plain exports remain sensitive and must be redacted before sharing.

- Raw export is also available in the applicant-progress card header as a compact disclosure with plain JSON and encrypted-file choices. A modal confirms the selected profile and format; password inputs appear only for encryption. Both entry points use raw-export.js and the same latest-query rules. Cancel, profile changes, hidden query views and new query contexts prevent stale downloads; passwords clear on close. This exports the whole selected application response set, not a filtered individual row.

- In-app usage notice: show one concise official-information precedence statement on the query page, linking to an expandable Usage information and disclaimer in Settings → About. Cover unofficial identity, display limitations, official notices/account verification, Security/History scope, no legal/immigration advice or expedited processing, privacy and non-excludable rights. Open deep links in the existing workspace, preserving unsaved inputs. No forced consent checkbox, click-through or implied blanket waiver.

## 4.3.2 audit remediation (2026-11-17)

PRIVACY.md generates privacy.html with a drift check. Disclose authentication metadata/h1 checks. Continuation metadata is allowlisted and local; invalid after 24 hours from original submission, cleaned on worker start/mailbox use, not while browser is closed. Filter bounded mail headers (time, sender, recipient, recognizable subject) before candidate bodies; final rejection remains possible. Preserve shared Tracker template and manual entry. Helper 1.6 clears current/known legacy credentials. Bundle its installer for explicit download and hash-verified file selection in PowerShell. Browser cleanup keeps helper, diagnostic logs and downloads. Strip nested/encoded response URL queries/fragments before retention/export. Label History latest record and comparable observed data precisely. External OAuth, terms, private-channel and jurisdiction reviews remain separate release gates.

- Helper setup discoverability (2026-11-17): replace nested Windows/helper installation disclosures with one permanently visible prerequisite card. Expose state-specific Install/Update/Repair and Check actions. Incompatible versions show current/required versions and a direct Update button. Download reveals three inline steps; only technical command/diagnostics remain collapsed. Checking is explicit, never on render; preserve app-password drafts and do not equate download with installation. Support Chinese/English and narrow panels.

- Installer action isolation: Install/Update entry and View/Hide steps only reveal or collapse instructions. Only the explicitly labeled Download installer script button creates a file download. Clear stale download feedback when reopening steps; Copy never downloads. Cover both languages and hit-target separation in synthetic browser checks.

- Approved compatibility detection: enabled 163 plus existing native permission permits a status-only on-demand probe on visible workspace open/focus/cache expiry. No mailbox login, credential decryption, installation or permission prompt. Share probes in the worker, cache healthy results five minutes/errors one minute in session storage, invalidate across extension/required-version changes, and retain a single-flight lock after timeout until native exit. Manual checks refresh evidence. Header notices distinguish incompatible, explicitly missing, unreachable, permission and unsupported states; healthy stays quiet. Settings deep link stays in the same workspace with drafts intact. Installation preflights effective execution policy after hash verification; RemoteSigned single-file unblocking requires user confirmation, AllSigned/Restricted/read failures stop without lowering policy. Signed installer distribution remains a future requirement for signature-enforced devices.

- Useful links (2026-11-18): fourth persistent workspace view, with complete Chinese/English shared navigation. Group official account sign-ins, IRCC ATIP requests and status/contact tools; distinguish PR Portal, IRCC Portal and New version. Use official stateless sign-in/guide URLs, never saved authentication redirects. External links open only on explicit clicks with noopener/noreferrer, without profile data or background prefetch, and require no added permissions. Internal tab switches retain query and settings drafts.

- Useful links refinement: ATIP lists IRCC, CBSA and CSIS separately with agency-specific official guidance and a CBSA/CSIS ATIP Online entry. Choose the institution holding the requested records; do not suggest all three are mandatory or infer screening status. Restore compact, left-aligned content-width navigation tabs across the workspace/pages; wrap complete tabs when space is insufficient instead of distributing equal-width columns.

- CBSA primary card opens the exact ATIP Online submission service linked by CBSA, https://atip-aiprp.tbs-sct.gc.ca/ . It does not stop at the documentation page or claim the institution is preselected. Keep CBSA guidance as a secondary link and explicitly tell users to select CBSA.

- Tracker sign-in is the first account card in Useful links. It calls the existing openTrackerPage current-window resolver with resume=true, preserving active results/verification and reusing established tabs across redirects. Suppress duplicate clicks. Unknown/withheld URLs lead to the existing Query association flow, never force a duplicate tab or persist an auth URL.

- Raw-data fidelity (2026-11-20): publication privacy review applies to public source, docs, fixtures and media, never to the user’s runtime business responses. Capture and raw plain/encrypted export preserve response bodies, nested strings and full URLs without field-name redaction. New captures include original response text; decrypt does not rewrite data. Exports remain local and must not be committed or uploaded. Previously redacted data cannot be restored; re-query for complete responses.

- Export completeness (2026-11-20): keep raw response data unchanged; add separate integrity metadata for capture scope, missing original text, oversized/invalid/unreadable/failed/unfinished responses and the 100-response retention cap. Older captures have unknown integrity. Query completion does not imply all official data was captured. Settings and applicant-header exports show the same summary; encryption defaults on, explicit plain JSON remains available. Export-size failures stop the download rather than truncate content.

- Result clarity (2026-12-16): summarize returned milestone counts across applicants without translating Security codes into screening or approval outcomes. Label read coverage explicitly and show raw-response retention separately. Group comparison changes by applicant; unmatched prior History records indicate a comparison mismatch, not proof of official deletion. Preserve comparison matching, raw data, source History order, per-profile baselines and local exports. Security details show raw codes with event times. Use independently authored synthetic examples for all previews and tests.
